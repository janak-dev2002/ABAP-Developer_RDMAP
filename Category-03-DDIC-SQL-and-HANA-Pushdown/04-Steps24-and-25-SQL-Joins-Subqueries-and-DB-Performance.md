# Lesson 04: SQL Joins, Subqueries & the 5 Golden Database Performance Rules

> **Covers Roadmap Steps 24 & 25** `[Ref-1]`
> - **Step 24:** *Learn SQL Joins (`INNER JOIN`, `LEFT OUTER JOIN`, Subqueries & Legacy `FOR ALL ENTRIES` Safety)*
> - **Step 25:** *Learn Database Performance (Avoiding `SELECT *`, Filtering, Index Usage, Joins, Aggregation, Buffering & Internal Table Synergy)*
>
> **Sources Bound:** `[Ref-1]`, `[Ref-3]`, `[Ref-4]`, `[Ref-6]`, `[Ref-7]`, `[Ref-8]`, `[Ref-12]`, `[Ref-14]`

---

## 1. Plain-English Core Idea

In enterprise SAP systems, business documents never live in one giant flat table: Customer names sit in Master Data, Order dates sit in an Order Header table, and Product quantities sit in an Order Item table `[Ref-1]`.

Junior developers often make a catastrophic mistake: they fetch 50,000 headers into ABAP and execute a `SELECT` inside a `LOOP` (`50,001` network round-trips—bringing production servers to their knees!). Professional ABAP developers **combine related tables on the database in a single round-trip using SQL Joins** (`Step 24`) while strictly obeying **SAP's 5 Golden Database Performance Rules** (`Step 25`) `[Ref-1]`, `[Ref-3]`, `[Ref-8]`.

---

## 2. Step 24 Deep Dive: Relational Joins in ABAP SQL

### 1. Visual Comparison: `INNER JOIN` vs. `LEFT OUTER JOIN` `[Ref-1]`, `[Ref-6]`

Suppose `ZCAT3_CUST` has Customers `C1 (Amaya)`, `C2 (Kasun)`, and `C3 (Brand-New Customer with 0 Orders)`, while `ZCAT3_SO_HDR` has Orders for `C1` and `C2`:

```mermaid
flowchart LR
    subgraph Inner ["INNER JOIN (Intersection Only)"]
        I1["Returns ONLY Customers who have >= 1 matching Order:<br/>• C1 + Order 5001<br/>• C2 + Order 5002<br/>(C3 is EXCLUDED!)"]
    end

    subgraph LeftOuter ["LEFT OUTER JOIN (All Left + Optional Right)"]
        L1["Returns EVERY Customer on the Left,<br/>even if they have 0 Orders:<br/>• C1 + Order 5001<br/>• C2 + Order 5002<br/>• C3 + NULL (initial in ABAP)"]
    end
```

| Join Type | When to Use It `[Ref-1]`, `[Ref-6]` | Unmatched Row Behavior |
| :--- | :--- | :--- |
| **`INNER JOIN`** | Sales line-item reports where every Order Item **must** belong to an existing Order Header and Customer (`Customer + Header + Item`) `[Ref-1]`, `[Ref-6]`. | Unmatched rows on either side are **discarded**. |
| **`LEFT OUTER JOIN`** | Master-data completeness reports (e.g., *"List ALL Customers and their total 2027 orders, showing `0` for customers with no orders"*) `[Ref-6]`. | Keeps every row from the **left** data source; fills unmatched **right** columns with SQL `NULL` (which becomes initial `' '` / `0` in ABAP unless wrapped in `coalesce( )`) `[Ref-6]`. |
| **`RIGHT OUTER JOIN`** | Mirror image of `LEFT OUTER JOIN` (keeps every row from the right table; rarely needed since flipping table order in `LEFT OUTER JOIN` is clearer) `[Ref-6]`. | Fills unmatched left columns with SQL `NULL`. |
| **`CROSS JOIN`** | Cartesian product (`M × N` rows—only for specialized matrix/calendar generation) `[Ref-6]`. | Combines every row with every row (no `ON`). |

