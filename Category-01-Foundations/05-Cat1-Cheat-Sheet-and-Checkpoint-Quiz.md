# Lesson 05: Category 1 Cheat Sheet & 15-Question Checkpoint Quiz

> **Covers Roadmap Steps 1–6 (Complete Category 1 Mastery Check)** `[Ref-1]`
> **Sources Bound:** `[Ref-1]` through `[Ref-8]`

---

## Part A: 5-Minute Rapid-Revision Cheat Sheet

### 1. Programming Bridge (Step 1) `[Ref-1]`, `[Ref-8]`
- **Statement terminator:** Period `.`
- **Collections in memory:** **Internal Tables** (`Standard`, `Sorted`, `Hashed`) — ABAP's equivalent of `ArrayList` / `TreeSet` / `HashMap`.
- **Single row structure:** **Structure** (like a Java DTO / `record`).
- **Financial numbers:** Packed decimal (`TYPE p`) prevents floating-point rounding bugs.
- **Modern ABAP default:** Prefer **OO ABAP** (Classes, Interfaces, `TRY...CATCH`) and **native ABAP SQL** over legacy procedural code.

### 2. SAP Workflows & ERP Pillars (Steps 2 & 3) `[Ref-1]`, `[Ref-2]`, `[Ref-3]`, `[Ref-6]`
- **Order-to-Cash (O2C):** `Customer Order → Sales (SD) → Inventory (MM) → Warehouse (EWM) → Delivery (SD) → Billing (SD) → Finance (FI/CO)` `[Ref-1]`.
- **Procure-to-Pay (P2P):** `Purchase Requisition → Purchase Order (MM) → Goods Receipt (MM/EWM) → Invoice Verification (MM) → Payment (FI)` `[Ref-6]`.
- **Master Data vs. Transaction Data:**
  - *Master Data* = Long-lived nouns (`Business Partner`, `Material Master`, `GL Account`).
  - *Transaction Data* = Daily business events (`Sales Order`, `Purchase Order`, `Invoice`).
- **SAP Client (`MANDT`):**
  - *Business Data* = **Client-Dependent** (isolated per client number like `100` vs. `200`).
  - *ABAP Code / Repository Objects* = **Cross-Client** (shared across all clients on that server!).
- **3-System Landscape:** `Development (DEV) → Quality / Testing (QAS) → Production (PRD)` moved via **Transport Requests** (`PRD` is locked against direct coding).

### 3. The 7 Core SAP Modules (Step 4) `[Ref-1]`, `[Ref-6]`
| Module | Full Name | Core Business Responsibility |
| :---: | :--- | :--- |
| **`FI`** | Financial Accounting | External legal statements (GL, AP, AR, Assets) — S/4HANA `ACDOCA` |
| **`CO`** | Controlling | Internal cost centers, profit centers, product costing — S/4HANA `ACDOCA` |
| **`MM`** | Materials Management | Purchasing (PR/PO), inventory stock, vendor invoice verification |
| **`SD`** | Sales and Distribution | Customer orders, pricing, shipping/deliveries, customer billing |
| **`PP`** | Production Planning | Manufacturing: BOMs, routings, MRP, shop-floor production orders |
| **`EWM`** | Extended Warehouse Mgmt | Bin-level complex warehouse putaway, wave picking, packing, RF scanners |
| **`HCM`** | Human Capital Management | Org structure, employee records, time, payroll (+ cloud **SuccessFactors**) |

### 4. SAP GUI Commands & 9 Essential T-Codes (Steps 5 & 6) `[Ref-1]`, `[Ref-5]`, `[Ref-7]`
- **Command Field Shortcuts:** `/n` (exit current), `/nXXXX` (switch in same window), `/oXXXX` (open in new window), `/i` (close window), `/nex` (instant logoff), `/h` (debug next action), `System → Status` (inspect System/Client/Program).
- **The 9 Developer T-Codes (`[Ref-1]`):**
  - **Code & Workbench:** `SE80` (Object Navigator), `SE38` (ABAP Editor), `SE24` (Class Builder), `SE37` (Function Builder)
  - **Data Model:** `SE11` (ABAP Dictionary)
  - **Ops & Crash Analysis:** `ST22` (Runtime Short Dumps), `SM37` (Background Jobs)
  - **Performance & SQL:** `SAT` (ABAP Runtime Profiler), `ST05` (SQL / Performance Trace)
  - **2027 Rule:** Modern CDS, RAP, and ABAP Cloud **require ADT in Eclipse** `[Ref-1]`, `[Ref-7]`.

