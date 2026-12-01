# Lesson 02: Database Tables, Keys, Foreign Keys, Lock Objects & SAP LUW

> **Covers Roadmap Step 21 (+ Practical Lock Objects, Search Helps & Transactional Consistency)** `[Ref-1]`
> - **Step 21:** *Learn Database Tables (`Fields`, `Keys`, `Data types`, `Foreign keys`, `Technical settings`, `Relationships` & Custom vs. Standard SAP Table Boundaries)*
> - **Step 19 Runtime Services Deep Dive:** *Lock Objects (`EZ*`), Search Helps (`F4`) & the SAP LUW (`COMMIT WORK` / `ROLLBACK WORK`)*
>
> **Sources Bound:** `[Ref-1]`, `[Ref-2]`, `[Ref-3]`, `[Ref-5]`, `[Ref-6]`, `[Ref-8]`, `[Ref-9]`, `[Ref-11]`, `[Ref-13]`, `[Ref-14]`

---

## 1. Plain-English Core Idea

In Lesson 01, you learned the building blocks (`Domains` and `Data Elements`). Now in **Step 21**, you assemble those building blocks into **DDIC Database Tables**—the physical tables stored inside SAP HANA `[Ref-1]`, `[Ref-5]`.

Before writing a single `INSERT` or `UPDATE` in Lesson 03, a professional ABAP engineer must understand **three enterprise truths**:
1. **How a Transparent Table is structured:** Client isolation (`MANDT` / `client`), composite Primary Keys, Foreign-Key relationships, Currency/Quantity bindings, and Technical Settings `[Ref-1]`, `[Ref-5]`.
2. **Respecting Standard SAP Tables:** Why you **never directly modify SAP's standard tables** (`VBAK`, `MARA`, `ACDOCA`) and how custom extensions safely interact with SAP's data model `[Ref-1]`, `[Ref-11]`.
3. **Concurrency & All-or-Nothing Consistency:** How **Lock Objects (`EZ*`)** stop two users from overwriting each other's changes, and how the **SAP Logical Unit of Work (SAP LUW)** commits or rolls back related changes atomically `[Ref-9]`, `[Ref-13]`.

---

## 2. Step 21 Deep Dive: Anatomy of a Transparent Database Table

The standard database table category in SAP is a **Transparent Table (`#TRANSPARENT`)**: when you activate it in DDIC, SAP creates an identically named physical table with the exact same columns inside the underlying SAP HANA database `[Ref-5]`. *(Historically, older non-HANA SAP systems also had Pooled and Cluster tables to pack small/hierarchical tables together; on SAP HANA / S/4HANA, transparent tables are universal.)*

### Side-by-Side: Modern Eclipse ADT (`define table`) vs. Classic SAP GUI (`SE11`)

#### A. Modern Source-Based Table Definition in Eclipse ADT `[Ref-5]`
In Eclipse ADT (`New → Other ABAP Repository Object → Database Table`), you write clean Data Definition Language (DDL) source code:

```abap
@EndUserText.label : 'Custom Sales Order Header'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zcat3_so_hdr {

  key client      : abap.clnt not null;
  key order_id    : zde_order_id not null;
  customer_id     : zde_customer_id not null;
  order_date      : abap.datn;
  status          : zde_order_status;
  currency_code   : abap.cuky;
  @Semantics.amount.currencyCode : 'zcat3_so_hdr.currency_code'
  gross_amount    : abap.curr(15,2);
  created_at      : abap.utclong;

}
```

#### B. How Those Exact Same Properties Appear in Classic `SE11` `[Ref-3]`, `[Ref-5]`