### 2. Multi-Table Join Syntax (`~` Column Selector & `AS` Aliases) `[Ref-6]`
When joining multiple tables, assign short, readable table aliases (`AS c`, `AS h`, `AS i`) and qualify columns with the **tilde `~` column selector** `[Ref-6]`:

```abap
" 3-Table INNER JOIN: Customer + Sales Order Header + Sales Order Item
SELECT FROM zcat3_so_hdr AS h
  INNER JOIN zcat3_cust   AS c ON c~customer_id = h~customer_id
  INNER JOIN zcat3_so_itm AS i ON i~order_id    = h~order_id
  FIELDS h~order_id,
         i~item_no,
         c~customer_name,
         i~product_id,
         i~quantity,
         i~unit_price,
         h~currency_code
  WHERE h~order_date >= @lv_start_date
    AND h~status      = 'A'
  ORDER BY h~order_id ASCENDING, i~item_no ASCENDING
  INTO TABLE @DATA(lt_sales_lines).
```

### 3. CRITICAL OUTER JOIN TRAP: Filtering in `ON` vs. `WHERE`! `[Ref-6]`, `[Ref-7]`
Suppose you want **all customers** (even those with zero approved orders in 2027) using a `LEFT OUTER JOIN`:

```abap
" BUG! Putting 'h~status = A' in WHERE destroys the LEFT OUTER JOIN!
" Why? For Customer C3 (no orders), h~status is NULL. 'NULL = A' is FALSE in WHERE,
" so C3 gets wiped out — silently turning your LEFT OUTER JOIN into an INNER JOIN!
SELECT FROM zcat3_cust AS c
  LEFT OUTER JOIN zcat3_so_hdr AS h ON h~customer_id = c~customer_id
  FIELDS c~customer_id, c~customer_name, coalesce( h~order_id, 'NONE' ) AS order_id
  WHERE c~country_code = 'LK'
    AND h~status       = 'A'        " <-- BUG! Filters out NULL right-side rows!
  INTO TABLE @DATA(lt_wrong).

" CORRECT! Put restrictions on the optional RIGHT table inside the 'ON' condition!
SELECT FROM zcat3_cust AS c
  LEFT OUTER JOIN zcat3_so_hdr AS h
    ON  h~customer_id = c~customer_id
    AND h~status      = 'A'         " <-- Preserves Customer C3 with NULL order_id!
  FIELDS c~customer_id, c~customer_name, coalesce( h~order_id, 'NONE' ) AS order_id
  WHERE c~country_code = 'LK'       " <-- Left-table filter belongs in WHERE!
  INTO TABLE @DATA(lt_correct).
```

---

## 3. Subqueries, CTEs & Legacy `FOR ALL ENTRIES` Survival Guide

### 1. `WHERE EXISTS` Subqueries & `WITH` Common Table Expressions (CTEs) `[Ref-6]`, `[Ref-8]`
- **`WHERE EXISTS ( SELECT ... )`:** Ideal when you want Customers who have placed at least one high-value order *without* duplicating customer rows for every order (and zero intermediate rows cross the network!) `[Ref-6]`, `[Ref-8]`:
  ```abap
  SELECT FROM zcat3_cust AS c
    FIELDS c~customer_id, c~customer_name
    WHERE EXISTS (
      SELECT order_id FROM zcat3_so_hdr
        WHERE customer_id  = c~customer_id
          AND gross_amount > 50000
    )
    INTO TABLE @DATA(lt_high_value_customers).
  ```
- **Common Table Expressions (`WITH +cte AS ( SELECT ... )`) `[Ref-6]`:** Breaks complex multi-step analytical queries into named, readable temporary sub-results (`+order_totals`, `+top_customers`) inside a single DB call.

### 2. Matching an ABAP Internal Table Against a DB Table: Modern `JOIN @itab` vs. Legacy `FOR ALL ENTRIES` `[Ref-6]`, `[Ref-8]`

