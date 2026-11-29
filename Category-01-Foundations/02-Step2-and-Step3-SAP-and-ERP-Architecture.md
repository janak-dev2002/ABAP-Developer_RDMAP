# Lesson 02: What SAP Does & SAP ERP System Architecture

> **Covers Roadmap Step 2 (*Understand SAP*) & Step 3 (*Learn SAP ERP Fundamentals*)** `[Ref-1]`
> **Sources Bound:** `[Ref-1]`, `[Ref-2]`, `[Ref-3]`, `[Ref-6]`

---

## 1. Plain-English Core Idea

Before touching ABAP syntax, you must understand **what SAP actually does** `[Ref-1]`.

Imagine a large retail or manufacturing company without ERP:
- Sales uses one app, the Warehouse uses Excel spreadsheets, Procurement uses emails, and Accounting uses separate bookkeeping software.
- When a customer places an order, nobody knows in real time if the item is in stock, whether the customer has unpaid bills, or when revenue hits the general ledger.

**ERP (Enterprise Resource Planning)** acts as the **central nervous system** of an organization `[Ref-2]`. It connects Finance, Sales, Procurement, Inventory, Manufacturing, HR, and Supply Chain into **one integrated system with a single source of truth** `[Ref-1]`, `[Ref-2]`.

**SAP** is the world's leading provider of enterprise ERP software (with **SAP S/4HANA** as its modern flagship ERP suite), and **ABAP code lives directly inside these cross-department business workflows** `[Ref-1]`, `[Ref-6]`.

---

## 2. Step 2 Deep Dive: End-to-End Business Workflows (Where ABAP Lives)

### Workflow A: Order-to-Cash (O2C) — Selling to a Customer
This is the exact cross-department flow highlighted in Step 2 of the roadmap `[Ref-1]`, `[Ref-6]`:

```mermaid
flowchart LR
    O1["1. Customer Order"] --> O2["2. Sales (SD)"]
    O2 --> O3["3. Inventory Check (MM)"]
    O3 --> O4["4. Warehouse Pick/Pack (EWM)"]
    O4 --> O5["5. Outbound Delivery (SD)"]
    O5 --> O6["6. Customer Billing (SD)"]
    O6 --> O7["7. Financial Posting (FI/CO)"]
```

**Where does an ABAP Developer step into this flow?** `[Ref-1]`
- **At Step 2 (Sales):** Writing a custom validation rule (e.g., *"Block hazardous chemical orders if the customer lacks a valid safety permit"*).
- **At Step 4/5 (Warehouse/Delivery):** Building an API or integration to send shipping labels to external courier systems like DHL or FedEx.
- **At Step 6 (Billing):** Generating a custom branded tax invoice PDF or electronic government e-invoice.
- **At Step 7 (Finance):** Building custom revenue analytics using CDS views for the CFO.

### Workflow B: Procure-to-Pay (P2P) — Buying from a Supplier
The mirror workflow when a company buys raw materials or services `[Ref-6]`:

```mermaid
flowchart LR
    P1["1. Purchase Requisition (Internal Need)"] --> P2["2. Purchase Order to Vendor (MM)"]
    P2 --> P3["3. Goods Receipt at Warehouse (MM/EWM)"]
    P3 --> P4["4. Invoice Verification - 3-Way Match (MM)"]
    P4 --> P5["5. Accounts Payable Payment (FI)"]
```

> **Developer Takeaway:** Notice how a single action in the Warehouse (**Goods Receipt**) automatically creates an accounting entry in **Finance**! Because SAP modules are tightly integrated, an ABAP developer must never break standard accounting/inventory integrity by blindly editing database tables directly `[Ref-1]`, `[Ref-6]`.

---

## 3. Step 3 Deep Dive: SAP ERP Fundamentals

Step 3 of the roadmap requires mastering **four foundational pillars** of every SAP ERP system `[Ref-1]`:

### Pillar 1: Master Data vs. Transaction Data `[Ref-1]`, `[Ref-6]`

Every table you query in ABAP will hold primarily one of three data categories (with Master and Transaction Data being the two business pillars in Step 3):

| Data Category | Plain-English Meaning | How Often Does It Change? | Real SAP Examples |
| :--- | :--- | :--- | :--- |
| **Master Data** | Core business "nouns" (entities) shared across departments. Created once, referenced thousands of times. | **Rarely** (only when an address, bank account, or product spec changes). | **Business Partner** (Customer / Supplier), **Material Master** (Product), **Employee**, **GL Account** `[Ref-6]`. |
| **Transaction Data** | Daily business "events" (documents) generated when operations happen, always referencing Master Data. | **Constantly** (thousands or millions of new rows created every day; usually Header + Line Items). | **Sales Orders**, **Purchase Orders**, **Material Movements**, **Invoices**, **Accounting Journal Entries** `[Ref-1]`, `[Ref-6]`. |
| *(Bonus Context)* **Configuration / Organizational Data** | System settings defining how the company is structured (currencies, tax codes, plants). | **Very Rarely** (set up during project implementation/customizing). | Company Codes, Plants, Tax Codes `[Ref-3]`. |

---

### Pillar 2: Organizational Structure `[Ref-1]`, `[Ref-6]`

SAP maps a real-world multinational corporation into a strict hierarchy of **Organizational Units**:

```mermaid
flowchart TD
    CL["SAP Client (e.g., Client 100 — Entire Corporate Group)"]
    CC1["Company Code 1000 (e.g., Legal Entity Sri Lanka — Independent Balance Sheet)"]
    CC2["Company Code 2000 (e.g., Legal Entity Singapore — Independent Balance Sheet)"]
    PL1["Plant 1100 (Colombo Manufacturing / Distribution Site)"]
    SL1["Storage Location 0001 (Raw Materials)"]
    SL2["Storage Location 0002 (Finished Goods)"]
    SO1["Sales Organization 1000 (Domestic Sales Unit)"]

    CL --> CC1
    CL --> CC2
    CC1 --> PL1
    CC1 --> SO1
    PL1 --> SL1
    PL1 --> SL2
```

- **Company Code:** The smallest legal unit for which a complete, independent set of financial statements (Balance Sheet & Profit/Loss) is published `[Ref-6]`.
- **Plant:** An operational facility—a factory, distribution center, regional warehouse, or service hub `[Ref-6]`.
- **Why ABAP Developers Care:** Almost every enterprise SQL query or authorization check filters by Organizational Units (e.g., *"Show open Purchase Orders only for Company Code `1000` and Plant `1100`"*).

---

### Pillar 3: SAP Systems & SAP Clients (`MANDT`) `[Ref-1]`, `[Ref-3]`

When you log into an SAP system, the very first field on the login screen is **Client** (a 3-digit number like `100`, `200`, or `800`) `[Ref-3]`, `[Ref-5]`.

- **What is an SAP Client?** A **self-contained commercial, organizational, and data unit** inside one physical SAP system `[Ref-3]`.
- **Database Representation (`MANDT`):** Almost every business database table in SAP has **`MANDT`** (short for German *Mandant* = Client) as its **very first primary key column** `[Ref-3]`.
  - Users logged into Client `100` automatically see *only* rows where `MANDT = '100'`. ABAP SQL filters by the current logged-in client automatically!

> [!IMPORTANT]
> **The Golden Rule of SAP Clients (Official SAP Architecture `[Ref-3]`):**
> - **Business Data (Master & Transaction Data) is Client-Dependent:** Creating a Sales Order in Client `100` is completely invisible to Client `200` on the same server.
> - **ABAP Repository Objects (Programs, Classes, Tables, CDS Views) are Cross-Client:** If you modify an ABAP program in Client `100` of the Development server, **Client `200` on that exact same Development server sees your code change immediately!**
> - That is *why* companies cannot put Development and Live Production inside two clients of the same physical server—they must use separate systems! `[Ref-3]`

