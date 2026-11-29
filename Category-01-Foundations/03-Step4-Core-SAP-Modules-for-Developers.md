# Lesson 03: Core SAP Modules for ABAP Developers

> **Covers Roadmap Step 4:** *Understand Important SAP Modules (`FI`, `CO`, `MM`, `SD`, `PP`, `EWM`, `HCM`)* `[Ref-1]`
> **Sources Bound:** `[Ref-1]`, `[Ref-6]`

---

## 1. Plain-English Core Idea

You **do not** need to become a Functional Consultant in every SAP module `[Ref-1]`. However, on real SAP projects, your job as an ABAP developer is to build reports, APIs, Fiori apps, and extensions requested by **Functional Consultants** who specialize in specific business modules `[Ref-1]`.

If an `MM` consultant asks you to *"add a tolerance validation during Purchase Order release"* or an `FI` consultant asks for *"an open customer receivables aging API"*, knowing what each module owns lets you understand the business goal immediately and write cleaner, safer ABAP solutions `[Ref-1]`, `[Ref-6]`.

---

## 2. Visual Map: How the 7 Core SAP Modules Connect

Think of the 7 modules in Step 4 as specialized departments that all feed financial impact into **Finance (`FI` & `CO`)** `[Ref-1]`, `[Ref-6]`:

```mermaid
flowchart TD
    subgraph Logistics ["Supply Chain, Manufacturing & Sales"]
        MM["SAP MM — Materials Management (Buying & Inventory)"]
        PP["SAP PP — Production Planning (Manufacturing)"]
        EWM["SAP EWM — Extended Warehouse Mgmt (Bin-Level Warehouse)"]
        SD["SAP SD — Sales & Distribution (Selling, Shipping, Billing)"]
        MM --> PP
        MM <--> EWM
        PP --> EWM
        EWM --> SD
    end

    subgraph People ["Workforce"]
        HCM["SAP HCM — Human Capital Management (Org, Time, Payroll)"]
    end

    subgraph Finance ["Financial Core (S/4HANA Universal Journal)"]
        FI["SAP FI — Financial Accounting (External Legal Reporting)"]
        CO["SAP CO — Controlling (Internal Cost & Profit Tracking)"]
        FI <--> CO
    end

    MM -- "Vendor Invoices & Inventory Value" --> FI
    PP -- "Production Costs & Variances" --> CO
    SD -- "Customer Revenue & Receivables" --> FI
    HCM -- "Salary & Benefit Postings" --> FI
    HCM -- "Department Labor Costs" --> CO
```

---

## 3. Deep-Dive Breakdown: All 7 Modules in Step 4

### 1. `SAP FI` — Financial Accounting `[Ref-1]`, `[Ref-6]`
- **Core Purpose:** Tracks every monetary transaction of the company to produce **external, legally required financial statements** (Balance Sheet, Profit & Loss Statement, Tax Reports) for governments, auditors, banks, and shareholders `[Ref-6]`.
- **Key Sub-Areas:**
  - **GL (General Ledger):** The central accounting book where all company accounts balance (`Debit = Credit`).
  - **AP (Accounts Payable):** Money the company owes to suppliers/vendors.
  - **AR (Accounts Receivable):** Money customers owe to the company.
  - **AA (Asset Accounting):** Tracking company assets (buildings, vehicles, machinery) and depreciation.
- **Typical ABAP Work in `FI`:** Bank payment file integrations, electronic tax/e-invoicing APIs, custom financial CDS analytical views, payment advice forms.

---

### 2. `SAP CO` — Controlling (Management Accounting) `[Ref-1]`, `[Ref-6]`
- **Core Purpose:** While `FI` looks *outward* for legal tax/audit compliance, **`CO` looks *inward* for internal company managers**—answering *"How much did it cost to run the IT department this quarter?"* or *"Which product line is actually profitable?"* `[Ref-6]`.
- **Key Sub-Areas:**
  - **Cost Center Accounting:** Tracking expenses by internal department (e.g., Marketing, R&D, Factory Maintenance).
  - **Profit Center Accounting:** Measuring profitability by business unit or region.
  - **Product Costing & Internal Orders:** Calculating exact manufacturing cost per unit and tracking temporary project budgets.
- **Typical ABAP Work in `CO`:** Cost allocation rules, profitability analytics (CDS/Fiori), budget-check validations.

---

### 3. `SAP MM` — Materials Management `[Ref-1]`, `[Ref-6]`
- **Core Purpose:** Manages everything a company **buys (Procurement)** and **keeps in stock (Inventory Management)** `[Ref-6]`. Drives the **Procure-to-Pay (P2P)** cycle.
- **Key Processes:** Material Master maintenance, Purchase Requisitions (PR), Purchase Orders (PO), Goods Receipts (GR), Inventory stock transfers, and Vendor Invoice Verification `[Ref-6]`.
- **Typical ABAP Work in `MM`:** Purchase Approval workflows (like Project 8 in the roadmap!), custom supplier portal APIs, barcode stock-counting apps, PO printouts/emails.

---

### 4. `SAP SD` — Sales and Distribution `[Ref-1]`, `[Ref-6]`
- **Core Purpose:** Manages everything around **selling products/services to customers, shipping them, and billing for them** `[Ref-6]`. Drives the **Order-to-Cash (O2C)** cycle.
- **Key Processes:** Customer quotations, Sales Orders, Pricing/Discounts/Taxes, Availability & Credit Checks, Outbound Deliveries, and Customer Billing/Invoicing `[Ref-6]`.
- **Typical ABAP Work in `SD`:** Custom pricing routines/formulas, e-commerce Order APIs (like Project 5 in the roadmap!), credit-block validations, order confirmation & invoice outputs.

---