Often you already have a filtered list of IDs in an ABAP internal table `lt_selected_orders` and need their items from the database.

#### A. The Modern 2027 Way: `INNER JOIN @lt_itab` `[Ref-6]`, `[Ref-8]`
```abap
SELECT FROM zcat3_so_itm AS itm
  INNER JOIN @lt_selected_orders AS sel
    ON sel~order_id = itm~order_id
  FIELDS itm~order_id, itm~item_no, itm~product_id, itm~quantity
  INTO TABLE @DATA(lt_items).
```
If `lt_selected_orders` is empty, `INNER JOIN @lt_selected_orders` safely and logically returns **0 rows**!

#### B. The Legacy Pattern You Will See Everywhere: `FOR ALL ENTRIES IN` `[Ref-6]`, `[Ref-8]`
SAP's official ABAP SQL documentation marks `FOR ALL ENTRIES` as **deprecated** for new code, yet millions of lines of existing ECC and S/4HANA code use it `[Ref-6]`, `[Ref-8]`. Whenever you maintain or review `FOR ALL ENTRIES`, enforce **all 3 mandatory safety rules**:

> **THE #1 PRODUCTION OUTAGE BUG IN LEGACY ABAP `[Ref-6]`, `[Ref-8]`:**
> If `lt_driver` is **EMPTY (`INITIAL`)**, `SELECT ... FOR ALL ENTRIES IN @lt_driver WHERE order_id = @lt_driver-order_id` **completely ignores the `WHERE` clause and reads EVERY SINGLE ROW in the entire database table** (e.g., 80 million `VBAP` / `ACDOCA` rows → instant `TSV_TNEW_PAGE_ALLOC_FAILED` out-of-memory short dump)!

1. **Rule 1 (Mandatory Non-Empty Guard):** **ALWAYS** wrap `FOR ALL ENTRIES` in `IF lt_driver IS NOT INITIAL. ... ENDIF.` `[Ref-6]`, `[Ref-8]`.
2. **Rule 2 (Select All Primary Key Columns):** `FOR ALL ENTRIES` implicitly applies **`DISTINCT`** to the result set! If you omit `item_no` (a primary key column) and two items on the same order have identical `product_id` and `quantity`, **one line item silently vanishes** `[Ref-6]`!
3. **Rule 3 (Sort & Deduplicate Driver Table):** Sort and `DELETE ADJACENT DUPLICATES` on a copy of `lt_driver` first so SAP doesn't send thousands of duplicate `OR`/`IN` batches to the DB.

---

## 4. Step 25 Deep Dive: The 5 Golden Rules of SAP Database Performance

Memorize and apply these 5 official SAP Database Performance rules on every code review and interview `[Ref-1]`, `[Ref-3]`, `[Ref-8]`:

```mermaid
flowchart TD
    R1["Rule 1: Keep Hit Count Small<br/>(Strict WHERE, HAVING, UP TO n ROWS)"]
    R2["Rule 2: Keep Data Volume Small<br/>(NEVER 'SELECT *' on wide tables — list exact columns & push down SUM/COUNT)"]
    R3["Rule 3: Minimize DB Round-Trips<br/>(NEVER 'SELECT' inside LOOP — use JOINs & mass FROM TABLE writes)"]
    R4["Rule 4: Search Efficiently via Indexes<br/>(Match left-aligned index keys with '=' and 'AND'; avoid 'NOT'/'<>')"]
    R5["Rule 5: Use Table Buffering Appropriately<br/>(Buffer small read-mostly config/master tables; never churn-heavy tx tables)"]

    R1 --> R2 --> R3 --> R4 --> R5
```

### Deep Dive on Each Rule `[Ref-1]`, `[Ref-3]`, `[Ref-8]`

