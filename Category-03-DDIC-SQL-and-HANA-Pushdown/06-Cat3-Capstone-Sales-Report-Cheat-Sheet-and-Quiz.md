# Lesson 06: Portfolio Sales Report Capstone, Cheat Sheet & 20-Q Mastery Quiz

> **Covers Portfolio Sales Report Milestone (`[Ref-1]`) + Complete Category 3 Mastery Check (`Steps 19–25` & `42–43`)**
> **Sources Bound:** `[Ref-1]` through `[Ref-14]`

---

## Part A: Hands-On Capstone Lab — *Sales Order & Customer Revenue Pushdown Report*

The 2027 Roadmap defines the **Sales Report / Sales Order Report** (`Customer`, `Product`, `Quantity`, `Price`, `Total` powered by **DDIC + Open SQL + Code Pushdown**) as your dedicated database portfolio milestone `[Ref-1]`.

Below is a complete, production-grade capstone combining **all 9 steps of Category 3**:
1. **Normalized DDIC Schema (`Steps 19–21`):** 4 custom Transparent Tables (`zcat3_cust`, `zcat3_prod`, `zcat3_so_hdr`, `zcat3_so_itm`) with `client` isolation, composite primary keys, and `@Semantics` currency/quantity bindings `[Ref-5]`.
2. **Idempotent Array Persistence (`Step 22` & `SAP LUW`):** Populates sample Master + Header/Item data in bulk using `MODIFY ... FROM TABLE` (no single-row insert loops!) followed by `COMMIT WORK` `[Ref-6]`, `[Ref-8]`, `[Ref-9]`.
3. **Query 1 — Line-Item Sales Report (`Steps 23–25`):** 4-table **`INNER JOIN`** computing exact `line_total = quantity * unit_price` directly inside SAP HANA with explicit column projection (zero `SELECT *`!) `[Ref-1]`, `[Ref-6]`, `[Ref-8]`.
4. **Query 2 — Customer Revenue & Tier Pushdown Summary (`Steps 24, 42, 43`):** **`LEFT OUTER JOIN`** (preserving zero-order customers via `ON` filter + `coalesce`), `GROUP BY`, `SUM`, `COUNT( DISTINCT ... )`, and a searched **`CASE`** expression classifying customer tiers right inside SAP HANA `[Ref-6]`, `[Ref-14]`.

---

### Step 1: Create the 4 DDIC Database Tables (`Eclipse ADT` or `SE11`) `[Ref-5]`

*(In Eclipse ADT: Right-click your package → `New → Other ABAP Repository Object → Database Table`. In Classic `SE11`: create matching Transparent Tables with Delivery Class `A` and link `currency_code` / `uom` on the Currency/Quantity Fields tab.)*

```abap
" 1. Customer Master Table: ZCAT3_CUST
@EndUserText.label : 'Cat 3 Capstone: Customer Master'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zcat3_cust {
  key client        : abap.clnt not null;
  key customer_id   : abap.char(10) not null;
  customer_name     : abap.char(60);
  country_code      : abap.char(2);
}
```

```abap
" 2. Product Master Table: ZCAT3_PROD
@EndUserText.label : 'Cat 3 Capstone: Product Master'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zcat3_prod {
  key client        : abap.clnt not null;
  key product_id    : abap.char(10) not null;
  product_name      : abap.char(60);
  uom               : abap.unit(3);
}
```

```abap
" 3. Sales Order Header Table: ZCAT3_SO_HDR
@EndUserText.label : 'Cat 3 Capstone: Sales Order Header'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zcat3_so_hdr {
  key client        : abap.clnt not null;
  key order_id      : abap.numc(10) not null;
  customer_id       : abap.char(10) not null;
  order_date        : abap.datn;
  status            : abap.char(1);
  currency_code     : abap.cuky;
}
```

