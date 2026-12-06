# Dairy Rate Parser (`dairy-rate-parser`)

[![Python Version](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/framework-FastAPI-green.svg)](https://fastapi.tiangolo.com/)
[![OCR Engine](https://img.shields.io/badge/OCR-PaddleOCR-orange.svg)](https://github.com/PaddlePaddle/PaddleOCR)
[![PDF Extractor](https://img.shields.io/badge/PDF-pdfplumber-red.svg)](https://github.com/jsvine/pdfplumber)

A dedicated, asynchronous microservice designed to parse milk pricing quality charts (**Fat × LR** or **Fat × SNF**) from digital PDFs, scanned printouts, and photographs into structured, zero-hallucination relational grids for **[DairyMate](https://github.com/DeepakDkd/dairy-mate)**.

---

## 1. Executive Summary & Problem

In Indian dairy cooperatives, collection booths, and chilling centers, milk procurement prices depend on quality matrices:
* **Fat %** (typically 3.0% – 10.5%, step 0.1) combined with either:
  * **LR** (Lactometer Reading: 20.0 – 32.0, step 0.5/1.0), or
  * **SNF %** (Solids-Not-Fat: 7.5% – 10.0%, step 0.1).
* Each chart contains **300 to 2,000 discrete pricing cells**.
* Using general-purpose LLMs or performing OCR in Next.js/Vercel serverless functions causes:
  1. Financial disasters from LLM hallucination (e.g. ₹36.20 read as ₹38.20).
  2. Severe timeouts (exceeding Vercel's 10–15s execution limits).
  3. Memory exhaustion while processing multi-page high-res scans.

### The Solution: Zero-Hallucination "Extract-Once, Relational-Forever"
This microservice processes documents asynchronously:
1. **Digital PDFs:** Directly extracted via `pdfplumber` (native text & bounding box geometry, zero OCR error, 100% deterministic).
2. **Scanned sheets & camera photos:** Preprocessed (deskew, contrast, binarization) and parsed with `PaddleOCR` (PP-OCRv4).
3. **Matrix Alignment:** Geometric cell reconstructor maps rows (Fat) and columns (LR/SNF) into a validated 2D JSON matrix.
4. **Webhook Dispatch:** Asynchronously POSTs results back to the host Next.js app (`dairy-mate`) for dairy owner review and confirmation.

---

## 2. System Architecture & Async Flow

```
[DairyMate Web App (Next.js)]                      [dairy-rate-parser (FastAPI)]
          │                                                       │
          │ 1. POST /api/v1/parse (fileUrl, webhookUrl, secret)  │
          │──────────────────────────────────────────────────────>│
          │                                                       │
          │ 2. 202 Accepted { job_id, status: "QUEUED" }          │
          │<──────────────────────────────────────────────────────│
          │                                                       │
          │                                            [Background Worker]
          │                                            ├── Check format (PDF vs Img)
          │                                            ├── pdfplumber OR PaddleOCR
          │                                            ├── Geometric 2D Grid Reconstruct
          │                                            └── Schema & Step Validation
          │                                                       │
          │ 3. POST Webhook callback (/api/rate-chart/webhook)    │
          │<──────────────────────────────────────────────────────│
          │    (Signed JWT/Secret + Structured JSON Grid)         │
          ▼                                                       ▼
[Dairy Owner Review in Next.js]                                 [Idle]
          │
          ▼ 4. Confirm & Batch Insert into PostgreSQL
```

---

## 3. Repository Structure

```
dairy-rate-parser/
├── app/
│   ├── api/
│   │   ├── v1/
│   │   │   ├── endpoints/
│   │   │   │   ├── parser.py           # Upload & parse endpoints (/api/v1/parse)
│   │   │   │   └── health.py           # Render keep-alive health check (/health)
│   │   │   ├── deps.py                 # Shared API key auth dependency
│   │   │   └── router.py               # v1 Route aggregation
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
├── tests/                              # Pytest test suites & sample charts
│   ├── sample_charts/                  # Test PDFs and scanned rate sheets
│   └── test_parser.py
├── Dockerfile                          # Containerized deployment for Render
├── requirements.txt                    # Python dependencies
├── .env.example                        # Documented environment variables
├── README.md                           # Documentation & API contract
└── main.py                             # ASGI entrypoint
```

---

## 4. API Contract & Specification

### 4.1 Health Check (Warm-Up Ping)
* **Endpoint:** `GET /health`
* **Purpose:** Render Free Tier spins down after 15 minutes of inactivity. When a user visits the DairyMate rate-upload page, Next.js fires a silent GET ping here to wake the service.
* **Response (200 OK):**
```json
{
  "status": "healthy",
  "service": "dairy-rate-parser",
  "version": "1.0.0"
}
```

### 4.2 Start Parse Job
* **Endpoint:** `POST /api/v1/parse`
* **Headers:** `Authorization: Bearer <RATE_PARSER_SECRET_KEY>`
* **Request Body:**
```json
{
  "job_id": "cuid_from_nextjs",
  "dairy_id": 1,
  "milk_type": "AUTO",
  "method": "FAT_LR",
  "file_urls": [
    "https://storage.example.com/charts/rate1.jpeg",
    "https://storage.example.com/charts/rate2.jpeg"
  ],
  "webhook_url": "https://dairymate.app/api/rate-chart/webhook"
}
```
*Note: `milk_type` accepts `"AUTO"` (auto-splits combined Cow + Buffalo charts across pages), `"COW"`, or `"BUFFALO"`. `file_urls` accepts 1 or more ordered page images or a PDF URL.*

* **Response (202 Accepted):**
```json
{
  "job_id": "cuid_from_nextjs",
  "status": "QUEUED",
  "message": "Rate chart parsing initiated in background."
}
```

### 4.3 Webhook Callback (Sent to Next.js)
* **Endpoint:** Delivered to `webhook_url` from job dispatch.
* **Headers:** `X-Parser-Signature: <hmac_sha256_or_bearer_token>`
* **Payload Body:**
```json
{
  "job_id": "cuid_from_nextjs",
  "dairy_id": 1,
  "status": "READY_FOR_REVIEW",
  "method": "FAT_LR",
  "axis_x": "LR",
  "axis_y": "FAT",
  "source_pages": 2,
  "confidence_score": 0.985,
  "sections": [
    {
      "milk_type": "COW",
      "banner_text": "गाय के दूध हेतु दर रु 300 प्रति किलो ठोस पदार्थ",
      "fat_range": { "min": 3.2, "max": 5.0, "step": 0.1 },
      "x_values": [25, 26, 27, 28, 29, 30],
      "grid": {
        "3.2": { "25": 28.64, "26": 30.14, "27": 32.87, "28": 34.62, "29": 35.37, "30": 36.12 },
        "3.3": { "25": 29.06, "26": 30.56, "27": 33.23, "28": 34.98, "29": 35.73, "30": 36.48 }
      },
      "flagged_cells": [
        {
          "page": 1,
          "fat": 4.2,
          "x": 27,
          "value": 86.47,
          "suggested_value": 36.47,
          "confidence": 0.96,
          "reason": "Unusual price spike. Expected ~₹36.47 based on neighbors, but found ₹86.47 (likely 3 misread as 8)."
        }
      ]
    },
    {
      "milk_type": "BUFFALO",
      "banner_text": "भैंस के दूध हेतु दर रुपये 820.00 प्रतिकिलो फैट",
      "fat_range": { "min": 5.1, "max": 10.0, "step": 0.1 },
      "x_values": [25, 26, 27, 28, 29, 30],
      "grid": {
        "5.1": { "25": 37.29, "26": 39.48, "27": 40.23, "28": 41.82, "29": 41.82, "30": 42.48 },
        "7.3": { "25": 58.09, "26": 59.86, "27": 59.86, "28": 60.34, "29": 61.09, "30": 61.84 }
      },
      "flagged_cells": []
    }
  ],
  "warnings": [
    "1 cell had a price spike anomaly"
  ],
  "error_message": null
}
```

### 4.4 Validation Engine & Price Anomaly Detection (`validator.py`)
To prevent costly financial errors, the microservice runs automated mathematical and business-rule validation **independently per milk-type section** (`COW`, `BUFFALO`) prior to dispatching the webhook:

1. **Rule 1: Per-Section Monotonicity Check (Non-Decreasing Rates)**
   - Within the same milk type, as Fat increases (with constant LR/SNF), milk price must **increase or stay flat** ($\text{Rate}_{f+1, x} \ge \text{Rate}_{f, x}$).
   - Within the same milk type, as LR/SNF increases (with constant Fat), milk price must **increase or stay flat** ($\text{Rate}_{f, x+1} \ge \text{Rate}_{f, x}$).
   - Evaluating sections separately prevents false positives across Cow $\rightarrow$ Buffalo formula transitions (e.g. Fat `5.0` $\rightarrow$ `5.1`).
   - Any price drop within a section is instantly flagged as an anomaly.

2. **Rule 2: Sudden Spike / Delta ($\Delta$) Check**
   - Adjacent step increments follow predictable differentials (typically +₹0.20 to +₹0.40 per 0.1 Fat).
   - If a step jump deviates significantly (e.g. > 3× the average step delta), it is flagged.

3. **Rule 3: 4-Neighbor Cross Check (Local Outlier Detection)**
   - For any cell $(Fat, LR)$, the validator computes the average of its immediate non-empty neighbors (Above, Below, Left, Right).
   - If $| \text{Value} - \text{Expected Average} | > \text{Threshold}$ (e.g. ₹2.00), it flags the cell with a calculated `suggested_value` (e.g. catching ₹85.20 where ₹35.20 was expected).

4. **Rule 4: Low OCR Confidence Threshold**
   - For scanned images, any cell detected by PaddleOCR with recognition confidence below `0.70` is flagged for manual review.

### 4.5 Human-in-the-Loop Review UI (Next.js)
When the Next.js app receives `flagged_cells`:
1. The admin is presented with an interactive, editable table preview.
2. Flagged cells glow with a yellow/red warning border and display tooltip reasons.
3. The admin can click, inline-edit any suspicious number, or accept the `suggested_value`.
4. Upon clicking **"Confirm & Apply Rates"**, the reviewed rates are safely batch-inserted into PostgreSQL.

---

## 5. Technology Stack & Decision Matrix

| Role | Technology | Rationale |
| :--- | :--- | :--- |
| **Runtime** | Python 3.11+ | High performance, rich computer vision & numerical libraries |
| **Framework** | FastAPI + Uvicorn | Async-first, automatic OpenAPI documentation, high throughput |
| **Digital PDF Extractor** | `pdfplumber` | Extracts digital table text & coordinates with 100% mathematical precision |
| **OCR Engine** | `PaddleOCR` (PP-OCRv4) | Lightweight, fast mobile model, highly accurate on numeric tables |
| **Image Preprocessing** | `OpenCV` + `Pillow` | Grayscale, adaptive binarization, deskewing |
| **Validation** | `Pydantic v2` | Strict data validation, eliminates malformed matrices |
| **HTTP Client** | `httpx` | Async client with exponential backoff for webhook delivery |

---

## 6. Local Setup & Development

### Prerequisites
* Python 3.11 or higher
* `pip` and `virtualenv`

### Quickstart

1. **Clone the repository:**
   ```bash
   git clone https://github.com/DeepakDkd/dairy-rate-parser.git
   cd dairy-rate-parser
   ```

2. **Create and activate a virtual environment:**
   ```bash
   # Windows (PowerShell)
   python -m venv venv
   .\venv\Scripts\Activate.ps1

   # Linux / macOS
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and set:
   ```env
   RATE_PARSER_SECRET_KEY="your-shared-secret-key-matching-dairy-mate"
   ENVIRONMENT="development"
   PORT=8000
   ```

5. **Run the development server:**
   ```bash
   uvicorn main:app --reload --port 8000
   ```
   Interactive Swagger docs will be available at: `http://localhost:8000/docs`

---

## 7. Render Free-Tier Deployment Strategy

1. **Memory Ceiling (512MB RAM):**
   * Multi-page PDFs are processed page-by-page via generator streams with explicit garbage collection (`gc.collect()`), keeping peak memory `< 180MB`.
2. **Cold-Start Keep-Alive:**
   * Render free web services sleep after 15 minutes of silence.
   * `dairy-mate` fires a non-blocking `GET /health` request whenever a dairy admin enters the Rate Management view, ensuring the microservice is warmed up before the user finishes uploading their file.
3. **Stateless Processing:**
   * No files are saved to disk; documents are streamed in-memory or pulled from secure object storage URLs.