#### Rule 1: Keep the Number of Hits (Rows) Small `[Ref-3]`, `[Ref-8]`
Never transfer 100,000 rows from HANA to ABAP only to discard 99,500 of them with `DELETE lt_rows WHERE ...` or `CHECK` inside a loop! Push every filter into `WHERE` and `HAVING`, and cap exploratory lookups with `SELECT SINGLE` or `UP TO n ROWS` `[Ref-8]`.

#### Rule 2: Keep Transferred Data Volume Small — Why `SELECT *` Is Dangerous! `[Ref-1]`, `[Ref-3]`, `[Ref-8]`
- Standard SAP tables are **enormous**: `MARA` (Material Master) has **200+ columns**, `VBAK` has **150+ columns**, and `ACDOCA` (Universal Journal) has **350+ columns**!
- If your report only needs `matnr` and `mtart`, writing `SELECT * FROM mara` wastes **99% of network bandwidth**, bloats ABAP internal-table RAM, and—as you will see in Lesson 05—forces **SAP HANA's columnar engine** to stitch hundreds of unneeded columns back together `[Ref-1]`, `[Ref-8]`, `[Ref-14]`!
- **Always project explicit columns:** `SELECT FROM mara FIELDS matnr, mtart ...` (and use `UPDATE dbtab SET status = 'A' WHERE ...` instead of full work-area updates when changing 1 column) `[Ref-8]`.

#### Rule 3: Keep Database Round-Trips Minimal (Ban `SELECT` Inside `LOOP`!) `[Ref-3]`, `[Ref-8]`
Each network hop between AS ABAP and the database has fixed latency overhead (`~0.2–1 ms`). `1` joined query takes `~3 ms`; `20,000` single `SELECT`s inside a `LOOP` take `10–20 seconds`!

```abap
" ANTI-PATTERN (N+1 Query Disaster — NEVER DO THIS!):
LOOP AT lt_orders INTO DATA(ls_order).
  SELECT SINGLE customer_name FROM zcat3_cust       " 10,000 separate DB calls!
    WHERE customer_id = @ls_order-customer_id
    INTO @DATA(lv_name).
ENDLOOP.

" PROFESSIONAL PATTERN Option A (Best): Single SQL JOIN (shown in Section 2 above!)
" PROFESSIONAL PATTERN Option B (When data must be enriched in ABAP):
"   1 bulk SELECT into a HASHED TABLE + O(1) in-memory lookup! [Ref-8], [Ref-12]
DATA lt_cust_map TYPE HASHED TABLE OF zcat3_cust WITH UNIQUE KEY customer_id.

SELECT FROM zcat3_cust AS c
  INNER JOIN @lt_orders AS o ON o~customer_id = c~customer_id
  FIELDS DISTINCT c~*
  INTO TABLE @lt_cust_map.                          " 1 single DB round-trip!

LOOP AT lt_orders ASSIGNING FIELD-SYMBOL(<ls_order>).
  ASSIGN lt_cust_map[ KEY primary_key customer_id = <ls_order>-customer_id ]
    TO FIELD-SYMBOL(<ls_cust>).                     " Instant O(1) RAM lookup!
ENDLOOP.
```

#### Rule 4: Use Database Indexes Effectively `[Ref-1]`, `[Ref-3]`, `[Ref-8]`
- Every table automatically has a **Primary Index** on its Primary Key (`client`, `order_id`). Architects also create **Secondary Indexes** on frequent non-key filter combinations (e.g., `(client, customer_id, order_date)`).
- **Left-Aligned Prefix Rule:** If an index covers `(client, customer_id, order_date)`, filtering on `customer_id = ...` uses the index fast; filtering *only* on `order_date` skips the leading column `customer_id`, weakening classic B-tree index traversal!
- **Write Positive Equality/`AND` Filters `[Ref-8]`:** Conditions using `=` and `AND` optimize cleanly, whereas `<>`, `NOT`, or `LIKE '%abc'` (leading wildcard!) force full column/table scans `[Ref-8]`.

