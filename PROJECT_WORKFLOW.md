# DairyMate - Project Workflow & Master Tracking Document

> **Document Status:** Active Living Document  
> **Last Updated:** 2026-11-16  
> **Purpose:** Serves as the single source of truth for the DairyMate project architecture, end-to-end workflows, entity relationships, and active work tracking. **This file is continuously updated whenever any feature is modified, added, or refactored.**

---

## 1. Project Overview & Target Audience

### 1.1 Vision
DairyMate is a B2B SaaS platform built specifically for milk collection centers, chilling centers, and private dairy businesses operating in towns and rural villages. It replaces paper-based registers (*Bahi-Khata*), manual rate calculators, and fragmented records with an accessible, high-speed digital platform.

### 1.2 Target Personas & Core Roles
| Role | User Description | Key Responsibilities / Actions | Tech Profile |
| :--- | :--- | :--- | :--- |
| **OWNER** | Dairy owner / Manager (Towns/Villages) | Manages multiple dairies, configures pricing, oversees collection & distribution, reviews finances, settles monthly accounts. | Smartphone / Desktop; prefers WhatsApp, simple UI, fast numeric entry. |
| **STAFF** | Hired staff (Collectors, Testers, Managers) | Morning/Evening shift milk intake, fat/LR testing, recording daily entries, printing slips. | High speed on mobile or tablet during rush hours. |
| **SELLER** | Dairy Farmer / Milk Producer (Owns cows/buffaloes) | Delivers raw milk twice daily to the dairy; receives periodic payouts (7, 10, or 15 days), takes cattle feed or cash advances. | Basic Android phone; prefers WhatsApp/SMS slips, regional language. |
| **BUYER** | Customer / Consumer / Tea stall / Sweet shop (*Halwai*) | Buys milk daily or on monthly subscription; pays via Cash, UPI, or monthly credit (*Udhaar*). | Prefers clear monthly bills, WhatsApp receipts, UPI payment options. |

---

## 2. Tech Stack & Infrastructure

```mermaid
graph TD
    Client["Client Devices (Mobile / Tablet / PC Web)"] --> NextApp["Next.js 15 (App Router, React 18, Tailwind CSS v4)"]
    NextApp --> NextAuth["NextAuth & Session Layer (JWT)"]
    NextApp --> Prisma["Prisma ORM v6"]
    Prisma --> Postgres["PostgreSQL Database"]
    NextApp -.-> ParserService["Rate Parser Microservice (FastAPI + PaddleOCR / pdfplumber)"]
    NextApp -.-> EmailService["Nodemailer (OTP & Notifications)"]
```

* **Frontend:** Next.js 15 (App Router), React 18, Tailwind CSS v4, Lucide React icons, Radix UI primitives, Recharts, React Hook Form, Zod.
* **Backend:** Next.js API Route Handlers, NextAuth (Credentials Provider), Prisma ORM v6.
* **Database:** PostgreSQL (Accelerate compatible).
* **Auxiliary Services:**
  * Rate Parser microservice (`dairy-rate-parser` using FastAPI, PaddleOCR, pdfplumber for matrix rate charts).
  * Transactional emails via Nodemailer.

---

## 3. Database Entities & Data Architecture

```mermaid
erDiagram
    Dairy ||--o{ User : "belongs to"
    Dairy ||--o{ StaffProfile : "employs"
    Dairy ||--o{ MilkRate : "defines"
    Dairy ||--o{ SellerEntry : "records collection"
    Dairy ||--o{ BuyerEntry : "records sales"
    Dairy ||--o{ AccountBalance : "tracks balance"
    Dairy ||--o{ Payment : "logs transactions"
    Dairy ||--o{ MonthlySettlement : "closes month"
    Dairy ||--o{ DairySubscription : "subscribes"
    
    User ||--o| StaffProfile : "has profile"
    User ||--o| AccountBalance : "has balance"
    User ||--o{ SellerEntry : "as seller"
    User ||--o{ BuyerEntry : "as buyer"
    User ||--o{ Payment : "transacts"
```

