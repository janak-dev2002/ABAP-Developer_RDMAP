# Lesson 01: The ABAP Dictionary (DDIC), Domains & Data Elements

> **Covers Roadmap Steps 19 & 20** `[Ref-1]`
> - **Step 19:** *Learn the ABAP Dictionary*
> - **Step 20:** *Learn Domains and Data Elements*
>
> **Sources Bound:** `[Ref-1]`, `[Ref-2]`, `[Ref-3]`, `[Ref-4]`, `[Ref-5]`, `[Ref-9]`, `[Ref-11]`, `[Ref-13]`

---

## 1. Plain-English Core Idea

In ordinary Java, Python, or Node.js projects, database schemas (`CREATE TABLE ...` in SQL scripts), backend DTO classes, UI field labels, and dropdown validation lists often live in **separate files** that slowly drift out of sync.

SAP solved this decades ago with the **ABAP Dictionary (DDIC)**—an **active, system-wide central metadata repository** built directly into the ABAP platform `[Ref-1]`, `[Ref-3]`, `[Ref-5]`. When you define and activate a business type or database table in the ABAP Dictionary:
1. The underlying **SAP HANA physical table** is created or adjusted automatically `[Ref-5]`.
2. Every **ABAP class, report, function module, and CDS view** can immediately reference that global type with zero duplication `[Ref-5]`.
3. Field labels, input lengths, currency decimal rules, `F1` documentation, and `F4` value helps stay **100% consistent** across thousands of programs `[Ref-3]`, `[Ref-5]`.

---

## 2. Step 19 Deep Dive: The 8 Core ABAP Dictionary Objects

Step 19 requires understanding **all 8 classic & modern DDIC object categories** `[Ref-1]`, `[Ref-3]`, `[Ref-5]`:

```mermaid
flowchart TD
    DDIC["ABAP Dictionary (DDIC — SE11 / Eclipse ADT)"]

    subgraph Types ["1. Reusable Type Definitions"]
        DOM["Domains (Technical Type, Length & Value Range)"]
        DTEL["Data Elements (Business Labels & Semantics)"]
        STR["Structures (Reusable Multi-Field Record Shapes)"]
        TTYP["Table Types (Global Internal Table Blueprints)"]
        DOM --> DTEL --> STR --> TTYP
    end

    subgraph DB ["2. Database Objects"]
        TABL["Database Tables (Physical Transparent Tables on HANA)"]
        VIEW["Classic DDIC Views (Superseded by CDS View Entities)"]
    end

    subgraph Services ["3. Runtime Services"]
        SHLP["Search Helps (F4 Input Value Lists)"]
        ENQU["Lock Objects (SAP LUW Concurrent Write Locks)"]
    end

    DDIC --> Types
    DDIC --> DB
    DDIC --> Services
    DTEL --> TABL
```

### Complete Reference Map of All 8 DDIC Artifacts `[Ref-1]`, `[Ref-3]`, `[Ref-5]`, `[Ref-11]`