| ADT Annotation / Clause | Classic `SE11` Tab | Meaning & Enterprise Rule `[Ref-5]` |
| :--- | :--- | :--- |
| `@AbapCatalog.deliveryClass : #A` | *Delivery and Maintenance* | **`#A` (Application Table):** Master & transaction data (empty in new client copies; rarely transported). **`#C` (Customizing):** Customer configuration (recorded in Customizing transports!). **`#L`:** Temporary local storage `[Ref-3]`, `[Ref-5]`. |
| `@AbapCatalog.dataMaintenance : #RESTRICTED` | *Data Browser/Table View Maint.* | `#RESTRICTED` allows read-only **ADT Data Preview (`F8`)** / `SE16N` display while blocking raw manual table edits (`#ALLOWED` enables maintenance tools; `#NOT_ALLOWED` blocks display) `[Ref-5]`. |
| `@AbapCatalog.enhancement.category` | *Extras → Enhancement Category* | Controls whether future developers can append fields (`#NOT_EXTENSIBLE`, `#EXTENSIBLE_CHARACTER_NUMERIC`, `#EXTENSIBLE_ANY`) `[Ref-5]`. |
| `key ... not null;` | *Fields* (`Key` + `Initial Values` checkboxes) | Defines the **Primary Key** at the very top of the field list. Key fields are always `NOT NULL` `[Ref-5]`. |
| `@Semantics.amount.currencyCode` | *Currency/Quantity Fields* tab | Links every `CURR` amount column to its `CUKY` currency key (and every `QUAN` column via `@Semantics.quantity.unitOfMeasure` to its `UNIT` column) `[Ref-5]`. |

### Essential Field & Key Rules in DDIC Database Tables `[Ref-5]`
1. **Flat Structure Only:** Database table rows must be **flat**—nested substructures, internal table types, and reference types (`REF TO`) are forbidden as database columns (though flat `include zstr_audit_fields;` includes are encouraged to reuse common audit columns like `created_by`, `created_at`!) `[Ref-5]`.
2. **Client Dependency (`abap.clnt` / `MANDT`):** Placing `key client : abap.clnt not null;` as the first column makes the table **client-dependent**. Client `100` (e.g., Sandbox) and Client `200` (e.g., Integration Test) stay strictly isolated even on the same database—ABAP SQL automatically filters by the current logon client `[Ref-1]`, `[Ref-5]`, `[Ref-6]`!
3. **Primary Key Restrictions:** Every database table **must** have a contiguous block of `key` fields at the beginning of the table, and raw `abap.string` / `abap.rawstring` (`CLOB`/`BLOB`) columns **cannot** be used as key fields (use fixed `CHAR`, `NUMC`, `RAW(16)` UUIDs, or `SSTRING` instead) `[Ref-5]`.
4. **Dual Role in ABAP Code:** Every active DDIC Database Table automatically acts as a **global flat structured type** in ABAP (`DATA ls_hdr TYPE zcat3_so_hdr.` or `TYPES tt_hdr TYPE STANDARD TABLE OF zcat3_so_hdr WITH EMPTY KEY.`) `[Ref-5]`.

---

## 3. Relationships, Foreign Keys & Technical Settings

### 1. Header–Item & Master–Transaction Relationships (`Foreign Keys`) `[Ref-1]`, `[Ref-3]`, `[Ref-5]`
Enterprise ERP data is normalized across **Master Data** (`Customers`, `Products`) and **Header–Item Transaction Data** (`Sales Order Header` → `Sales Order Items`):

```mermaid
erDiagram
    ZCAT3_CUST ||--o{ ZCAT3_SO_HDR : "customer_id (Foreign Key)"
    ZCAT3_SO_HDR ||--|{ ZCAT3_SO_ITM : "order_id (Header-Item Key)"
    ZCAT3_PROD ||--o{ ZCAT3_SO_ITM : "product_id (Foreign Key)"

    ZCAT3_CUST {
        clnt client PK
        char10 customer_id PK
        char80 customer_name
        char2 country_code
    }
    ZCAT3_SO_HDR {
        clnt client PK
        numc10 order_id PK
        char10 customer_id FK
        datn order_date
    }
    ZCAT3_SO_ITM {
        clnt client PK
        numc10 order_id PK,FK
        numc6 item_no PK
        char10 product_id FK
        quan quantity
    }
```

- **Check Table vs. Foreign Key Table `[Ref-3]`, `[Ref-5]`:**
  - `ZCAT3_CUST` is the **Check Table** (parent table holding valid `customer_id` primary keys).
  - `ZCAT3_SO_HDR` is the **Foreign Key Table** (child table referencing `ZCAT3_CUST-customer_id` via `with foreign key zcat3_cust ...`).