```abap
" 4. Sales Order Item Table: ZCAT3_SO_ITM
@EndUserText.label : 'Cat 3 Capstone: Sales Order Item'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zcat3_so_itm {
  key client        : abap.clnt not null;
  key order_id      : abap.numc(10) not null;
  key item_no       : abap.numc(6) not null;
  product_id        : abap.char(10) not null;
  uom               : abap.unit(3);
  @Semantics.quantity.unitOfMeasure : 'zcat3_so_itm.uom'
  quantity          : abap.quan(10,2);
  currency_code     : abap.cuky;
  @Semantics.amount.currencyCode : 'zcat3_so_itm.currency_code'
  unit_price        : abap.curr(15,2);
}
```
> **Note on Reusable Data Elements (`Step 20`):** In a real project package, replace repeated `abap.char(10)` / `abap.numc(10)` definitions above with dedicated Data Elements (`zde_customer_id`, `zde_product_id`, `zde_order_id`) backed by Domains so field labels and `Where-Used` tracking work system-wide (`Lesson 01`) `[Ref-5]`! *(Note: On older Classic `SE11` releases below 7.54 where `DATN` isn't available yet, use `DATS` for `order_date`.)*

---

### Step 2: Version 1 — Modern ABAP Cloud Console Class (`Eclipse ADT` — Run with `F9`) `[Ref-2]`, `[Ref-6]`, `[Ref-8]`

```abap
CLASS zcl_cat3_sales_report DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    INTERFACES if_oo_adt_classrun.

  PRIVATE SECTION.
    CONSTANTS:
      BEGIN OF lc_status,
        approved  TYPE c LENGTH 1 VALUE 'A',
        cancelled TYPE c LENGTH 1 VALUE 'C',
      END OF lc_status.

    METHODS seed_demo_data.
ENDCLASS.

CLASS zcl_cat3_sales_report IMPLEMENTATION.
  METHOD if_oo_adt_classrun~main.
    " 1. Seed clean sample records using mass array SQL
    seed_demo_data( ).

    " 2. QUERY A: 4-Table INNER JOIN + HANA Line-Total Calculation (Steps 22–25, 43)
    "    Explicit column list (NO 'SELECT *'!) + SQL CAST decimal multiplication
    SELECT FROM zcat3_so_hdr AS h
      INNER JOIN zcat3_cust   AS c ON c~customer_id = h~customer_id
      INNER JOIN zcat3_so_itm AS i ON i~order_id    = h~order_id
      INNER JOIN zcat3_prod   AS p ON p~product_id  = i~product_id
      FIELDS h~order_id,
             i~item_no,
             c~customer_name,
             p~product_name,
             i~quantity,
             i~uom,
             i~unit_price,
             CAST( i~quantity   AS DEC( 15, 2 ) ) *
               CAST( i~unit_price AS DEC( 15, 2 ) ) AS line_total,
             h~currency_code
      WHERE h~status = @lc_status-approved
      ORDER BY h~order_id ASCENDING, i~item_no ASCENDING
      INTO TABLE @DATA(lt_sales_lines).

    " 3. QUERY B: LEFT OUTER JOIN + GROUP BY + CASE Code Pushdown (Steps 23, 24, 42, 43)
    "    Notice 'h~status = approved' is inside ON (NOT WHERE!) so Customer C003
    "    (who has 0 approved orders) still appears in the summary with 0.00 revenue!
    SELECT FROM zcat3_cust AS c
      LEFT OUTER JOIN zcat3_so_hdr AS h
        ON  h~customer_id = c~customer_id
        AND h~status      = @lc_status-approved
      LEFT OUTER JOIN zcat3_so_itm AS i
        ON  i~order_id    = h~order_id
      FIELDS c~customer_id,
             c~customer_name,
             c~country_code,
             coalesce( h~currency_code, 'USD' )          AS currency_code,
             COUNT( DISTINCT h~order_id )                AS approved_orders,
             coalesce(
               SUM( CAST( i~quantity   AS DEC( 15, 2 ) ) *
                    CAST( i~unit_price AS DEC( 15, 2 ) ) ),
               CAST( 0 AS DEC( 15, 2 ) )
             )                                           AS customer_revenue,
             CASE
               WHEN SUM( CAST( i~quantity   AS DEC( 15, 2 ) ) *
                         CAST( i~unit_price AS DEC( 15, 2 ) ) ) >= 3000
                 THEN 'PLATINUM'
               WHEN SUM( CAST( i~quantity   AS DEC( 15, 2 ) ) *
                         CAST( i~unit_price AS DEC( 15, 2 ) ) ) > 0
                 THEN 'STANDARD'
               ELSE 'PROSPECT (NO ORDERS)'
             END                                         AS customer_tier
      GROUP BY c~customer_id, c~customer_name, c~country_code, h~currency_code
      ORDER BY customer_revenue DESCENDING, c~customer_id ASCENDING
      INTO TABLE @DATA(lt_customer_summary).

    " 4. Emit Formatted Results to ADT Console
    out->write( `=== 1. APPROVED SALES LINE ITEMS (4-TABLE JOIN + SQL EXPRESSION) ===` ).
    out->write( lt_sales_lines ).

    out->write( `=== 2. CUSTOMER REVENUE PUSHDOWN SUMMARY (LEFT OUTER JOIN + GROUP BY + CASE) ===` ).
    out->write( lt_customer_summary ).
  ENDMETHOD.

  METHOD seed_demo_data.
    DATA(lv_today) = cl_abap_context_info=>get_system_date( ).

    MODIFY zcat3_cust FROM TABLE @( VALUE #(
      ( customer_id = 'C001' customer_name = 'Lanka Digital Holdings' country_code = 'LK' )
      ( customer_id = 'C002' customer_name = 'Alpine Manufacturing'   country_code = 'CH' )
      ( customer_id = 'C003' customer_name = 'New Horizon Ventures'   country_code = 'SG' )
    ) ).

    MODIFY zcat3_prod FROM TABLE @( VALUE #(
      ( product_id = 'P100' product_name = 'ThinkPad Dev Workstation' uom = 'EA' )
      ( product_id = 'P200' product_name = '27-Inch 4K Monitor'       uom = 'EA' )
      ( product_id = 'P300' product_name = 'Mechanical Keyboard'      uom = 'EA' )
    ) ).

    MODIFY zcat3_so_hdr FROM TABLE @( VALUE #(
      ( order_id = '0000005001' customer_id = 'C001' order_date = lv_today status = lc_status-approved  currency_code = 'USD' )
      ( order_id = '0000005002' customer_id = 'C002' order_date = lv_today status = lc_status-approved  currency_code = 'USD' )
      ( order_id = '0000005003' customer_id = 'C003' order_date = lv_today status = lc_status-cancelled currency_code = 'USD' )
    ) ).

    MODIFY zcat3_so_itm FROM TABLE @( VALUE #(
      ( order_id = '0000005001' item_no = '000010' product_id = 'P100' uom = 'EA' quantity = '2.00' unit_price = '1800.00' currency_code = 'USD' )
      ( order_id = '0000005001' item_no = '000020' product_id = 'P200' uom = 'EA' quantity = '2.00' unit_price = '450.00'  currency_code = 'USD' )
      ( order_id = '0000005002' item_no = '000010' product_id = 'P300' uom = 'EA' quantity = '5.00' unit_price = '120.00'  currency_code = 'USD' )
      ( order_id = '0000005003' item_no = '000010' product_id = 'P100' uom = 'EA' quantity = '1.00' unit_price = '1800.00' currency_code = 'USD' )
    ) ).

    COMMIT WORK.
  ENDMETHOD.
ENDCLASS.
```

### Step 3: Version 2 — Classic SAP GUI Adaptation (`SE38` — Run with `F8`) `[Ref-1]`, `[Ref-6]`
In Classic `SE38`, **100% of the `MODIFY` statements and both `SELECT` queries above run unchanged!** Simply place them in `REPORT z_cat3_sales_report.` (using `sy-datum` if on an older release) and print via `cl_demo_output=>display( lt_sales_lines )` or `LOOP AT ... WRITE: / ...`:

```abap
LOOP AT lt_customer_summary INTO DATA(ls_sum).
  WRITE: / |{ ls_sum-customer_id } \| { ls_sum-customer_name WIDTH = 26 } \| | &&
           |Orders: { ls_sum-approved_orders } \| Revenue: { ls_sum-customer_revenue } { ls_sum-currency_code } \| | &&
           |Tier: { ls_sum-customer_tier }|.
ENDLOOP.
```

---

## Part B: 5-Minute Rapid-Revision Cheat Sheet

### 1. ABAP Dictionary, Domains, Data Elements & Tables (`Steps 19–21`) `[Ref-1]`, `[Ref-5]`, `[Ref-9]`, `[Ref-13]`
- **8 DDIC Objects:** `Domains`, `Data Elements`, `Database Tables`, `Structures`, `Table Types`, `Views` *(legacy → use CDS View Entities)*, `Search Helps` *(legacy → use CDS Value Helps)*, `Lock Objects` (`EZ*` / `EY*`).
- **Semantic Pyramid:** `Domain` (technical type/length/value range — **cannot** be used in `DATA`/`TYPES`) → `Data Element` (labels/`F1` help — **used** in `DATA`/`TYPES` & table columns) → `Table Field`.
- **Transparent Table Rules:** Must be **flat**, start with `key client : abap.clnt not null;` + contiguous `NOT NULL` primary keys (no `string`/`rawstring` keys), bind every `CURR` to `CUKY` (`@Semantics.amount.currencyCode`) and `QUAN` to `UNIT` (`@Semantics.quantity.unitOfMeasure`), and **never directly modify standard SAP tables**.
- **Locks & SAP LUW:** DB locks release on work-process switches; use **Lock Objects** (`cl_abap_lock_object_factory` in Cloud; `ENQUEUE_...` in Classic) and close all-or-nothing transactions with **`COMMIT WORK`** or **`ROLLBACK WORK`**.

### 2. Classic & Modern ABAP SQL (`Steps 22–24`) `[Ref-1]`, `[Ref-6]`, `[Ref-7]`
| Feature | Modern Strict ABAP SQL Rule |
| :--- | :--- |
| **Escaping & Targets** | Escape every ABAP variable/expression with **`@`** / **`@( ... )`**; comma-separate `FIELDS`; put **`INTO [TABLE] @DATA(...)`** at the end (`UP TO n ROWS` goes *after* `INTO TABLE`!). |
| **Client Isolation** | Automatic! DBI injects `WHERE client = <current_client>` automatically. |
| **Expressions & Grouping** | Arithmetic (`CAST` to `DEC`/`D34N`; use `division( )` instead of integer `/`), `&&` / `concat_with_space`, `coalesce( col, fallback )`, `CASE ... END AS alias`, `SUM`/`COUNT`/`AVG`/`MIN`/`MAX` + `GROUP BY` + `HAVING`. |
| **`INNER` vs. `LEFT OUTER JOIN`** | `INNER` = matched rows only; `LEFT OUTER` = all left rows + `NULL`-padded right rows (**put right-table filters in `ON`, never `WHERE`!**). |
| **Legacy `FOR ALL ENTRIES`** | Deprecated (prefer `INNER JOIN @lt_itab`). In legacy code, **always** check `IF lt_driver IS NOT INITIAL` and select all primary key columns! |

### 3. DB Performance, SAP HANA & Code Pushdown (`Steps 25, 42, 43`) `[Ref-1]`, `[Ref-8]`, `[Ref-10]`, `[Ref-14]`
- **5 Golden DB Rules:** (1) Keep hits low (`WHERE`/`UP TO n ROWS`), (2) Keep volume low (**no `SELECT *`**), (3) Minimize round-trips (**no `SELECT` or DML inside `LOOP`**; use Joins & `FROM TABLE`), (4) Use left-aligned index equality filters, (5) Buffer small read-mostly config tables—never high-churn transaction tables.
- **SAP HANA Column Store:** Stores each column as a compressed contiguous RAM vector—selective column reads & aggregations fly, while `SELECT *` forces costly tuple reconstruction.
- **3-Tier Code Pushdown (`Code-to-Data`):** **1. Modern ABAP SQL** → **2. ABAP CDS View Entities** → **3. AMDP (`IF_AMDP_MARKER_HDB` + `SQLScript`)** only when Tiers 1–2 cannot express the logic.

---

## Part C: 20-Question Checkpoint Quiz

Test your Category 3 mastery! Answer each scenario mentally before clicking **Reveal Answer**. Aim for **17 / 20 or higher** before advancing to Category 4.

---

**Q1. Name the 8 core object types of the ABAP Dictionary from Step 19, and identify which two classic DDIC objects are superseded by ABAP CDS in modern ABAP Cloud.**
<details>
<summary>Reveal Answer</summary>

1. **8 Objects:** `Tables`, `Data elements`, `Domains`, `Structures`, `Table types`, `Views`, `Search helps`, and `Lock objects` `[Ref-1]`.
2. **Superseded by CDS in ABAP Cloud:** Classic **DDIC Views** (replaced by *CDS View Entities*) and classic Dynpro **Search Helps** (replaced by *CDS Value Helps*, alongside *CDS Simple/Enumerated Types* as modern alternatives to Data Elements/Domains) `[Ref-5]`, `[Ref-11]`.
</details>

---

**Q2. Why do we separate `Domains` and `Data Elements` in Step 20? What happens if you write `DATA lv_partner TYPE zdom_partner_id.` in an ABAP class?**
<details>
<summary>Reveal Answer</summary>

- **Why separated:** One **Domain** defines technical storage (`CHAR(10)`, fixed values, `ALPHA` conversion), while multiple **Data Elements** (`zde_sold_to`, `zde_ship_to`) reuse that technical domain with distinct business labels and `F1` documentation `[Ref-1]`, `[Ref-5]`.
- **Compiler result:** **Syntax error!** Domains cannot be referenced in ABAP `DATA` or `TYPES` statements—only Data Elements (and Structures/Tables/Table Types/CDS types) represent addressable global ABAP types `[Ref-3]`, `[Ref-5]`.
</details>

---

**Q3. You define a domain `ZDOM_STATUS` with fixed values `'O'` (Open) and `'A'` (Approved), and declare `DATA lv_stat TYPE zde_status.` in ABAP. If your code runs `lv_stat = 'Z'.`, does ABAP throw a runtime error?**
<details>
<summary>Reveal Answer</summary>

**No!** Domain fixed value ranges automatically validate classic SAP GUI (`Dynpro`) screen input and supply value helps, **but are NOT enforced during ordinary ABAP variable assignments**. For strict compile-time/runtime fixed-value safety in ABAP & CDS, use **ABAP `ENUM`** or **CDS Enumerated Types** `[Ref-5]`.
</details>

---

**Q4. Why does a DDIC Database Table containing `gross_amount : abap.curr(15,2);` refuse to activate unless you add `@Semantics.amount.currencyCode` pointing to an `abap.cuky` column?**
<details>
<summary>Reveal Answer</summary>

Because currencies have **different numbers of decimal places** in global accounting (`USD` = 2, `JPY` = 0, `KWD` = 3). Binding every `CURR` column to a `CUKY` currency-code field (and every `QUAN` column to a `UNIT` field) prevents decimal-shifting bugs across SAP UIs, reports, and OData APIs `[Ref-3]`, `[Ref-5]`.
</details>

---

**Q5. Which built-in DDIC types CANNOT be used as Primary Key columns in a Transparent Table, and what is the difference between `abap.string` and `abap.sstring`?**
<details>
<summary>Reveal Answer</summary>

Variable-length large-object types **`string` (`CLOB`)** and **`rawstring` (`BLOB`)** cannot be database primary key columns (and key fields must sit contiguously at the top of the table as `NOT NULL`). **`sstring`** (short string up to `1333` chars) is stored like `char` rather than a `CLOB` and *can* be used as a key column `[Ref-5]`.
</details>

---

**Q6. A business analyst asks you to add a custom `zz_delivery_drone_id` field directly by editing SAP standard table `VBAK` in `SE11`. Why must you refuse, and what are the proper classic vs. Clean Core alternatives?**
<details>
<summary>Reveal Answer</summary>

Directly modifying SAP standard tables requires modification keys, breaks SAP upgrades, and violates **Clean Core** `[Ref-1]`, `[Ref-11]`.
- **Classic On-Premise:** Use a customer **Append Structure** / `CI_*` include on SAP's designated extension structure `[Ref-1]`.
- **Modern S/4HANA / ABAP Cloud:** Use **Key User Custom Fields** or **Developer Extensibility** on released SAP extension includes, or store custom satellite entities in a **`Z*` table** linked via RAP `[Ref-1]`, `[Ref-11]`.
</details>

---

**Q7. Why aren't native SAP HANA row locks sufficient to lock a Sales Order while a user edits it across multiple screen steps, and how do Classic ABAP vs. ABAP Cloud acquire an SAP Lock?**
<details>
<summary>Reveal Answer</summary>

Whenever a dialog step finishes and waits for user input, the ABAP work process switches and triggers an **implicit Database Commit**, immediately releasing native DB locks `[Ref-9]`. SAP solves this with **DDIC Lock Objects (`EZ*`)** in the central Enqueue table:
- **Classic ABAP:** Calls generated function modules `ENQUEUE_EZ...` / `DEQUEUE_EZ...` `[Ref-3]`, `[Ref-9]`.
- **ABAP Cloud:** Uses `cl_abap_lock_object_factory=>get_instance( )` (or RAP's built-in locking/draft handling) `[Ref-9]`, `[Ref-13]`.
</details>

---

**Q8. What is the difference between a `Database LUW` and an `SAP LUW`, and why are explicit `COMMIT WORK` statements forbidden inside RAP Behavior Implementations?**
<details>
<summary>Reveal Answer</summary>

- **Database LUW:** One indivisible physical DB transaction ending at the next implicit or explicit DB commit `[Ref-9]`.
- **SAP LUW:** A logical business transaction spanning one or more work processes that bundles changes in buffers/update modules and commits them **all-or-nothing** at the end via `COMMIT WORK` (or undoes them via `ROLLBACK WORK`) `[Ref-9]`.
- **In RAP (`Controlled SAP LUW`):** Explicit `COMMIT WORK` / `ROLLBACK WORK` are forbidden inside behavior pools because the RAP framework itself owns and coordinates the transactional save phase `[Ref-9]`.
</details>

---

**Q9. Why did SAP rename `Open SQL` to `ABAP SQL` in Release 7.53, and why don't you write `WHERE client = sy-mandt` in ABAP SQL queries?**
<details>
<summary>Reveal Answer</summary>

1. **Renamed to ABAP SQL** because newer SQL features increasingly tap SAP HANA-specific capabilities rather than remaining 100% platform-neutral across non-HANA databases `[Ref-3]`, `[Ref-6]`.
2. **Automatic Client Handling:** For every client-dependent table (`abap.clnt`), the AS ABAP Database Interface **automatically injects `WHERE client = <current_client>`** `[Ref-5]`, `[Ref-6]`.
</details>

---

**Q10. Spot the silent bug in this code! `lt_cards` has structure `(customer_id, country_code, customer_name)`, and a developer writes:
```abap
SELECT customer_id, customer_name, country_code
  FROM zcat3_cust
  INTO TABLE @lt_cards.
```
What goes wrong?**
<details>
<summary>Reveal Answer</summary>

Without `CORRESPONDING FIELDS OF`, **`INTO TABLE @lt_cards` maps columns strictly by left-to-right position, ignoring field names!** `customer_name` (60 chars) gets shoved into `country_code` (2 chars, truncated!), and `country_code` lands in `customer_name`! Either match the exact column order, use `INTO TABLE @DATA(lt_cards)`, or specify `INTO CORRESPONDING FIELDS OF TABLE @lt_cards` `[Ref-6]`.
</details>

---

**Q11. In modern strict ABAP SQL, where must `UP TO 10 ROWS` be placed when `INTO TABLE @DATA(lt_top10)` is placed at the end of `SELECT`?**
<details>
<summary>Reveal Answer</summary>

**After** the `INTO TABLE` clause (`SELECT ... ORDER BY ... INTO TABLE @DATA(lt_top10) UP TO 10 ROWS.`) `[Ref-6]`!
</details>

---

**Q12. What happens at runtime if `INSERT zcat3_cust FROM TABLE @lt_new_customers.` encounters even 1 row whose primary key already exists in the database—and how do you prevent a short dump?**
<details>
<summary>Reveal Answer</summary>

Without extra additions, array `INSERT ... FROM TABLE` aborts with runtime short dump **`SAPSQL_ARRAY_INSERT_DUPREC`**! Adding **`ACCEPTING DUPLICATE KEYS`** prevents the dump, inserts all non-duplicate rows, and sets **`sy-subrc = 4`** `[Ref-6]`.
</details>

---

**Q13. Why does `SELECT order_id, ( discount / gross_amount ) AS ratio FROM zcat3_so_hdr INTO TABLE @DATA(lt_r).` fail syntax check on integer/packed columns in strict ABAP SQL, and what are two valid ways to write division?**
<details>
<summary>Reveal Answer</summary>

In strict ABAP SQL arithmetic expressions, the `/` operator is **not permitted on integer or packed-decimal (`DEC`/`CURR`) operands directly**. Either:
1. Use built-in SQL function **`division( expr1, expr2, 4 )`** (or `div( )` for integer quotient), or
2. Cast both operands to decimal floating-point: **`CAST( discount AS D34N ) / CAST( gross_amount AS D34N )`** `[Ref-6]`.
</details>

---

**Q14. Explain the exact difference between `WHERE` and `HAVING` in a `SELECT ... GROUP BY` query.**
<details>
<summary>Reveal Answer</summary>

- **`WHERE`** filters **individual raw rows BEFORE** `GROUP BY` aggregates them (reducing work early!).
- **`HAVING`** filters **aggregated groups AFTER** `GROUP BY` has computed aggregate functions like `HAVING SUM( gross_amount ) >= 50000` `[Ref-6]`, `[Ref-8]`.
</details>

---

**Q15. A developer writes a `LEFT OUTER JOIN` from `zcat3_cust AS c` to `zcat3_so_hdr AS h` to list all customers including those with zero orders, and adds `WHERE h~status = 'A'`. Why did every zero-order customer vanish from the output?**
<details>
<summary>Reveal Answer</summary>

For customers with zero orders, `LEFT OUTER JOIN` fills `h~status` with SQL **`NULL`**. Evaluating `WHERE NULL = 'A'` is false/unknown, so `WHERE` **throws away all unmatched customers—turning the `LEFT OUTER JOIN` into an `INNER JOIN`!** Move `AND h~status = 'A'` into the **`ON`** condition instead `[Ref-6]`, `[Ref-7]`.
</details>

---

**Q16. You inherit legacy ECC code containing `SELECT vbeln, posnr, netwr FROM vbap FOR ALL ENTRIES IN @lt_orders WHERE vbeln = @lt_orders-vbeln INTO TABLE @DATA(lt_items).` What two catastrophic bugs happen if (a) `lt_orders` is empty, or (b) `posnr` was omitted from the `SELECT` list? And what is the modern replacement?**
<details>
<summary>Reveal Answer</summary>

- **(a) Empty `lt_orders`:** `FOR ALL ENTRIES` **ignores the entire `WHERE` clause and reads EVERY row of `VBAP` in the database**! Always guard with `IF lt_orders IS NOT INITIAL` `[Ref-6]`, `[Ref-8]`.
- **(b) Omitting key column `posnr`:** `FOR ALL ENTRIES` applies **implicit `DISTINCT`**, silently deleting valid duplicate-amount line items on the same order `[Ref-6]`.
- **Modern 2027 Replacement:** `SELECT ... FROM vbap AS i INNER JOIN @lt_orders AS o ON o~vbeln = i~vbeln INTO TABLE @DATA(lt_items).` `[Ref-6]`, `[Ref-8]`.
</details>

---

**Q17. List SAP's 5 Golden Database Performance Rules from Step 25.**
<details>
<summary>Reveal Answer</summary>

1. **Keep the Hit Count Small** (`WHERE`, `HAVING`, `SINGLE`, `UP TO n ROWS`).
2. **Keep Data Volume Small** (**avoid `SELECT *`**; project only required columns & aggregate on DB).
3. **Keep DB Round-Trips Minimal** (**never `SELECT` or `INSERT`/`UPDATE` inside `LOOP`**; use Joins & array `FROM TABLE`).
4. **Use Indexes Effectively** (left-aligned key equality/`AND` predicates; avoid `NOT`/`<>`/leading `%` wildcards).
5. **Use Table Buffering Appropriately** (buffer small read-mostly config/master tables; never churn-heavy transaction tables) `[Ref-1]`, `[Ref-3]`, `[Ref-8]`.
</details>

---

**Q18. Using SAP HANA's physical memory layout (`Step 42`), explain *why* `SELECT *` on a 300-column S/4HANA table is much slower than `SELECT bukrs, dmbtr`, even for just 10,000 rows.**
<details>
<summary>Reveal Answer</summary>

SAP HANA stores tables in **Column Store**, where each of the 300 columns lives in its own separate contiguous, dictionary-compressed memory vector `[Ref-14]`. Reading 2 columns scans only **2 vectors** in CPU cache; `SELECT *` forces HANA to read **all 300 separate column vectors** and stitch every row back together (**tuple reconstruction**), wasting CPU, memory bandwidth, and network payload `[Ref-8]`, `[Ref-14]`.
</details>

---

**Q19. You fetch 40,000 product master records via `SELECT product_id, product_name FROM zcat3_prod INTO TABLE @DATA(lt_products).` and then look them up inside a 100,000-row loop with `READ TABLE lt_products WITH KEY product_id = ...`. Why is this still slow despite doing only 1 `SELECT`?**
<details>
<summary>Reveal Answer</summary>

Because inline `@DATA(lt_products)` always creates a **`STANDARD TABLE WITH EMPTY KEY`**, causing every `READ TABLE ... WITH KEY` inside the loop to perform an `O(n)` linear scan (`100,000 × 40,000` checks)! Declare `DATA lt_products TYPE HASHED TABLE OF ... WITH UNIQUE KEY product_id.` beforehand and `SELECT ... INTO TABLE @lt_products.` for instant `O(1)` lookups `[Ref-6]`, `[Ref-8]`, `[Ref-12]`.
</details>

---

**Q20. What are the 3 tiers of the Code Pushdown hierarchy (`Step 43`), and when should you write an `AMDP` (`IF_AMDP_MARKER_HDB`) instead of ABAP SQL or CDS?**
<details>
<summary>Reveal Answer</summary>

1. **Tier 1:** Modern **ABAP SQL** (`JOIN`, `CASE`, `GROUP BY`, SQL functions, CTEs).
2. **Tier 2:** **ABAP CDS View Entities** (reusable enterprise semantic data models).
3. **Tier 3:** **AMDP (`SQLScript`)** — use **only** as a specialized escape hatch when ABAP SQL and CDS View Entities cannot express HANA-native tabular algorithms or `CDS Table Functions` `[Ref-8]`, `[Ref-10]`, `[Ref-14]`.
</details>

---

## Congratulations on Completing Category 3!

Once you have built and run the **Sales Order & Customer Revenue Pushdown Report** and scored **17+ / 20** on the Checkpoint Quiz above, you have mastered enterprise SAP persistence—from **DDIC data modeling & locking** to **Modern ABAP SQL & SAP HANA Code Pushdown**!

- Return to [00-Cat3-Learning-Guide-and-Tracker.md](./00-Cat3-Learning-Guide-and-Tracker.md) to check off all 9 steps, or
- Head back to [ABAP_2027_High_Level_Roadmap.md](../ABAP_2027_High_Level_Roadmap.md) when you're ready for **Category 4: Modularization & Object-Oriented ABAP (`Steps 26–31`)**!