| # | DDIC Object | Naming Convention (Custom) | What It Does | Classic (`SAP GUI SE11`) vs. 2027 Cloud (`Eclipse ADT`) Status |
| :-: | :--- | :---: | :--- | :--- |
| **1** | **Domains** | `ZD*` / `ZDOM_*` | Defines purely **technical properties** (data type, length, decimals, output length, fixed value ranges) shared by multiple Data Elements `[Ref-1]`, `[Ref-5]`. | Supported in both `SE11` & `ADT` form editor. *(Modern alternative for fixed values: **CDS Enumerated Types**)* `[Ref-5]`. |
| **2** | **Data Elements** | `ZDE_*` / `Z*_DE` | Adds **business meaning** (field labels, `F1` documentation, search help) on top of a Domain or built-in DDIC type `[Ref-1]`, `[Ref-5]`. | Supported in both `SE11` & `ADT` form editor. *(Modern successor in pure CDS stacks: **CDS Simple Types**)* `[Ref-5]`. |
| **3** | **Database Tables** | `ZT*` / `Z*` | Defines **physical Transparent Tables** persisted inside the SAP HANA database `[Ref-1]`, `[Ref-5]`. | Form-based in `SE11`; source-code DDL (`define table`) in `ADT` `[Ref-5]`. *(Deep dive in Lesson 02!)* |
| **4** | **Structures** | `ZS*` / `ZSTR_*` | Reusable flat, nested, or deep **record shapes** (no database storage of their own) used in ABAP code, signatures, or included inside DB tables `[Ref-5]`. | Form-based in `SE11`; source-code DDL (`define structure`) in `ADT` `[Ref-5]`. |
| **5** | **Table Types** | `ZTT_*` | Global blueprint for an **ABAP Internal Table** (specifies Line Type + `Standard`/`Sorted`/`Hashed` category + Primary/Secondary Keys). *Not a database table!* `[Ref-5]` | Supported in both `SE11` & `ADT` form editor `[Ref-5]`. |
| **6** | **Views** | `ZV*` | Classic logical joins/projections over multiple tables (`Database`, `Projection`, `Maintenance`, `Help` views) `[Ref-1]`, `[Ref-3]`. | **Legacy (`SE11` only)!** Excluded in ABAP Cloud—always use **ABAP CDS View Entities** (`Category 7`) for new development `[Ref-5]`, `[Ref-11]`. |
| **7** | **Search Helps** | `ZSH_*` | Provides **`F4` input value lists** so users can search valid Customers, Materials, or Cost Centers without memorizing codes `[Ref-1]`, `[Ref-3]`. | Classic Dynpro `SE11` Search Helps are replaced in ABAP Cloud / Fiori by **CDS-based Value Helps** (`@Consumption.valueHelpDefinition`) `[Ref-5]`. |
| **8** | **Lock Objects** | **`EZ*` / `EY*`** *(Must start with `E`!)* | Coordinates **concurrent user writes** via SAP's Enqueue Server so two users cannot overwrite the same Sales Order simultaneously `[Ref-3]`, `[Ref-5]`, `[Ref-13]`. | Supported in both! Classic calls `ENQUEUE_EZ...` FMs; ABAP Cloud uses `cl_abap_lock_object_factory` (or RAP locking) `[Ref-9]`, `[Ref-13]`. |

### Global DDIC Structures & Table Types in Eclipse ADT `[Ref-5]`

In Category 2, you wrote local `TYPES: BEGIN OF ty_emp ...` and `TYPES tt_emp TYPE HASHED TABLE OF ...` inside a single class. When **multiple classes, interfaces, or database tables** need the exact same structure or internal table type, you promote them to DDIC `[Ref-5]`:

```abap
" ADT Source-Based DDIC Structure (New -> Structure -> ZSTR_SALES_SUMMARY)
@EndUserText.label : 'Global Sales Summary Structure'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
define structure zstr_sales_summary {
  customer_id   : zdemo_customer_id;
  currency_code : abap.cuky;
  @Semantics.amount.currencyCode : 'zstr_sales_summary.currency_code'
  total_revenue : abap.curr(15,2);
}
```
Once activated, any ABAP class in the package (or system, if package visibility permits) can simply write `DATA ls_summary TYPE zstr_sales_summary.` `[Ref-5]`.

---

## 3. Step 20 Deep Dive: Domains vs. Data Elements (The 2-Layer Type Pattern)

Newcomers to SAP almost always ask: *"Why do we have BOTH a Domain AND a Data Element just to type one column?"*

Look at the architectural diagram from Step 20 `[Ref-1]`, `[Ref-5]`:

```mermaid
flowchart LR
    DOM["Domain: ZDOM_BP_ID<br/>Technical: CHAR(10)<br/>Conversion: ALPHA"]
    DE1["Data Element: ZDE_SOLD_TO<br/>Label: 'Sold-To Customer'"]
    DE2["Data Element: ZDE_SHIP_TO<br/>Label: 'Ship-To Party'"]
    DE3["Data Element: ZDE_PAYER<br/>Label: 'Bill-To / Payer'"]
    TF["Table: ZSALES_ORDER<br/>• sold_to TYPE zde_sold_to<br/>• ship_to TYPE zde_ship_to<br/>• payer   TYPE zde_payer"]

    DOM --> DE1
    DOM --> DE2
    DOM --> DE3
    DE1 --> TF
    DE2 --> TF
    DE3 --> TF
```