- **Important Architectural Truth `[Ref-3]`:** Unlike traditional Oracle/PostgreSQL `ON DELETE RESTRICT` DB triggers, DDIC Foreign Keys primarily enforce validation on **classic SAP GUI screens (`Dynpros`)** and document ER relationships in the repository—in modern ABAP / RAP backend code, **your application validations** (e.g., RAP Validations in Category 9) must explicitly verify foreign-key existence before saving!

### 2. Technical Settings (`SE11 → Technical Settings` / ADT Table Properties) `[Ref-1]`, `[Ref-3]`, `[Ref-8]`
- **Storage Type on SAP HANA:** **Column Store** is the default for almost all SAP S/4HANA and ABAP Cloud business tables because it compresses analytical & transactional columns dramatically (`Lesson 05`) `[Ref-14]`.
- **Table Buffering (`Not Buffered` vs. `Single` / `Generic` / `Full`):** Caches small, rarely changed configuration/master tables in AS ABAP memory so `SELECT` doesn't even cross the network to HANA (`Lesson 04` covers exact rules!) `[Ref-8]`.
- **Secondary Indexes:** Additional sorted lookup structures on non-primary-key columns frequently used in `WHERE` filters `[Ref-8]`.

---

## 4. Golden Enterprise Rule: Never Directly Modify Standard SAP Tables!

Step 21 gives a critical warning: **"Don't start modifying standard SAP database tables. Learn how SAP expects custom development to interact with its data model."** `[Ref-1]`

| Scenario | Classic On-Premise SAP (`ECC` / `S/4HANA`) | Modern 2027 Clean Core (`S/4HANA Cloud` / `ABAP Cloud`) |
| :--- | :--- | :--- |
| **Reading SAP Standard Data** | Legacy reports often `SELECT` directly from SAP tables (`VBAK` Sales Header, `VBAP` Sales Item, `MARA` Material, `ACDOCA` Universal Journal) `[Ref-1]`. | **Never query raw internal SAP tables!** Query **Released SAP CDS View Entities** (e.g., `I_SalesDocument`, `I_Product`) or Released APIs so SAP upgrades never break your code `[Ref-5]`, `[Ref-11]`. |
| **Adding Custom Fields to SAP Standard** | Never edit `VBAK` directly in `SE11` (requires an SSCR modification key and breaks upgrades!). Classic systems use **Append Structures (`ZZ*` / `YY*`)** or `CI_*` Customer Includes `[Ref-1]`. | Use **Custom Fields App (Key User Extensibility)** or **Developer Extensibility CDS/RAP Extension Includes** (`Z*` extension fields on released extension points) `[Ref-1]`, `[Ref-11]`. |
| **Storing Brand-New Custom Entities** | Create custom **`Z*` or `Y*` Transparent Tables** in your customer namespace `[Ref-1]`, `[Ref-5]`. | Create custom **`Z*` Transparent Tables** wrapped inside a **CDS + RAP Business Object** `[Ref-1]`, `[Ref-5]`. |

---

## 5. Concurrency & Consistency: Search Helps, Lock Objects & the SAP LUW

Before modifying database rows in Lesson 03, understand how SAP protects users and data consistency `[Ref-1]`, `[Ref-3]`, `[Ref-9]`, `[Ref-13]`:

### 1. Search Helps (`F4` Value Help) `[Ref-3]`, `[Ref-5]`
- **Classic (`SE11`):** An **Elementary Search Help** queries a selection method (table/view) and defines which columns appear in the `F4` popup and which value returns to the screen field; a **Collective Search Help** tabs multiple search paths together (e.g., Search Customer *by Name* vs. *by Tax Number*) `[Ref-3]`.
- **Modern Cloud (`ADT`):** Replaced by **CDS Value Help views** attached via `@Consumption.valueHelpDefinition: [{ entity: { name: 'ZI_CustomerVH', element: 'CustomerId' } }]`, which automatically generate rich Fiori search dialogs `[Ref-5]`.