---

## Part B: 15-Question Checkpoint Quiz

Test yourself honestly! Try answering each scenario in your head before clicking **Reveal Answer**. Aim for **13 / 15 or higher** before moving to Category 2.

---

**Q1. You come from Java where you store 5,000 database records in an `ArrayList<Order>` or `HashMap<String, Order>`. What is the core ABAP data structure used for this, and what are its three types?**
<details>
<summary>Reveal Answer</summary>

**Internal Tables**, which come in three types: **Standard Tables** (sequential, like `ArrayList`), **Sorted Tables** (automatically sorted by key), and **Hashed Tables** (fast key lookup, like `HashMap`/`HashSet`) `[Ref-1]`.
</details>

---

**Q2. Why do professional ABAP programs prefer centralized ABAP Dictionary (DDIC) types and Packed Decimals (`TYPE p`) over scattering raw primitive types or floats everywhere?**
<details>
<summary>Reveal Answer</summary>

Centralized **DDIC types** ensure business fields (like Customer ID or Currency Amount) share the exact same technical definition and business meaning across thousands of programs, while **Packed Decimals (`p`)** guarantee exact decimal arithmetic without binary floating-point rounding errors in financial calculations `[Ref-1]`.
</details>

---

**Q3. Trace the 7 stages of the Order-to-Cash (O2C) workflow from Step 2 of the roadmap in order.**
<details>
<summary>Reveal Answer</summary>

`Customer Order → Sales → Inventory → Warehouse → Delivery → Billing → Finance` `[Ref-1]`.
</details>

---

**Q4. Classify each of the following as either *Master Data* or *Transaction Data*: (a) A Supplier's bank details & address, (b) Today's Purchase Order #45000192, (c) Product #MAT-900 weight & unit of measure, (d) An Accounting Journal Entry posted 5 minutes ago.**
<details>
<summary>Reveal Answer</summary>

- **(a) Supplier details:** Master Data
- **(b) Purchase Order #45000192:** Transaction Data
- **(c) Product #MAT-900:** Master Data
- **(d) Accounting Journal Entry:** Transaction Data `[Ref-1]`, `[Ref-6]`.
</details>

---

**Q5. On Development Server `S4D`, your teammate is testing in Client `200` while you edit ABAP class `ZCL_PRICING` in Client `100`. Will your code change affect your teammate in Client `200`? What if you create a test Sales Order in Client `100`—will they see that Sales Order in Client `200`?**
<details>
<summary>Reveal Answer</summary>

- **Code change (`ZCL_PRICING`):** **YES!** ABAP Repository objects (programs, classes, tables, CDS views) are **Cross-Client**, so Client `200` on the same server sees your activated code change immediately `[Ref-3]`.
- **Sales Order:** **NO!** Business data (Master & Transaction Data) is **Client-Dependent** (isolated by the `MANDT` column), so a Sales Order created in Client `100` is invisible in Client `200` `[Ref-3]`.
</details>

---

**Q6. An urgent bug appears in Production (`PRD`). A business user asks you to log into `PRD` and quickly edit two lines of ABAP code directly. How does SAP architecture handle this, and why?**
<details>
<summary>Reveal Answer</summary>

Direct code editing in **Production (`PRD`)** is strictly locked `[Ref-3]`. You must fix and unit-test the code in **Development (`DEV`)**, capture it in a **Transport Request**, release and test it in **Quality (`QAS`)**, and then import the approved transport into **Production (`PRD`)** `[Ref-1]`, `[Ref-3]`.
</details>

---

**Q7. What is the key difference between `SAP FI` and `SAP CO`? And how did SAP S/4HANA modernize how their data is stored?**
<details>
<summary>Reveal Answer</summary>

- **`SAP FI` (Financial Accounting)** focuses on **external** legal/statutory reporting (Balance Sheet, P&L, Taxes, AP/AR).
- **`SAP CO` (Controlling)** focuses on **internal** management cost & profitability tracking (Cost Centers, Profit Centers, Product Costing) `[Ref-1]`, `[Ref-6]`.
- In **SAP S/4HANA**, both `FI` and `CO` line items are unified into one single-source-of-truth table called **`ACDOCA` (the Universal Journal)** `[Ref-6]`.
</details>

---