---

### Pillar 4: The 3-System Enterprise Landscape (`DEV → QAS → PRD`) `[Ref-1]`, `[Ref-3]`

To protect live business operations, enterprise SAP landscapes separate environments across at least **three distinct SAP systems** `[Ref-1]`, `[Ref-3]`:

```mermaid
flowchart LR
    subgraph DEV ["1. Development System (DEV)"]
        D1["ABAP Developers write code & unit test"]
        D2["Functional Consultants configure settings"]
    end

    subgraph QAS ["2. Quality / Testing System (QAS)"]
        Q1["Integration Testing & Regression Testing"]
        Q2["Business User Acceptance Testing (UAT)"]
    end

    subgraph PRD ["3. Production System (PRD)"]
        P1["Live Company Operations & Real Money"]
        P2["Direct code editing is STRICTLY LOCKED"]
    end

    DEV -- "Release Transport Request (CTS)" --> QAS
    QAS -- "Approve & Import Transport (TMS)" --> PRD
```

1. **Development (`DEV`):** Your workshop. Every time you create or edit an ABAP object, SAP asks you to save it into a **Transport Request** (like a tracked change package) `[Ref-1]`, `[Ref-3]`.
2. **Quality Assurance (`QAS`):** Your staging/testing gate, usually containing realistic test data. Once your code passes unit testing in `DEV`, you **release** your Transport Request, and SAP's **Transport Management System (TMS)** imports it into `QAS` for testers and business users to verify `[Ref-3]`.
3. **Production (`PRD`):** The live system running factories, payroll, and customer orders. Developers **cannot** directly edit code in `PRD`. Only approved transports that passed `QAS` testing are imported into `PRD` `[Ref-1]`, `[Ref-3]`. *(You will master Transport Management in detail in Step 78!)*

---

## 4. Key Takeaways & Verified References

1. **SAP = Integrated Business Workflows:** Actions in Sales or Purchasing ripple immediately into Inventory and Finance (`Order-to-Cash` and `Procure-to-Pay`) `[Ref-1]`, `[Ref-2]`, `[Ref-6]`.
2. **Master Data vs. Transaction Data:** Master data = long-lived nouns (Customer, Material); Transaction data = daily business events (Sales Order, Invoice) `[Ref-1]`, `[Ref-6]`.
3. **Clients (`MANDT`) vs. Systems (`DEV/QAS/PRD`):** Business data is isolated per Client (`MANDT`), whereas ABAP code is Cross-Client across a system—so code is always written in `DEV`, tested in `QAS`, and transported safely to `PRD` `[Ref-1]`, `[Ref-3]`.

### References Used in This Lesson
- **`[Ref-1]`** DotCube Technologies — *How to Become an ABAP Developer in 2027: Complete Roadmap (Steps 2, 3 & 78)*: https://www.dotcubetechnologies.com/blogs/how-to-become-abap-developer-2027?hl=en-IN
- **`[Ref-2]`** SAP Official — *What is ERP? The Essential Guide*: https://www.sap.com/products/erp/what-is-erp.html
- **`[Ref-3]`** SAP Learning — *Introducing SAP ABAP Platform Fundamentals*: https://learning.sap.com/courses/introducing-sap-abap-platform-fundamentals
- **`[Ref-5]`** SAP Help Portal — *SAP GUI for Windows Documentation*: https://help.sap.com/docs/sap_gui_for_windows
- **`[Ref-6]`** SAP Help Portal — *SAP S/4HANA Product Assistance*: https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE

---

**Previous:** [← 01-Step1-Programming-Bridge-for-ABAP.md](./01-Step1-Programming-Bridge-for-ABAP.md) | **Next Up:** [03-Step4-Core-SAP-Modules-for-Developers.md →](./03-Step4-Core-SAP-Modules-for-Developers.md)