### Why This Separation Is Brilliant `[Ref-1]`, `[Ref-3]`, `[Ref-5]`
1. **One Technical Truth (`Domain`):** A Sales Order header has three different business partner columns (`sold_to`, `ship_to`, `payer`). All three share the **exact same technical storage format** (`10-character alphanumeric code with leading-zero ALPHA conversion`). Defining one Domain (`ZDOM_BP_ID`) guarantees they can always be compared and joined without type-mismatch bugs `[Ref-1]`, `[Ref-5]`.
2. **Distinct Business Semantics (`Data Element`):** On a report or Fiori UI, you do **not** want three columns all labeled `"Business Partner ID"`! Each Data Element inherits `CHAR(10)` from `ZDOM_BP_ID` while supplying its own **Short/Medium/Long Field Labels** (*"Sold-To Customer"* vs. *"Ship-To Party"*) and **`F1` field help** `[Ref-3]`, `[Ref-5]`. *(Note: In OData/Fiori exposure, the Data Element's **Medium Text** label is exposed by default `[Ref-5]`.)*
3. **Direct Predefined Typing Option:** When a Data Element does *not* need to share a value range or domain properties with other fields, DDIC also lets a Data Element specify a **built-in dictionary type directly** (skipping a custom Domain) `[Ref-3]`, `[Ref-5]`.

> **CRITICAL COMPILER RULE `[Ref-3]`, `[Ref-5]`:**
> You **CANNOT** reference a **Domain** directly in ABAP `DATA` or `TYPES` statements! Domains can **only** be referenced inside Data Elements:
> ```abap
> " SYNTAX ERROR! Domains are NOT addressable as types in ABAP code:
> * DATA lv_partner TYPE zdom_bp_id.
>
> " CORRECT! Always type ABAP variables using the Data Element:
> DATA lv_sold_to TYPE zde_sold_to.
> ```

---

## 4. Built-in ABAP Dictionary Types & How They Map to ABAP

Underneath every Domain, Data Element, Structure, Table, and CDS View sit SAP's **Built-in Dictionary Types** (written as `abap.<type>` in ADT DDL source editors) `[Ref-5]`.

> **Important Distinction `[Ref-5]`:** Built-in DDIC type names like `CHAR`, `NUMC`, `INT4`, `CURR`, or `DATS` are **not** used directly after `TYPE` in normal ABAP variable declarations (unless an identically named DDIC *Data Element* like `int4` exists)—instead, DDIC maps them automatically to the ABAP elementary types you mastered in Category 2!

| Built-in DDIC Type (`ADT` DDL) | Mapped ABAP Type | Purpose & Enterprise Rules `[Ref-5]` |
| :--- | :---: | :--- |
| **`clnt`** (`abap.clnt`) | `c LENGTH 3` | **Client column** (`MANDT` / `client`). Placed as the first key field to make a table **client-dependent** `[Ref-5]`. |
| **`char(len)`** (`abap.char(10)`) | `c LENGTH len` | Fixed-length text (max `1333` chars in DB tables/CDS) `[Ref-5]`. |
| **`numc(len)`** (`abap.numc(6)`) | `n LENGTH len` | Fixed-length numeric text with leading zeros (e.g., item number `'000010'`) `[Ref-5]`. |
| **`int1` / `int2` / `int4` / `int8`** | `int1` / `int2` / `i` / `int8` | 1-byte, 2-byte, 4-byte (`i`), and 8-byte integers `[Ref-5]`. |
| **`dec(len,dec)`** (`abap.dec(8,2)`) | `p LENGTH ... DECIMALS ...` | Exact **Packed Decimal** numbers without currency semantics `[Ref-5]`. |
| **`curr(len,dec)`** + **`cuky`** | `p` + `c LENGTH 5` | **Currency amount (`curr`)** paired with a mandatory **Currency Key (`cuky`, e.g., `'USD'`, `'JPY'`)** `[Ref-5]`. |
| **`quan(len,dec)`** + **`unit`** | `p` + `c LENGTH 2..3` | **Quantity (`quan`)** paired with a mandatory **Unit of Measure (`unit`, e.g., `'EA'`, `'KG'`)** `[Ref-5]`. |
| **`datn`** *(modern)* / **`dats`** *(classic)* | `d` (`YYYYMMDD`) | Calendar date. SAP recommends **`datn`** over older `dats` in modern HANA/ABAP objects because `datn` maps natively to real DB date types `[Ref-5]`. |
| **`timn`** *(modern)* / **`tims`** *(classic)* | `t` (`HHMMSS`) | 24-hour wall time (`timn` preferred for new objects over older `tims`) `[Ref-5]`. |
| **`utclong`** (`abap.utclong`) | `utclong` | High-precision UTC timestamp (`YYYY-MM-DD HH:MM:SS.fffffff`) `[Ref-5]`. |
| **`sstring(len)`** vs. **`string(len)`** | `string` | `string` is stored as a DB `CLOB` and **cannot** be a DB primary key field; `sstring` (`<= 1333` chars) is stored like `char` and *can* be a key field `[Ref-5]`. |
| **`raw(len)`** / **`rawstring(len)`** | `x` / `xstring` | Fixed binary bytes (e.g., `sysuuid_x16` UUIDs) vs. variable-length `BLOB` byte strings `[Ref-5]`. |

### Why `CURR` Requires `CUKY` (The Japanese Yen vs. US Dollar Rule) `[Ref-3]`, `[Ref-5]`
In global finance, `'1000'` US Dollars has 2 decimal places (`$10.00`), whereas Japanese Yen (`JPY`) has **0 decimals** and Kuwaiti Dinar (`KWD`) has **3 decimals**! By forcing every `abap.curr` field in DDIC to point to a companion `abap.cuky` currency-code field (`@Semantics.amount.currencyCode`), SAP ensures formatting, OData serialization, and Fiori UIs never misplace decimal points `[Ref-5]`.

---

## 5. Domain Fixed Values vs. Modern CDS Types (2027 Bridge)

### 1. Classic Domain Value Ranges `[Ref-3]`, `[Ref-5]`
Inside a Domain (e.g., `ZDOM_ORDER_STATUS` of `CHAR(1)`), you can list **Fixed Values**:
- `'O'` → *Open*
- `'A'` → *Approved*
- `'C'` → *Cancelled*

**Crucial Nuance `[Ref-5]`:** Domain fixed values automatically power classic SAP GUI screen checks (`Dynpro` input validation and `F4` dropdowns) and can feed CDS value helps, **but plain ABAP assignments (`lv_status = 'Z'.`) do NOT automatically check domain fixed values at runtime!**

### 2. Modern CDS Simple Types & CDS Enumerated Types `[Ref-5]`
In modern ABAP Cloud (`ADT`), SAP introduced source-code **CDS Types** integrated into DDIC as modern successors to Data Elements and Domains `[Ref-5]`:

```abap
" 1. CDS Simple Type (Successor to DDIC Data Element)
@EndUserText.label: 'Order Priority Code'
define type ZCDS_ORDER_PRIORITY : abap.char(1)

" 2. CDS Enumerated Type (Compile-time & runtime type-safe fixed values!)
@EndUserText.label: 'Order Lifecycle Status'
define type ZCDS_ORDER_STATUS : abap.char(1) enum
{
  open      = initial;
  approved  = 'A';
  cancelled = 'C';
}
```
When used in ABAP (`DATA lv_status TYPE zcds_order_status.`), `zcds_order_status-approved` provides **strict compile-time type safety** in both ABAP and CDS `[Ref-5]`!

---

## 6. Governance & Common Pitfalls to Avoid

1. **Modifying a Shared Domain/Data Element Without Checking `Where-Used` `[Ref-3]`, `[Ref-5]`:**
   Because DDIC is an *active* global dictionary, changing a Domain's length from `CHAR(10)` to `CHAR(8)` impacts **every database table, structure, CDS view, and class** that uses it—potentially triggering massive database table conversions or syntax errors! Always run **`Get Where-Used List`** (`Ctrl+Shift+G` in Eclipse ADT or the Where-Used icon in `SE11`) before changing any existing DDIC object `[Ref-3]`, `[Ref-5]`.
2. **Name Shadowing (Local Types Hide Global DDIC Types) `[Ref-5]`:**
   If you declare `TYPES zde_sold_to TYPE i.` locally inside a method, your local type silently hides the global DDIC Data Element `zde_sold_to`! Keep local helper type prefixes (`ty_...`) distinct from global `Z*` / released SAP names `[Ref-4]`, `[Ref-5]`.
3. **Using Unreleased SAP DDIC Types in ABAP Cloud `[Ref-5]`, `[Ref-11]`:**
   In Classic ABAP, developers freely typed variables with any SAP Data Element (`TYPE kunnr`, `TYPE matnr`). In **ABAP for Cloud Development**, the compiler only permits **Released APIs** (checkable via CDS view `I_APIsForCloudDevelopment` where `ReleaseState = 'RELEASED'`) plus your own custom DDIC/CDS types `[Ref-5]`, `[Ref-11]`.

---

## 7. Key Takeaways & Verified References

- **DDIC (`SE11` / `ADT`)** is SAP's single source of truth for global types (`Domains`, `Data Elements`, `Structures`, `Table Types`), persistence (`Database Tables`), and concurrency (`Lock Objects`), while `Classic Views` and `Dynpro Search Helps` give way to **ABAP CDS** in modern cloud apps `[Ref-1]`, `[Ref-5]`.
- **Two-Layer Semantics:** `Domain` = reusable technical storage & value range; `Data Element` = business meaning, labels & ABAP-addressable global type (`DATA lv_x TYPE <data_element>`) `[Ref-1]`, `[Ref-5]`.
- **Currency & Quantity Discipline:** Always pair `abap.curr` with `abap.cuky` and `abap.quan` with `abap.unit`, and always run **`Where-Used` (`Ctrl+Shift+G`)** before altering active DDIC definitions `[Ref-3]`, `[Ref-5]`.

### References Used in This Lesson
- **`[Ref-1]`** DotCube Technologies — *How to Become an ABAP Developer in 2027 (Steps 19 & 20)*: https://www.dotcubetechnologies.com/blogs/how-to-become-abap-developer-2027?hl=en-IN
- **`[Ref-2]`** SAP Learning — *Acquiring Core ABAP Skills*: https://learning.sap.com/learning-journeys/acquire-core-abap-skills
- **`[Ref-3]`** SAP Help Portal — *ABAP Keyword Documentation (ABAP Dictionary)*: https://help.sap.com/docs/abap-keyword-documentation
- **`[Ref-4]`** SAP Official GitHub — *Clean ABAP Styleguide*: https://github.com/SAP/styleguides/blob/main/clean-abap/CleanABAP.md
- **`[Ref-5]`** SAP Samples GitHub — *ABAP Cheat Sheet: ABAP Dictionary (`26_ABAP_Dictionary.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/26_ABAP_Dictionary.md
- **`[Ref-9]`** SAP Samples GitHub — *ABAP Cheat Sheet: SAP LUW (`17_SAP_LUW.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/17_SAP_LUW.md
- **`[Ref-11]`** SAP Samples GitHub — *ABAP Cheat Sheet: ABAP for Cloud Development (`19_ABAP_for_Cloud_Development.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/19_ABAP_for_Cloud_Development.md
- **`[Ref-13]`** SAP Developer Center — *Create Data Model and Lock Object in SAP BTP, ABAP Environment*: https://developers.sap.com/tutorials/abap-environment-lock-object/

---

**Previous:** [← 00-Cat3-Learning-Guide-and-Tracker.md](./00-Cat3-Learning-Guide-and-Tracker.md) | **Next Up:** [02-Step21-Database-Tables-Keys-Locks-and-SAP-LUW.md →](./02-Step21-Database-Tables-Keys-Locks-and-SAP-LUW.md)