### 3.1 Model Summary
1. **`Dairy`**: Multi-tenant unit. Stores dairy profile, `pricingMode` (`FAT_LR` or `MAWA`), `mawaPricePerKg`, owner ID, and contact details.
2. **`User`**: Accounts for Owners, Staff, Sellers, and Buyers. Key fields: `phone`, `email`, `role`, `dairyId`, `status`, `password`.
3. **`StaffProfile`**: Role details (`MILK_COLLECTOR`, `MILK_TESTER`, `MANAGER`, etc.), salary, shift (`MORNING`, `EVENING`, `FULL_DAY`), join date.
4. **`MilkRate`**: Pricing matrix storing rates for `FAT` and `LR` combinations per `MilkType` (`COW` / `BUFFALO`).
5. **`SellerEntry`**: Milk procurement entry (Farmer ID, Litres, Fat, LR, MilkType, Shift, Rate, TotalAmount, Mawa metrics).
6. **`BuyerEntry`**: Milk distribution entry (Buyer ID, Litres, Rate, Shift, TotalAmount).
7. **`AccountBalance`**: Running credit/debit ledger balance per user within a dairy (`currentBalance`, pointers to last entries/payments).
8. **`Payment`**: Financial settlement (`SELLER_PAYMENT` or `BUYER_PAYMENT`) via `CASH`, `UPI`, or `BANK`.
9. **`MonthlySettlement`**: Monthly audit lock. Computes buyer/seller closing totals, closes or reopens a billing month.
10. **`Reminder` & `Notification`**: System alerts for pending payments, month closings, and custom tasks.
11. **`OtpRequest`**: Phone and Email OTP tokens with expiry and salt.

---

## 4. Current End-to-End System Workflows (As-Is)

```mermaid
flowchart TD
    subgraph AuthFlow["1. Authentication Flow"]
        A1["User Enters Mobile + Password"] --> A2["OTP Generated & Sent via Email"]
        A2 --> A3["User Enters OTP"]
        A3 --> A4{"Role Check"}
        A4 -->|Owner / Staff| A5["Owner Portal"]
        A4 -->|Seller| A6["Seller Portal"]
        A4 -->|Buyer| A7["Buyer Portal"]
    end

    subgraph CollectionFlow["2. Seller Milk Collection Flow"]
        S1["Select Dairy & Shift"] --> S2["Search & Pick Seller"]
        S2 --> S3["Input Litres, Fat %, LR, Milk Type"]
        S3 --> S4["Click 'Calculate' Button"]
        S4 --> S5["Preview Receipt Modal"]
        S5 --> S6["Click 'Submit Entry'"]
        S6 --> S7["DB Insert SellerEntry & Update AccountBalance"]
    end

    subgraph DistributionFlow["3. Buyer Milk Supply Flow"]
        B1["Select Dairy & Shift"] --> B2["Search & Pick Buyer"]
        B2 --> B3["Input Litres, Rate"]
        B3 --> B4["Click 'Calculate' Button"]
        B4 --> B5["Preview Receipt Modal"]
        B5 --> B6["Click 'Submit Entry'"]
        B6 --> B7["DB Insert BuyerEntry & Update AccountBalance"]
    end

    subgraph SettlementFlow["4. Payment & Closing Flow"]
        P1["Record Payment (Cash/UPI/Bank)"] --> P2["Update AccountBalance Ledger"]
        P2 --> P3["Month End Reconciliation"]
        P3 --> P4["Lock MonthlySettlement"]
    end
```

### 4.1 Authentication & Portals
* **Owner/Staff Route:** `/auth/login` $\rightarrow$ Enter mobile + password $\rightarrow$ Email OTP verification $\rightarrow$ Redirect to `/portal/owner` or `/dashboard/staff`.
* **Buyer/Seller Route:** `/auth/login` $\rightarrow$ Select Buyer/Seller $\rightarrow$ Enter mobile $\rightarrow$ Email OTP verification $\rightarrow$ Select Dairy $\rightarrow$ Redirect to `/portal/seller` or `/portal/buyer`.

### 4.2 Seller Milk Collection (Procurement)
1. Owner or Milk Collector navigates to `Seller Entry` (`/portal/owner/dairies/[dairyId]/sellers/create-entry`).
2. Selects Shift (Morning/Evening) and Milk Type (Cow/Buffalo).
3. Searches and selects the Seller from the dropdown.
4. Inputs Litres, Fat %, and LR.
5. Clicks **Calculate** to look up rate against `rateUtils.ts` (FAT+LR table) or Mawa formula.
6. Reviews generated receipt summary modal.
7. Clicks **Submit Entry**:
   * Creates `SellerEntry` record.
   * Increments the seller's `AccountBalance.currentBalance` (dairy owes seller money).

### 4.3 Buyer Milk Supply (Distribution)
1. Owner or Staff navigates to `Buyer Entry` (`/portal/owner/dairies/[dairyId]/buyers/create-entry`).
2. Selects Shift (Morning/Evening).
3. Searches and selects the Buyer from the dropdown.
4. Inputs Litres and agreed Rate per Litre.
5. Clicks **Calculate** $\rightarrow$ Reviews summary.
6. Clicks **Submit Entry**:
   * Creates `BuyerEntry` record.
   * Increments the buyer's `AccountBalance.currentBalance` (buyer owes dairy money).

### 4.4 Payments & Ledger
* **Seller Payouts:** Dairy records payment to seller $\rightarrow$ Decreases payable balance.
* **Buyer Collections:** Dairy collects payment from buyer $\rightarrow$ Decreases receivable balance.
* Payment modes supported: `CASH`, `UPI`, `BANK`.
* Full transaction history filterable by month with CSV export options.