### 2. Why SAP Needs Lock Objects (`EZ*`) Instead of Raw Database Locks `[Ref-9]`, `[Ref-13]`
In SAP's application server architecture, whenever a classic screen finishes rendering and waits for a user to type, the **ABAP Work Process is released** to serve other users—triggering an **implicit Database Commit** that immediately drops any low-level database row locks `[Ref-9]`!

To prevent User B from editing Sales Order `5001` while User A has it open on screen for 5 minutes, SAP maintains a central in-memory **Enqueue Lock Table** managed through **DDIC Lock Objects** (whose names must start with **`EZ`** or **`EY`**) `[Ref-3]`, `[Ref-9]`, `[Ref-13]`:
- **Lock Modes:** **`E` (Exclusive / Write Lock — cumulative within same session)**, **`S` (Shared / Read Lock)**, **`X` (Exclusive non-cumulative)**.

```abap
" A. Modern ABAP Cloud Locking (ADT Lock Object 'EZCAT3_ORDER') [Ref-13]
TRY.
    DATA(lo_lock) = cl_abap_lock_object_factory=>get_instance(
                      iv_name = 'EZCAT3_ORDER' ).

    lo_lock->enqueue(
      it_parameter = VALUE #( ( name = 'ORDER_ID' value = REF #( lv_order_id ) ) )
    ).
    " ... Safely modify order & commit ...
    lo_lock->dequeue(
      it_parameter = VALUE #( ( name = 'ORDER_ID' value = REF #( lv_order_id ) ) )
    ).
  CATCH cx_abap_foreign_lock INTO DATA(lx_locked).
    " Another user currently holds the write lock!
  CATCH cx_abap_lock_failure.
    " System enqueue failure
ENDTRY.
```
*(In Classic Standard ABAP, activating `EZCAT3_ORDER` in `SE11` auto-generates two function modules: `CALL FUNCTION 'ENQUEUE_EZCAT3_ORDER'` with exception `foreign_lock = 1` and `CALL FUNCTION 'DEQUEUE_EZCAT3_ORDER'` `[Ref-3]`, `[Ref-9]`.)*

### 3. Database LUW vs. SAP LUW (`COMMIT WORK` & `ROLLBACK WORK`) `[Ref-9]`
Suppose transferring inventory deducts `10 EA` from Warehouse A and adds `10 EA` to Warehouse B. If Warehouse B fails validation, Warehouse A **must not** stay deducted!

```mermaid
flowchart LR
    S["Start SAP LUW"] --> B1["1. Acquire SAP Lock (EZ*)"]
    B1 --> B2["2. Buffer Changes / Register Updates"]
    B2 --> Check{"All Validations Passed?"}
    Check -- "Yes" --> CW["COMMIT WORK (Saves All Atomically & Releases Locks)"]
    Check -- "No / Error" --> RW["ROLLBACK WORK (Undoes All Uncommitted Changes & Releases Locks)"]
```

- **All-or-Nothing Rule `[Ref-9]`:** Defer modifying database statements until the end of the business transaction (or bundle them in Classic ABAP via `CALL FUNCTION '...' IN UPDATE TASK` / in ABAP Cloud via the **RAP Transactional Buffer**), then close the SAP LUW with a single **`COMMIT WORK`** (or **`COMMIT ENTITIES`** in RAP)—or revert everything cleanly on error with **`ROLLBACK WORK`** (or **`ROLLBACK ENTITIES`**) `[Ref-9]`.
- **Controlled SAP LUW Warning `[Ref-9]`:** Inside modern RAP Behavior Implementations (`Category 9`), explicit `COMMIT WORK` and `ROLLBACK WORK` statements are **forbidden** because the RAP framework orchestrates the entire transactional save sequence safely for you!

---

## 6. Common Beginner Pitfalls to Avoid