**Q8. Match each business scenario to the right SAP module (`MM`, `SD`, `PP`, `EWM`, or `HCM`):**
1. Calculating a factory's Bill of Materials (BOM) and shop-floor Production Orders
2. Directing a forklift operator via RF scanner to Rack 04, Bin B-12 for wave picking
3. Running monthly employee payroll and tracking shift attendance
4. Pricing a customer order, checking credit limit, and creating an outbound invoice
5. Raising a Purchase Order to an external raw-material vendor
<details>
<summary>Reveal Answer</summary>

1 → **`SAP PP`** | 2 → **`SAP EWM`** | 3 → **`SAP HCM`** | 4 → **`SAP SD`** | 5 → **`SAP MM`** `[Ref-1]`, `[Ref-6]`.
</details>

---

**Q9. In SAP S/4HANA, how are Customers and Suppliers (Vendors) modeled as Master Data compared to legacy SAP ECC?**
<details>
<summary>Reveal Answer</summary>

They are unified into a single central master-data model called **Business Partner (`BP`)** `[Ref-6]`.
</details>

---

**Q10. You are currently viewing a report inside `SE38` in SAP GUI. You want to inspect a database table in `SE11` *in a brand-new window* without closing or losing your `SE38` screen. Exact characters to type in the Command Field?**
<details>
<summary>Reveal Answer</summary>

**`/oSE11`** (where `/o` opens a new parallel SAP GUI session window; typing `/nSE11` would replace your current window instead!) `[Ref-5]`.
</details>

---

**Q11. A Functional Consultant sends you a screenshot of an unfamiliar SAP GUI screen and asks what program is running behind it, plus what happens when they click the "Save" button. Which menu option and which Command Field shortcut help you immediately?**
<details>
<summary>Reveal Answer</summary>

1. **`System → Status...`** shows the exact current Transaction Code, Program Name, Screen Number, System ID, and Client `[Ref-5]`.
2. Typing **`/h`** in the Command Field before clicking "Save" turns on the **ABAP Debugger** right as the button logic executes!
</details>

---

**Q12. Users report that a custom screen crashed yesterday afternoon with a runtime error screen. Which T-Code do you open first to investigate, and what information will you find there?**
<details>
<summary>Reveal Answer</summary>

**`ST22` (ABAP Runtime Error / Short Dump Analysis)** `[Ref-1]`. It records the exact exception name, timestamp, user, failing line of ABAP code, full call stack, and variable values at the moment of the crash `[Ref-1]`.
</details>

---

**Q13. An overnight batch program that syncs inventory at 2:00 AM failed to send its summary output. Which T-Code do you use to check its execution status, job log, and output spool?**
<details>
<summary>Reveal Answer</summary>

**`SM37` (Background Job Overview)** `[Ref-1]`.
</details>

---

**Q14. A custom report takes 4 minutes to run, and you aren't sure whether the bottleneck is a slow HANA `SELECT` query or a nested `LOOP` in ABAP memory. Which two T-Codes from Step 6 are built specifically to measure those two sides?**
<details>
<summary>Reveal Answer</summary>

- **`ST05` (Performance / SQL Trace):** Measures exact database SQL queries, execution milliseconds, and index usage.
- **`SAT` (ABAP Runtime Analysis):** Measures ABAP application-server execution time (loops, method calls, internal table reads) `[Ref-1]`.
</details>

---

**Q15. Why can't a 2027 ABAP developer rely *only* on SAP GUI (`SE80` / `SE38` / `SE24`) for their career?**
<details>
<summary>Reveal Answer</summary>

Modern SAP development artifacts—including **CDS View Entities**, **RAP Business Objects & Behavior Definitions**, **Service Definitions/Bindings**, and **ABAP Cloud** objects—**cannot** be created in SAP GUI; they require **ABAP Development Tools (ADT) for Eclipse** `[Ref-1]`, `[Ref-7]`.
</details>

---

## Congratulations on Completing Category 1!

Once you can comfortably answer **13+ out of 15** questions above, you have built the exact SAP business & architectural foundation needed to write real ABAP code.

- Return to [00-Cat1-Learning-Guide-and-Tracker.md](./00-Cat1-Learning-Guide-and-Tracker.md) to check off your boxes, or
- Head back to the master [ABAP_2027_High_Level_Roadmap.md](../ABAP_2027_High_Level_Roadmap.md) when you're ready to start **Category 2: Core & Modern ABAP Language (`Steps 7–18, 32–35`)**!