### 4.5 Monthly Settlement & Closing
* Owners review total milk collected vs total milk distributed.
* Month-end snapshot locks balances via `MonthlySettlement` to prevent retroactive entry tampering.

---

## 5. Village & Town Usability Gaps (Current vs Ideal)

| Dimension | Current Implementation | Friction for Village/Town Users | Planned Optimization |
| :--- | :--- | :--- | :--- |
| **Collection Speed** | Dropdown search $\rightarrow$ 6 field inputs $\rightarrow$ Calculate button $\rightarrow$ Modal review $\rightarrow$ Submit (40–60s). | Morning queue has 50–100 farmers. 60s per farmer causes long queues and dairy owner rejection. | **Rapid Shift Entry Mode:** Farmer Code $\rightarrow$ Litres $\rightarrow$ Fat/LR $\rightarrow$ Enter auto-saves & loops in $<5$s. |
| **Authentication** | Password + Email OTP verification. | Farmers and small dairy owners do not use email; OTP in email is a major drop-off barrier. | **Phone PIN / SMS / WhatsApp OTP** or persistent device session. |
| **Party Onboarding** | Requires First Name, Last Name, Phone, Email, Address, Password. | Farmers lack email & passwords. Registering a farmer is too tedious. | **Minimal Quick-Add:** Farmer Code + Name + Mobile + Default Milk Type. |
| **Slip / Receipt** | On-screen web receipt modal only. | Farmers want immediate physical or digital proof of fat and weight. | **Bluetooth 2"/3" Thermal Slip Print** & **Instant WhatsApp message**. |
| **Other Services** | Only raw milk collection & supply tracked. | Village dairies also sell Cattle Feed (*Pashu Aahar*) on credit and provide Cash Advances (*Peshgi*). | **Feed & Advance Khata module** linked to periodic milk deductions. |
| **Language & UI** | English-only interface with complex labels. | Rural operators struggle with English terminology. | **Vernacular / Bilingual Support** (Hindi + English) with intuitive icons and colors. |

---

## 6. Work & Feature Tracker (Living Log)

This table tracks all features, UX enhancements, and structural changes across DairyMate.

| ID | Feature / Task | Module | Status | Started | Completed | Files Touched / Impacted | Description & Notes |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| **DOC-01** | Master Workflow & Project Tracker | Documentation | **COMPLETED** | 2026-11-15 | 2026-11-15 | `PROJECT_WORKFLOW.md` | Initialized comprehensive living architecture, workflows, and tracking document. |
| **UX-00** | Top-to-Bottom Interactive Prototype | UI Architecture | **COMPLETED** | 2026-11-16 | 2026-11-17 | `ui_prototype_flow.html` | Created clickable multi-screen prototype. Updated to map 100% of real API data (month nav, 4 operational cards, 4 financial cards, 7-day flow chart, multi-dairy transactions, settlement state). |
| **UX-01** | Rapid Shift Entry Mode (Single-screen quick collection) | Seller Collection | *PLANNED* | - | - | TBD | Fast numeric-only entry (Farmer Code $\rightarrow$ Litres $\rightarrow$ Fat $\rightarrow$ Enter auto-advance). |
| **UX-02** | Quick Party Onboarding (No email/password requirement) | Sellers / Buyers | *PLANNED* | - | - | TBD | Simplified 3-field onboarding for rural farmers & retail buyers. |
| **COM-01** | Thermal Slip Printing & WhatsApp Slips | Hardware / Comms | *PLANNED* | - | - | TBD | Web Bluetooth thermal print format and 1-tap WhatsApp collection slip generation. |
| **SRV-01** | Cattle Feed (*Pashu Aahar*) & Advance Khata | Allied Services | *PLANNED* | - | - | TBD | Management of cattle feed credit and cash loans with automatic milk payout deduction. |
| **AUTH-01**| Simplified Rural Login (PIN / SMS / WhatsApp) | Authentication | *ON HOLD* | 2026-11-16 | - | Current Email OTP retained | User decided to retain email OTP for zero external subscription/gateway cost. |
| **I18N-01**| Hindi / Regional Language Support | UI / Localization | *PLANNED* | - | - | TBD | Bilingual terminology (*Doodh Khareed*, *Doodh Bikri*, *Jama*, *Baki*). |

---

## 7. Update Protocol
*Whenever code or features are modified:*
1. Add or update the corresponding entry in Section 6 (`Work & Feature Tracker`).
2. If schema changes occur, update Section 3 (`Database Entities & Data Architecture`).
3. If user workflows change, update Section 4 (`Current End-to-End System Workflows`).
4. Update the **Last Updated** date at the top of this document.

