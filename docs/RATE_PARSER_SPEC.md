# Rate Parser Microservice Specification
**Service Name:** `dairy-rate-parser` (Python FastAPI)  
**Host Application:** `dairy-mate` (Next.js 15 + Prisma + PostgreSQL)  
**Target Deployment:** Render (Free Tier)  
**Status:** Architecture & Design Phase (Pre-Implementation)

---

## 1. Executive Summary & Problem Definition

### The Problem
Dairy cooperatives, private chilling centers, and village collection booths determine milk procurement prices based on quality matrices: **Fat %** combined with either **SNF % (Solids-Not-Fat)** or **LR (Lactometer Reading)**. 
- These charts contain between **300 to 2,000 discrete pricing cells**.
- They are distributed as physical printouts, scanned sheets, low-resolution phone photographs, or multi-page PDFs.
- Performing live OCR/Vision extraction during transactions causes high latency, API timeouts, and potential financial disaster due to LLM hallucinations (misreading ₹36.20 as ₹38.20).
- Processing multi-page PDFs with computer vision inside Next.js/Vercel serverless functions causes memory exhaustion and execution timeouts (exceeding Vercel's 10–15s limit).

### The Solution: Zero-Hallucination "Extract-Once, Relational-Forever"
A dedicated asynchronous Python microservice (`dairy-rate-parser`) acts as a background processing factory:
1. Normalizes images and extracts full tabular matrices into structured JSON.
2. Dairy owners review and confirm the parsed data in an interactive Next.js preview grid.
3. Once approved, rates are saved to PostgreSQL as dairy-specific relational records.
4. Daily milk collections perform zero-latency, deterministic $O(1)$ database lookups with **zero financial hallucinations**.

---

## 2. Architecture & Multi-Repository Structure

The system is organized into two completely decoupled repositories with independent lifecycles, deployment pipelines, and Git histories:

### Repository 1: `dairy-mate` (Next.js 15 Web Application)
* **Role:** Web application, multi-tenant authentication, Prisma database models, rate lookup engine, and webhook receiver.
* **Deployment:** Vercel (or Node.js host).
* **Directory Structure:**
```
dairy-mate/
├── docs/
│   └── RATE_PARSER_SPEC.md             # Shared architecture & contract specification
├── prisma/
│   └── schema.prisma                   # RateChartJob & MilkRate enhancements
├── src/
│   ├── app/
│   │   ├── api/rate-chart/             # Next.js API proxy & webhook receiver
│   │   └── (dashboard)/rates/          # Rate chart upload & review UI
│   └── lib/
│       └── rate-parser-client.ts       # HTTP client for dispatching jobs to microservice
```

### Repository 2: `dairy-rate-parser` (Dedicated Python Microservice)
* **Role:** Background OCR & PDF extraction engine, geometric matrix reconstruction, validation, and webhook dispatcher.
* **Deployment:** Render (Containerized Web Service / Docker).
* **Directory Structure:**
```
dairy-rate-parser/
├── app/
│   ├── api/
│   │   ├── v1/
│   │   │   ├── endpoints/
│   │   │   │   ├── parser.py           # Upload & parse endpoints (/api/v1/parse)
│   │   │   │   └── health.py           # Render keep-alive health check (/health)
│   │   │   ├── deps.py                 # Shared API key auth dependency
│   │   │   └── router.py
│   │   ├── core/
│   │   │   ├── config.py               # Pydantic BaseSettings & env configs
│   │   │   └── security.py             # Shared secret / Bearer token verification
│   │   ├── models/
│   │   │   └── schemas.py              # Pydantic schemas for rate grids & webhooks
│   │   └── services/
│   │       ├── preprocessor.py         # Deskew, contrast, image normalization
│   │       ├── pdf_extractor.py        # pdfplumber native PDF table extractor
│   │       ├── ocr_extractor.py        # PaddleOCR engine for scanned sheets
│   │       ├── grid_reconstructor.py   # 2D matrix aligner (Fat × LR/SNF)
│   │       └── validator.py            # Matrix validation & sanity checks
├── tests/                              # Pytest test suites with sample rate charts
├── Dockerfile                          # Containerized deployment for Render
├── requirements.txt                    # Python dependencies
├── .env.example                        # Documented environment variables
├── README.md                           # Microservice setup & OpenAPI contract
└── main.py                             # ASGI entrypoint
```

---

## 3. Core Functional Requirements

### 3.1 Multi-Tenant Isolation (Dairy-Specific Rates)
- Every rate chart belongs strictly to a single `dairyId`.
- Dairy owners can view, upload, update, and manage only their dairy's rate tables.
- Multiple active charts per dairy:
  - **Cow Milk Chart** (गाय)
  - **Buffalo Milk Chart** (भैंस)
  - **Mixed / Other**

### 3.2 Dual Rate Formats (Toggle in Dairy Settings)
Dairies operate on either of two calculation standards:
1. **Fat × LR (Lactometer Reading)**:
   - Typical Fat Range: 3.0% to 10.5% (step: 0.1)
   - Typical LR Range: 20.0 to 32.0 (step: 0.5 or 1.0)
2. **Fat × SNF (Solids-Not-Fat)**:
   - Typical Fat Range: 3.0% to 10.5% (step: 0.1)
   - Typical SNF Range: 7.5% to 10.0% (step: 0.1)
- The Dairy settings will feature a toggle: `Calculation Mode: [Fat × LR | Fat × SNF]`.
- The parser automatically detects or accepts the selected mode as input.

### 3.3 Asynchronous Job Pipeline & Live Status Updates
Document processing takes 15–40 seconds depending on whether it is a digital PDF or scanned image. An asynchronous job queue with webhooks prevents frontend freezing:

```
[Dairy Owner]
     │ 1. Uploads File(s) (1+ Images or PDF) + selects Fat×LR / Fat×SNF & Milk Type (AUTO / COW / BUFFALO)
     ▼
[Next.js API]
     │ 2. Creates `RateChartJob` in PostgreSQL (Status: QUEUED)
     │ 3. Dispatches job to Python FastAPI (/api/v1/parse) with `file_urls[]`, webhook URL & job_token
     ▼
[FastAPI Service]
     │ 4. Responds immediately (202 Accepted: {job_id, status: "QUEUED"})
     │ 5. Executes background worker across all pages:
     │      ├─ If Digital PDF: `pdfplumber` extracts tables & text matrices directly (instant & 100% accurate)
     │      └─ If Scanned/Images: OpenCV deskews & detects bordered grid cells (ignoring header/footer noise),
     │         detects mid-table Cow/Buffalo banner rows, extracts cell text via `PaddleOCR`, and stitches pages
     │ 6. Validates matrix integrity per milk-type section independently (Fat step, LR/SNF step, monotonicity)
     │ 7. POSTs completed sectioned result to Next.js Webhook:
     │      `POST /api/rate-chart/webhook` with signed JWT/Secret + `sections[]` JSON payload
     ▼
[Next.js App & UI]
     │ 8. Webhook endpoint updates `RateChartJob` status to READY_FOR_REVIEW
     │ 9. Real-time UI updates (via SSE or status refresh) showing interactive preview grid per section
     ▼
[Owner Approval]
     │ 10. Dairy owner inspects rate table & clicks "Apply Rate Chart"
     │ 11. Batch inserted into `MilkRate` table for this dairy
```

### 3.4 Price Anomaly Detection & Human-in-the-Loop Review
To guarantee zero financial errors in farmer milk payouts, the validator (`validator.py`) inspects each reconstructed milk-type section (`COW`, `BUFFALO`) **independently** before notifying Next.js:
1. **Per-Section Monotonicity Enforcement:** Prices must never decrease as Fat or LR/SNF values increase ($\text{Rate}_{f+1, x} \ge \text{Rate}_{f, x}$ and $\text{Rate}_{f, x+1} \ge \text{Rate}_{f, x}$) *within the same milk type*. Combined charts (e.g., Cow 3.2–5.0 switching to Buffalo 5.1–10.0) are split first so formula changes at the Cow→Buffalo boundary are never falsely flagged.
2. **Delta ($\Delta$) Step Sanity & Continuity:** Missing Fat steps (including across page breaks) or sudden rate spikes (> 3× average step increment) are flagged.
3. **4-Neighbor Cross Check:** Compares each cell to its Left, Right, Above, and Below values within the same section. If $| \text{Value} - \text{Neighbor Average} | > \text{Threshold}$ (e.g. ₹2.00), it flags the cell with a calculated `suggested_value` and `page` number (e.g. detecting ₹85.20 where ₹35.20 was expected).
4. **Interactive UI Review (Next.js):** Flagged cells glow with amber/red warnings in an editable spreadsheet-like grid, pointing to the exact source `page` and cell. Dairy admins review, inline-edit, or accept suggested values before applying rates.

---

## 4. Technical Specifications & Stack

### 4.1 Python Microservice Stack (Zero API Cost)
- **Runtime:** Python 3.11+
- **Framework:** `FastAPI` + `Uvicorn`
- **Native PDF Table Extractor:** `pdfplumber` (Extracts native PDF text tables, lines, and bounding boxes with 100% precision without OCR)
- **Scanned / Image OCR Engine:** `PaddleOCR` (PP-OCRv4 lightweight mobile model for high-accuracy text/number recognition)
- **Image Preprocessing:** `Pillow` (PIL) & `opencv-python-headless` (Binarization, deskew, noise removal, cell border enhancement)
- **Grid Reconstruction Engine:** Custom geometric clusterer matching detected cell `(x0, y0, x1, y1)` coordinates into row (Fat) and column (LR/SNF) headers
- **Validation & Anomaly Engine:** `Pydantic v2` + mathematical validator (monotonicity enforcement, step delta checks, 4-neighbor local interpolation, and OCR confidence scoring)
- **Webhook Dispatcher:** `httpx` (Async HTTP client to deliver results back to Next.js with retry logic)

### 4.2 Next.js & Database Stack
- **Database:** PostgreSQL (Neon / Supabase / Railway)
- **ORM:** Prisma
- **Communication:** 
  - Forward: Next.js dispatches to FastAPI with Bearer Secret (`RATE_PARSER_SECRET_KEY`)
  - Backward: FastAPI dispatches webhook to Next.js `/api/rate-chart/webhook` with signature verification
- **Real-time UI:** SSE (Server-Sent Events) or optimistic revalidation when webhook fires

---

## 5. Database Schema Additions (Prisma)

### 5.1 Updated `Dairy` Model
```prisma
enum RateCalculationMethod {
  FAT_LR
  FAT_SNF
}

// Added to Dairy model:
// rateCalculationMethod RateCalculationMethod @default(FAT_LR)
```

### 5.2 Updated `MilkRate` Model
```prisma
model MilkRate {
  id         Int      @id @default(autoincrement())
  dairyId    Int
  milkType   MilkType
  fat        Float
  lr         Float?   // Optional when using SNF
  snf        Float?   // Optional when using LR
  price      Float
  chartId    Int?     // Linked to parent rate chart version
  createdAt  DateTime @default(now())
  dairy      Dairy    @relation(fields: [dairyId], references: [id])
  chart      RateChart? @relation(fields: [chartId], references: [id], onDelete: Cascade)

  @@index([dairyId, milkType, fat, lr])
  @@index([dairyId, milkType, fat, snf])
}
```

### 5.3 New `RateChart` (Versioned Container) & `RateChartJob` (Async Tracking)
```prisma
enum JobStatus {
  QUEUED
  PREPROCESSING
  EXTRACTING
  VALIDATING
  READY_FOR_REVIEW
  COMPLETED
  FAILED
}

model RateChart {
  id             Int                   @id @default(autoincrement())
  dairyId        Int
  milkType       MilkType
  method         RateCalculationMethod
  name           String                // e.g. "Summer 2026 Revision"
  effectiveFrom  DateTime              @default(now())
  isActive       Boolean               @default(true)
  sourceFileUrl  String?
  createdAt      DateTime              @default(now())
  updatedAt      DateTime              @updatedAt
  dairy          Dairy                 @relation(fields: [dairyId], references: [id])
  rates          MilkRate[]
  jobs           RateChartJob[]

  @@index([dairyId, milkType, isActive])
}

model RateChartJob {
  id           String     @id @default(cuid())
  dairyId      Int
  milkType     MilkType
  method       RateCalculationMethod
  status       JobStatus  @default(QUEUED)
  progress     Int        @default(0) // 0 to 100%
  statusText   String?    // e.g. "Extracting Cow Milk table page 1..."
  fileUrl      String
  extractedData Json?      // Temporary parsed matrix for preview before saving
  errorMessage String?
  chartId      Int?
  createdAt    DateTime   @default(now())
  updatedAt    DateTime   @updatedAt
  dairy        Dairy      @relation(fields: [dairyId], references: [id])
  chart        RateChart? @relation(fields: [chartId], references: [id])

  @@index([dairyId, status])
}
```

---

## 6. Deployment on Render (Free Tier Strategy)

Render offers a generous free tier for web services with specific characteristics we will handle:

1. **Spin-Down & Cold Start Handling:**
   - Free instances spin down after 15 minutes of inactivity. Cold starts can take 40–50 seconds.
   - **Solution:** A lightweight `/health` ping endpoint. When a user navigates to the Rate Chart page in Next.js, the frontend silently triggers a warm-up ping so the service is awake by the time the user selects their file.
2. **Memory Constraints (512MB RAM):**
   - PDF processing can be RAM-intensive if entire documents are loaded uncompressed.
   - **Solution:** `pypdfium2` processes documents page-by-page as a generator with explicit garbage collection, keeping peak memory under 180MB.
3. **No Persistent Disk on Free Tier:**
   - Uploaded files should not rely on local disk.
   - **Solution:** Files are passed in-memory as byte streams or uploaded to cloud storage (Cloudinary/S3/UploadThing) with the URL forwarded to FastAPI.

---

## 7. Confirmed Decisions & Readiness Checklist
- [x] **Architecture:** Decoupled multi-repo setup (`dairy-mate` on Vercel + independent `dairy-rate-parser` repo on Render).
- [x] **Multi-Tenancy:** Isolated per `dairyId` with versioned `RateChart` records.
- [x] **Multi-Image & Combined Chart Support:** Accepts `file_urls[]` (1+ photos or multi-page PDF) and `milk_type: "AUTO" | "COW" | "BUFFALO"`, stitching pages and auto-splitting mid-table Cow/Buffalo banners into `sections[]`.
- [x] **Dual Standard:** Toggle in Dairy settings for `Fat × LR` or `Fat × SNF` (dynamic `x_values` per chart).
- [x] **Extraction Engine (Zero API Cost):** 
  - `pdfplumber` for digital PDFs (exact tabular geometry & cell values).
  - OpenCV bordered-grid cell cropping + `PaddleOCR` (PP-OCRv4) for scanned printouts and phone pictures.
- [x] **Job Delivery:** Asynchronous processing with sectioned Webhook callback (`POST /api/rate-chart/webhook`).
- [x] **Deployment:** Render Free Tier with silent health warmup & lightweight memory profile.
- [ ] **Implementation Phase:** Ready to begin when user gives approval.