### 5. `SAP PP` — Production Planning `[Ref-1]`, `[Ref-6]`
- **Core Purpose:** Plans and controls **manufacturing**—turning raw materials into finished goods on the factory floor `[Ref-6]`.
- **Key Concepts:**
  - **BOM (Bill of Materials):** The "recipe" listing exact components/quantities needed to build a product.
  - **Routing / Work Centers:** The step-by-step machines and assembly lines required.
  - **MRP (Material Requirements Planning):** Calculating what raw materials must be bought or produced to meet demand.
  - **Production Orders:** Shop-floor execution orders confirming goods produced and scrap.
- **Typical ABAP Work in `PP`:** Shop-floor scanner integrations (MES interfaces), custom label printing, production yield dashboards.

---

### 6. `SAP EWM` — Extended Warehouse Management `[Ref-1]`, `[Ref-6]`
- **Core Purpose:** While basic `MM` knows *how many* items sit in a storage location, **`EWM` manages complex, high-volume warehouses down to the exact physical aisle, rack, shelf, and bin** `[Ref-6]`.
- **Key Processes:** Inbound putaway strategies, wave picking, packing stations, RF handheld scanner queues, yard/dock management, and automated conveyor/robot integration `[Ref-6]`.
- **Typical ABAP Work in `EWM`:** Mobile/RF scanner screen extensions, automated warehouse hardware APIs, custom wave-picking rules, shipping carrier integrations.

---

### 7. `SAP HCM` — Human Capital Management `[Ref-1]`, `[Ref-6]`
- **Core Purpose:** Manages the company's **workforce** from hire to retire `[Ref-6]`.
- **Key Sub-Areas:** Organizational Management (positions, reporting hierarchy), Personnel Administration (employee master records), Time Management (shifts, attendance, leave), and Payroll `[Ref-6]`.
- **Modern Cloud Context (`[Ref-6]`):** Many modern enterprises pair or transition core HR into **SAP SuccessFactors** (SAP's cloud HR suite), making integrations between S/4HANA (`FI`/`CO`/Employee data) and SuccessFactors a very common real-world SAP integration scenario!
- **Typical ABAP Work in `HCM`:** Strict authorization checks (payroll/HR data is ultra-sensitive!), SuccessFactors employee replication integrations, payslip forms, statutory labor/tax reports.

---

## 4. Two Must-Know S/4HANA Architectural Shifts (Official SAP Context `[Ref-6]`)

When speaking with senior SAP consultants or interviewers in 2027, knowing how S/4HANA modernized traditional ERP modules immediately sets you apart:

1. **Universal Journal (`ACDOCA`) in `FI` + `CO`:**
   - In older SAP ECC systems, `FI` and `CO` stored numbers in separate tables that constantly needed reconciliation.
   - In **SAP S/4HANA**, `FI` and `CO` postings are unified into a **single line-item source-of-truth table called `ACDOCA` (the Universal Journal)** `[Ref-6]`.
2. **Business Partner (`BP`) in `MM` + `SD` + `FI`:**
   - In older SAP ECC, Customers (`SD`/`AR`) and Vendors (`MM`/`AP`) were maintained separately—even if the same company was both your customer *and* your supplier!
   - In **SAP S/4HANA**, Customers and Suppliers are unified under one central **Business Partner (`BP`)** master data model `[Ref-6]`.

---

## 5. How Functional Consultants & ABAP Developers Work Together

On real enterprise SAP projects, you rarely guess business rules alone:

```mermaid
flowchart LR
    B["Business Stakeholder (e.g., Finance Manager)"] --> FC["Functional Consultant (e.g., SAP FI / MM Specialist)"]
    FC -- "Writes Functional Spec (FS: Business Rules & Process)" --> TC["ABAP Developer (You!)"]
    TC -- "Writes Technical Spec (TS) + Builds CDS / RAP / ABAP + Unit Tests" --> QA["Joint Testing in QAS"]
```

- **Functional Consultant** owns *what* the business process needs and configures standard SAP settings.
- **ABAP Developer** owns *how* to design and build clean, upgrade-safe, high-performance custom extensions, APIs, and apps when standard configuration isn't enough `[Ref-1]`.

---

## 6. Key Takeaways & Verified References

1. **`FI` vs. `CO`:** `FI` = external legal accounting; `CO` = internal cost & profit management (unified in S/4HANA via `ACDOCA`) `[Ref-1]`, `[Ref-6]`.
2. **`MM` vs. `SD` vs. `PP` vs. `EWM`:** `MM` buys & tracks stock; `PP` manufactures; `EWM` runs bin-level warehouse operations; `SD` sells, ships, and bills `[Ref-1]`, `[Ref-6]`.
3. **`HCM`:** Manages people, time, and payroll (often integrated with cloud **SAP SuccessFactors**) `[Ref-1]`, `[Ref-6]`.

### References Used in This Lesson
- **`[Ref-1]`** DotCube Technologies — *How to Become an ABAP Developer in 2027: Complete Roadmap (Step 4 & Common Mistake #3: Ignoring Business Knowledge)*: https://www.dotcubetechnologies.com/blogs/how-to-become-abap-developer-2027?hl=en-IN
- **`[Ref-6]`** SAP Help Portal — *SAP S/4HANA Product Assistance (Finance, Controlling, Sourcing & Procurement, Sales, Manufacturing, Extended Warehouse Management, Human Resources)*: https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE

---

**Previous:** [← 02-Step2-and-Step3-SAP-and-ERP-Architecture.md](./02-Step2-and-Step3-SAP-and-ERP-Architecture.md) | **Next Up:** [04-Step5-and-Step6-SAP-GUI-and-TCodes.md →](./04-Step5-and-Step6-SAP-GUI-and-TCodes.md)