1. **Using `#C` Delivery Class Instead of `#A` for Transaction Tables:** Setting Delivery Class `C` on an Orders table tells SAP it is a *Customizing* table rather than an *Application* (`#A`) table `[Ref-5]`.
2. **Forgetting `@Semantics.amount.currencyCode` on `abap.curr` Columns:** A table with a `curr` or `quan` column **refuses to activate** unless bound to a `cuky` or `unit` reference field `[Ref-5]`.
3. **Triggering Accidental Implicit Database Commits Mid-Transaction `[Ref-9]`:** In Classic ABAP, calling a synchronous RFC, executing `WAIT UP TO 1 SECONDS`, or displaying a dialog `MESSAGE` switches work processes and **implicitly commits** half-finished database `UPDATE`s so `ROLLBACK WORK` can no longer undo them! Validate everything in memory *before* executing modifying SQL `[Ref-9]`.

---

## 7. Key Takeaways & Verified References

- **Transparent Tables (`define table` / `SE11`)** map 1-to-1 to physical SAP HANA tables, start with `key client : abap.clnt not null;` + business primary keys, must remain flat, and require currency/quantity reference annotations `[Ref-5]`.
- **Clean Core Discipline:** Never directly modify standard SAP tables (`VBAK`, `MARA`); build custom `Z*` tables for custom data and consume SAP's released CDS views/APIs for standard data `[Ref-1]`, `[Ref-11]`.
- **Lock + LUW Safety:** Protect concurrent edits with **Lock Objects (`EZ*`)** (`cl_abap_lock_object_factory` in Cloud; `ENQUEUE_...` in Classic) and persist interdependent database writes atomically at the end of the **SAP LUW** (`COMMIT WORK` / `ROLLBACK WORK`) `[Ref-9]`, `[Ref-13]`.

### References Used in This Lesson
- **`[Ref-1]`** DotCube Technologies — *How to Become an ABAP Developer in 2027 (Steps 19 & 21)*: https://www.dotcubetechnologies.com/blogs/how-to-become-abap-developer-2027?hl=en-IN
- **`[Ref-2]`** SAP Learning — *Acquiring Core ABAP Skills*: https://learning.sap.com/learning-journeys/acquire-core-abap-skills
- **`[Ref-3]`** SAP Help Portal — *ABAP Keyword Documentation (DDIC Database Tables, Foreign Keys, Lock Objects, Search Helps)*: https://help.sap.com/docs/abap-keyword-documentation
- **`[Ref-5]`** SAP Samples GitHub — *ABAP Cheat Sheet: ABAP Dictionary (`26_ABAP_Dictionary.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/26_ABAP_Dictionary.md
- **`[Ref-6]`** SAP Samples GitHub — *ABAP Cheat Sheet: ABAP SQL (`03_ABAP_SQL.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/03_ABAP_SQL.md
- **`[Ref-8]`** SAP Samples GitHub — *ABAP Cheat Sheet: Performance Notes (`32_Performance_Notes.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/32_Performance_Notes.md
- **`[Ref-9]`** SAP Samples GitHub — *ABAP Cheat Sheet: SAP LUW (`17_SAP_LUW.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/17_SAP_LUW.md
- **`[Ref-11]`** SAP Samples GitHub — *ABAP Cheat Sheet: ABAP for Cloud Development (`19_ABAP_for_Cloud_Development.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/19_ABAP_for_Cloud_Development.md
- **`[Ref-13]`** SAP Developer Center — *Create Data Model and Lock Object in SAP BTP, ABAP Environment*: https://developers.sap.com/tutorials/abap-environment-lock-object/
- **`[Ref-14]`** SAP Help Portal — *SAP HANA Performance Guide for Developers*: https://help.sap.com/docs/SAP_HANA_PLATFORM/9de0171a6027400bb3b9bee385222eff/45b03e4d89634e289ce1fcee268bb100.html

---

**Previous:** [← 01-Steps19-and-20-ABAP-Dictionary-Domains-and-Data-Elements.md](./01-Steps19-and-20-ABAP-Dictionary-Domains-and-Data-Elements.md) | **Next Up:** [03-Steps22-and-23-Open-SQL-Fundamentals-and-Modern-ABAP-SQL.md →](./03-Steps22-and-23-Open-SQL-Fundamentals-and-Modern-ABAP-SQL.md)