#### Rule 5: Use SAP Application-Server Table Buffering Wisely `[Ref-3]`, `[Ref-8]`
- **Buffer Candidates:** Small, read-frequently, rarely-modified tables—such as Currency Codes (`TCURC`), Company Codes (`T001`), Plant Customizing (`Full` or `Generic` key buffering), or low-churn Master Data (`Single-Record` buffering) `[Ref-3]`, `[Ref-8]`.
- **NEVER Buffer:** High-frequency transaction tables (`ZCAT3_SO_HDR`, `VBAK`, `ACDOCA`)—because buffer synchronization invalidations across multiple application servers actually *slow down* writes and can serve briefly stale reads!
- **Know What Bypasses the Table Buffer:** Clauses like `BYPASSING BUFFER`, `SELECT ... FOR UPDATE`, Complex Joins/Subqueries, `GROUP BY`, `IS NULL`, and `DISTINCT` skip the classic AS ABAP table buffer and go straight to SAP HANA `[Ref-3]`, `[Ref-8]`.

---

## 5. Key Takeaways & Verified References

- **Database-Side Joins (`Step 24`):** Use `INNER JOIN` for mandatory relationships and `LEFT OUTER JOIN` when preserving unmatched left rows—and always place filters on the optional right table inside **`ON`**, never `WHERE` `[Ref-1]`, `[Ref-6]`.
- **Legacy `FOR ALL ENTRIES` Guard:** Prefer `INNER JOIN @lt_itab` in new code; in legacy code, **never** run `FOR ALL ENTRIES` without `IF lt_driver IS NOT INITIAL` and all primary keys in the `SELECT` list `[Ref-6]`, `[Ref-8]`.
- **5 Golden Performance Rules (`Step 25`):** Filter rows early (`WHERE`), project only needed columns (**avoid `SELECT *`**), ban `SELECT`/DML inside loops (`N+1`), write index-friendly equality filters, and pair single bulk SQL reads with `HASHED`/`SORTED` internal tables `[Ref-1]`, `[Ref-8]`.

### References Used in This Lesson
- **`[Ref-1]`** DotCube Technologies — *How to Become an ABAP Developer in 2027 (Steps 24 & 25)*: https://www.dotcubetechnologies.com/blogs/how-to-become-abap-developer-2027?hl=en-IN
- **`[Ref-3]`** SAP Help Portal — *ABAP Keyword Documentation (Open SQL / ABAP SQL Performance Notes & Joins)*: https://help.sap.com/docs/abap-keyword-documentation
- **`[Ref-4]`** SAP Official GitHub — *Clean ABAP Styleguide*: https://github.com/SAP/styleguides/blob/main/clean-abap/CleanABAP.md
- **`[Ref-6]`** SAP Samples GitHub — *ABAP Cheat Sheet: ABAP SQL (`03_ABAP_SQL.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/03_ABAP_SQL.md
- **`[Ref-7]`** SAP Samples GitHub — *ABAP Cheat Sheet: WHERE Conditions (`31_WHERE_Conditions.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/31_WHERE_Conditions.md
- **`[Ref-8]`** SAP Samples GitHub — *ABAP Cheat Sheet: Performance Notes (`32_Performance_Notes.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/32_Performance_Notes.md
- **`[Ref-12]`** SAP Samples GitHub — *ABAP Cheat Sheet: Internal Tables (`01_Internal_Tables.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/01_Internal_Tables.md
- **`[Ref-14]`** SAP Help Portal — *SAP HANA Performance Guide for Developers*: https://help.sap.com/docs/SAP_HANA_PLATFORM/9de0171a6027400bb3b9bee385222eff/45b03e4d89634e289ce1fcee268bb100.html

---

**Previous:** [← 03-Steps22-and-23-Open-SQL-Fundamentals-and-Modern-ABAP-SQL.md](./03-Steps22-and-23-Open-SQL-Fundamentals-and-Modern-ABAP-SQL.md) | **Next Up:** [05-Steps42-and-43-SAP-HANA-Architecture-and-Code-Pushdown.md →](./05-Steps42-and-43-SAP-HANA-Architecture-and-Code-Pushdown.md)
