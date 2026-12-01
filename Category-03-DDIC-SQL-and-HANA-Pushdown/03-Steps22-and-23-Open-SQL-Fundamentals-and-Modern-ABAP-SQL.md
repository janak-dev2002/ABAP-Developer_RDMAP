# Lesson 03: Classic Open SQL & Modern ABAP SQL Expressions

> **Covers Roadmap Steps 22 & 23** `[Ref-1]`
> - **Step 22:** *Learn Open SQL (`SELECT`, `INSERT`, `UPDATE`, `MODIFY`, `DELETE`, `WHERE`, `JOIN`, `GROUP BY`, `ORDER BY`)*
> - **Step 23:** *Learn Modern Open SQL (`Inline declarations`, `Host variables`, `Joins`, `Expressions`, `Aggregations`, `CASE expressions`)*
>
> **Sources Bound:** `[Ref-1]`, `[Ref-2]`, `[Ref-3]`, `[Ref-4]`, `[Ref-5]`, `[Ref-6]`, `[Ref-7]`, `[Ref-8]`, `[Ref-11]`, `[Ref-12]`

---

## 1. Plain-English Core Idea

In Java or Python, you open a JDBC/ODBC connection string, build SQL text strings (risking SQL injection if you forget bind parameters!), execute a cursor, and map ResultSet columns into objects manually.

In ABAP, **SQL is a native, first-class part of the programming language itself**—compiler-checked against the ABAP Dictionary (`DDIC`) at save/activation time `[Ref-3]`, `[Ref-6]`!
- **Why You See Two Names (`Open SQL` vs. `ABAP SQL`) `[Ref-1]`, `[Ref-3]`, `[Ref-6]`:**
  - Historically, SAP called this layer **Open SQL** because the Application Server translated one database-independent SQL dialect into Oracle, DB2, SQL Server, MaxDB, or HANA.
  - Starting in **ABAP Release 7.53**, SAP officially renamed Open SQL to **ABAP SQL** because modern expressions (`UUID`, window/hierarchy functions, HANA-optimized features) increasingly leverage SAP HANA capabilities while keeping full compile-time safety `[Ref-3]`, `[Ref-6]`. In interviews and enterprise docs, *Open SQL* and *ABAP SQL* refer to this exact same embedded SQL layer!

---

## 2. How the ABAP SQL Interface Works Under the Hood

```mermaid
flowchart LR
    Code["Your ABAP Program<br/>SELECT ... FROM zcat3_cust<br/>INTO TABLE @DATA(lt_cust)."]
    DBI["AS ABAP Database Interface (DBI)<br/>1. Syntax & DDIC Type Check<br/>2. Auto-Injects WHERE client = '100'<br/>3. Checks SAP Table Buffer"]
    HANA[("SAP HANA Database<br/>Executes Native Prepared SQL<br/>& Returns Rows")]

    Code --> DBI --> HANA
    HANA --> DBI --> Code
```

### Three Automatic Superpowers of the Database Interface (DBI) `[Ref-3]`, `[Ref-5]`, `[Ref-6]`, `[Ref-8]`
1. **Compile-Time Schema Safety:** Misspell a table name or column name, and your ABAP code **refuses to compile**—no runtime "column not found" surprises `[Ref-3]`, `[Ref-6]`.
2. **Automatic Client Handling (`MANDT` / `client`):** Whenever you query or modify a client-dependent table (`key client : abap.clnt`), ABAP SQL **automatically injects `WHERE client = <current_logon_client>`** behind the scenes! Never hardcode `WHERE client = sy-mandt`—in ABAP Cloud, manual client switching (`USING CLIENT`) is even restricted for tenant isolation `[Ref-5]`, `[Ref-6]`, `[Ref-11]`.
3. **Parameterized Bind Variables by Default:** Host variables (`@lv_id`) are always sent to SAP HANA as bound parameters—eliminating SQL injection in static ABAP SQL `[Ref-6]`.

---

## 3. Step 22 Deep Dive: Reading Data with `SELECT`

### 1. Classic Pre-7.40 Open SQL vs. Modern Strict ABAP SQL `[Ref-1]`, `[Ref-6]`
Step 23 explicitly warns: **"Do not copy outdated database-access patterns simply because they appear in old tutorials."** `[Ref-1]` Look at the difference so you can **read** old SAP code fluently while **writing** modern ABAP SQL:

```abap
" LEGACY PRE-7.40 STYLE (Read-Only Awareness — Do NOT write in 2027!):
DATA lt_cust TYPE STANDARD TABLE OF zcat3_cust.
SELECT customer_id customer_name country_code    " Space-separated columns!
  FROM zcat3_cust
  INTO TABLE lt_cust                             " INTO placed BEFORE WHERE, no '@'
  WHERE country_code = lv_country.               " No '@' on ABAP variable!

" MODERN 2027 ABAP SQL (Strict Mode — Works in BOTH S/4HANA & ABAP Cloud!):
SELECT FROM zcat3_cust
  FIELDS customer_id, customer_name, country_code " Comma-separated!
  WHERE country_code = @lv_country                " '@' escapes host variables!
  ORDER BY customer_id ASCENDING
  INTO TABLE @DATA(lt_customers).                 " INTO at the END + inline @DATA!
```

> **Note on `SELECT ... FROM` vs. `SELECT FROM ... FIELDS` `[Ref-6]`:**
> Both `SELECT col1, col2 FROM dbtab ...` and `SELECT FROM dbtab FIELDS col1, col2 ...` are 100% modern strict-mode ABAP SQL! Placing `FROM dbtab` first (`SELECT FROM dbtab FIELDS ...`) unlocks instant **Eclipse ADT `Ctrl+Space` auto-completion** on column names because the editor already knows which table you are querying `[Ref-6]`!

### 2. Essential `SELECT` Reading Patterns & Target Clauses `[Ref-6]`

| Goal | Modern ABAP SQL Pattern | Key Behavior & `sy-subrc` Rule `[Ref-6]` |
| :--- | :--- | :--- |
| **Read Multiple Rows into Internal Table** | `SELECT FROM dbtab FIELDS c1, c2 WHERE ... INTO TABLE @DATA(lt_rows).` | Clears `lt_rows` first, then loads all matching rows in **one DB round-trip**. `sy-subrc = 0` (at least 1 row) or `4` (0 rows; `lt_rows` is empty) `[Ref-6]`. |
| **Read Exactly One Row (`SINGLE`)** | `SELECT SINGLE FROM dbtab FIELDS c1, c2 WHERE key_id = @lv_id INTO @DATA(ls_row).` | Expects a **flat structure** (or single variable). Specify the full primary key whenever possible so the result is deterministic `[Ref-6]`, `[Ref-8]`. |
| **Fast Existence Check (Zero Column Overhead)** | `SELECT SINGLE @abap_true FROM dbtab WHERE key_id = @lv_id INTO @DATA(lv_exists).` | Transfers **zero table columns**—simply sets `lv_exists = 'X'` (`sy-subrc = 0`) if a matching row exists `[Ref-6]`! |
| **Cap Maximum Returned Rows (`UP TO n ROWS`)** | `SELECT FROM dbtab FIELDS c1, c2 WHERE ... ORDER BY c1 INTO TABLE @DATA(lt_top5) UP TO 5 ROWS.` | Notice: When `INTO TABLE` is at the end, **`UP TO n ROWS` (and `OFFSET n`) goes AFTER `INTO TABLE`!** `[Ref-6]` |
| **Eliminate Duplicate Rows (`DISTINCT`)** | `SELECT DISTINCT country_code FROM zcat3_cust INTO TABLE @DATA(lt_countries).` | Removes duplicate combinations on the database before transfer `[Ref-6]`, `[Ref-8]`. |
| **Keep Existing Rows (`APPENDING TABLE`)** | `SELECT ... APPENDING TABLE @lt_rows.` | Appends to `lt_rows` instead of clearing it first `[Ref-6]`. |

> **DANGER TRAP — `INTO TABLE` vs. `INTO CORRESPONDING FIELDS OF TABLE` `[Ref-6]`:**
> When reading into an **already-declared** target table `lt_target` (instead of inline `@DATA(...)`):
> - **`INTO TABLE @lt_target`** ignores column names completely and assigns columns **strictly by left-to-right position**! If your `SELECT` column order differs from `lt_target`'s structure order, data lands in the wrong fields (or short-dumps!).
> - **`INTO CORRESPONDING FIELDS OF TABLE @lt_target`** matches columns **by name** (leaving unmatched fields initial). Better yet: declare a matching structure or use inline `@DATA(...)` with column aliases (`AS`) `[Ref-6]`!

> **NEVER Write `SELECT ... ENDSELECT` Loops for Bulk Processing `[Ref-6]`, `[Ref-8]`:**
> Legacy code sometimes opens a row-by-row database cursor (`SELECT ... INTO @ls_row. ... ENDSELECT.`). Fetch into an internal table (`INTO TABLE @DATA(lt_rows)`) in one shot instead—or, for multi-million-row batch jobs that could exceed memory, process chunks via `INTO TABLE @DATA(lt_chunk) PACKAGE SIZE 5000. ... ENDSELECT.` `[Ref-6]`, `[Ref-8]`.

### 3. Rich `WHERE` Filtering Conditions (`Step 22`) `[Ref-1]`, `[Ref-6]`, `[Ref-7]`

```abap
SELECT FROM zcat3_so_hdr
  FIELDS order_id, customer_id, order_date, gross_amount, currency_code
  WHERE status       IN ( 'O', 'A' )                       " Value list
    AND order_date   BETWEEN @lv_date_from AND @lv_date_to " Inclusive range
    AND customer_id  LIKE 'CUST%'                          " Wildcards: '%' (0..N chars), '_' (1 char)
    AND gross_amount >= @lv_min_amount
    AND status       IN @lt_status_range                   " Range table (SIGN/OPTION/LOW/HIGH)
  ORDER BY order_date DESCENDING, order_id ASCENDING
  INTO TABLE @DATA(lt_filtered_orders).
```
- **System Fields After Every ABAP SQL Statement `[Ref-6]`:**
  - **`sy-subrc`:** `0` = success (rows found / modified); `4` = no rows matched (or duplicate key prevented insert).
  - **`sy-dbcnt`:** Exact integer count of rows read or modified by the SQL operation.

---

## 4. Step 22 Deep Dive: Modifying Database Data (`INSERT`, `UPDATE`, `MODIFY`, `DELETE`)

Always prefer **array / internal-table operations (`FROM TABLE @lt_rows`)** over executing single-row writes inside an ABAP loop `[Ref-6]`, `[Ref-8]`:

| Keyword | Purpose | Single-Row & Mass Internal-Table Syntax (`[Ref-6]`) | Key Edge Case & `sy-subrc` Rule |
| :--- | :--- | :--- | :--- |
| **`INSERT`** | Creates **brand-new** rows only. | `INSERT dbtab FROM @ls_row.`<br>`INSERT dbtab FROM TABLE @lt_rows ACCEPTING DUPLICATE KEYS.` | Without `ACCEPTING DUPLICATE KEYS`, a duplicate primary key in `FROM TABLE` triggers a **runtime short dump** (`SAPSQL_ARRAY_INSERT_DUPREC`)! With it, valid rows insert and `sy-subrc = 4` `[Ref-6]`. |
| **`UPDATE`** | Modifies **existing** rows only. | `UPDATE dbtab SET status = 'A' WHERE order_id = @lv_id.`<br>`UPDATE dbtab FROM TABLE @lt_rows.` | **Performance Tip `[Ref-8]`:** When changing just 1–2 columns, `UPDATE dbtab SET col = @val WHERE ...` transfers far less data than overwriting entire wide work areas! |
| **`MODIFY`** | **Upsert** (*Update* if primary key exists; *Insert* if new). | `MODIFY dbtab FROM @ls_row.`<br>`MODIFY dbtab FROM TABLE @lt_rows.` | Convenient for idempotent sync/seeding, **but** use explicit `INSERT` or `UPDATE` when accidentally overwriting an existing record would be a business bug `[Ref-6]`. |
| **`DELETE`** | Removes rows permanently. | `DELETE FROM dbtab WHERE status = 'C' AND order_date < @lv_cutoff.`<br>`DELETE dbtab FROM TABLE @lt_to_delete.` | **CRITICAL:** Never forget `WHERE` in `DELETE FROM dbtab`—omitting `WHERE` deletes **every row in the current client** `[Ref-6]`! |

```abap
" Clean Modern Example: Mass Insert Using an Inline Host Expression @( VALUE #( ... ) ) [Ref-6]
INSERT zcat3_cust FROM TABLE @( VALUE #(
  ( customer_id = '0000100001' customer_name = 'Ceylon Tech PLC'  country_code = 'LK' )
  ( customer_id = '0000100002' customer_name = 'Nordic Retail AB' country_code = 'SE' )
) ) ACCEPTING DUPLICATE KEYS.
```

---

## 5. Step 23 Deep Dive: Modern ABAP SQL Expressions & Aggregations

Modern ABAP SQL evaluates calculations, type casts, string formatting, conditional branching, and grouping **directly inside SAP HANA** before returning results `[Ref-1]`, `[Ref-6]`:

### 1. Host Variables (`@`) & Host Expressions (`@( ... )`) `[Ref-1]`, `[Ref-6]`
- **Host Variable (`@lv_var`):** Passes any ABAP variable/constant/structure/table into SQL.
- **Host Expression (`@( ... )`):** Evaluates an ABAP expression **once in ABAP right before the query runs** and passes its result into SQL (e.g., `@( cl_abap_context_info=>get_system_date( ) - 30 )`) `[Ref-6]`.
- **Typed Literals (Modern Cloud SQL):** Prefix backtick literals with a DDIC built-in type—e.g., ``char`USD` ``, ``int4`10` ``, ``decfloat34`1.15` ``—for exact SQL typing `[Ref-5]`, `[Ref-6]`.

### 2. SQL Arithmetic, `CAST`, String (`&&`) & `COALESCE` Expressions `[Ref-1]`, `[Ref-6]`
Every computed SQL expression in the `FIELDS` list **must be given an alias name with `AS <alias>`** `[Ref-6]`:

```abap
SELECT FROM zcat3_so_itm
  FIELDS order_id,
         item_no,
         " 1. Concatenate strings on DB (&& max 255 chars, or concat_with_space)
         concat_with_space( order_id, item_no, 1 ) AS item_key_label,

         " 2. Exact decimal math via CAST (CURR/QUAN fields cast to DEC before *)
         CAST( quantity AS DEC( 15, 2 ) ) *
           CAST( unit_price AS DEC( 15, 2 ) )      AS line_net_amount,

         " 3. Safe division rounded to 2 decimals via built-in SQL division( )
         division( CAST( discount_amt AS DEC( 15, 2 ) ) * 100,
                   CAST( unit_price   AS DEC( 15, 2 ) ), 2 ) AS discount_pct,

         " 4. Replace database NULL values cleanly (essential in Outer Joins!)
         coalesce( promo_code, 'NONE' )            AS applied_promo
  WHERE order_id = @lv_order_id
  INTO TABLE @DATA(lt_calculated_items).
```
> **Strict ABAP SQL Division Rule `[Ref-6]`:** The `/` operator is **not** allowed directly on integer or packed-decimal SQL expressions—either cast operands to `D34N` (`CAST( a AS D34N ) / CAST( b AS D34N )`) or use built-in SQL functions **`division( num1, num2, decimals )`** or **`div( num1, num2 )`** `[Ref-6]`!

### 3. Simple & Searched `CASE` Expressions Inside SQL (`Step 23`) `[Ref-1]`, `[Ref-6]`

```abap
SELECT FROM zcat3_so_hdr
  FIELDS order_id,
         gross_amount,
         " Simple CASE (matches one column against discrete values)
         CASE status
           WHEN 'O' THEN 'Open'
           WHEN 'A' THEN 'Approved'
           WHEN 'C' THEN 'Cancelled'
           ELSE 'Unknown'
         END AS status_label,

         " Searched / Complex CASE (evaluates full boolean conditions!)
         CASE
           WHEN gross_amount >= 100000 THEN 'VIP Enterprise'
           WHEN gross_amount >= 10000  THEN 'Mid-Market'
           ELSE 'Standard'
         END AS deal_segment
  INTO TABLE @DATA(lt_classified_orders).
```
*(Always include `ELSE`! Without `ELSE`, unmatched rows produce SQL `NULL`, which converts into an initial empty value when copied into ABAP `[Ref-6]`.)*

### 4. Aggregations (`SUM`, `COUNT`, `AVG`, `MIN`, `MAX`), `GROUP BY` & `HAVING` `[Ref-1]`, `[Ref-6]`

```abap
SELECT FROM zcat3_so_hdr
  FIELDS customer_id,
         currency_code,
         COUNT( * )                        AS order_count,
         SUM( gross_amount )               AS total_spend,
         AVG( gross_amount AS DEC( 15,2 ) ) AS avg_order_value,
         MAX( gross_amount )               AS largest_order
  WHERE status = 'A'                                 " 1. Filters individual rows BEFORE grouping!
  GROUP BY customer_id, currency_code                " 2. Every non-aggregated SELECT field MUST be here!
  HAVING SUM( gross_amount ) >= 50000                " 3. Filters aggregated groups AFTER grouping!
  ORDER BY total_spend DESCENDING                    " 4. Can sort by aggregate alias!
  INTO TABLE @DATA(lt_top_customers).
```

### 5. Querying an Internal Table Directly with ABAP SQL (`SELECT FROM @lt_itab`) `[Ref-6]`, `[Ref-12]`
Modern ABAP SQL can even treat an **in-memory internal table** (with mandatory `@` and `AS <alias>`) as a SQL data source—handy for joining memory data with DB tables (`Lesson 04`) or testing SQL aggregations `[Ref-6]`:
```abap
SELECT FROM @lt_in_memory_orders AS ord
  FIELDS ord~customer_id, COUNT( * ) AS cnt
  GROUP BY ord~customer_id
  INTO TABLE @DATA(lt_counts) ##ITAB_DB_SELECT.
```
*(Note: For standalone internal-table-only reads without DB tables, SAP warns (`##ITAB_DB_SELECT`) if the query must transfer internal table data to the DB engine; prefer `LOOP AT ... GROUP BY` / `FILTER` / `REDUCE` for pure in-memory tables unless SQL clearly wins `[Ref-6]`, `[Ref-12]`.)*

---

## 6. Common Beginner Pitfalls to Avoid

1. **Forgetting `@` on Host Variables:** In modern strict ABAP SQL, writing `WHERE customer_id = lv_id` causes the compiler to look for a **database column** named `lv_id`! Always prefix ABAP variables with `@` (`@lv_id`) `[Ref-6]`.
2. **Expecting Sorted Rows Without `ORDER BY` `[Ref-6]`:** Relational & columnar databases return rows in **undefined physical order** unless you explicitly write `ORDER BY ...` (or `ORDER BY PRIMARY KEY`)!
3. **Inline `@DATA(lt_tab)` Creates a `STANDARD TABLE WITH EMPTY KEY` `[Ref-6]`:** If you select 50,000 rows into `@DATA(lt_lookup)` and then run `READ TABLE lt_lookup WITH KEY id = ...` inside a loop, every lookup will do a slow `O(n)` linear scan! Declare `DATA lt_lookup TYPE HASHED TABLE OF ... WITH UNIQUE KEY id.` upfront and `SELECT ... INTO TABLE @lt_lookup.` `[Ref-6]`, `[Ref-8]`.

---

## 7. Key Takeaways & Verified References

- **ABAP SQL (Open SQL)** is compile-time type-checked against DDIC, parameter-bound against SQL injection, and automatically client-isolated (`MANDT` / `client`) `[Ref-3]`, `[Ref-6]`.
- **Strict Modern Syntax (`Step 23`):** Comma-separated field lists, `@` host variables / `@( ... )` host expressions, `INTO` at the end of the statement, and zero `SELECT ... ENDSELECT` single-row loops `[Ref-1]`, `[Ref-6]`.
- **Push Expressions to SQL:** Let the database compute arithmetic (`CAST` + `division`), string labels (`concat_with_space`), `CASE` classifications, `COALESCE` null defaults, and `GROUP BY` / `HAVING` aggregations `[Ref-1]`, `[Ref-6]`.

### References Used in This Lesson
- **`[Ref-1]`** DotCube Technologies — *How to Become an ABAP Developer in 2027 (Steps 22 & 23)*: https://www.dotcubetechnologies.com/blogs/how-to-become-abap-developer-2027?hl=en-IN
- **`[Ref-2]`** SAP Learning — *Acquiring Core ABAP Skills*: https://learning.sap.com/learning-journeys/acquire-core-abap-skills
- **`[Ref-3]`** SAP Help Portal — *ABAP Keyword Documentation (ABAP SQL)*: https://help.sap.com/docs/abap-keyword-documentation
- **`[Ref-4]`** SAP Official GitHub — *Clean ABAP Styleguide*: https://github.com/SAP/styleguides/blob/main/clean-abap/CleanABAP.md
- **`[Ref-5]`** SAP Samples GitHub — *ABAP Cheat Sheet: ABAP Dictionary (`26_ABAP_Dictionary.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/26_ABAP_Dictionary.md
- **`[Ref-6]`** SAP Samples GitHub — *ABAP Cheat Sheet: ABAP SQL (`03_ABAP_SQL.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/03_ABAP_SQL.md
- **`[Ref-7]`** SAP Samples GitHub — *ABAP Cheat Sheet: WHERE Conditions (`31_WHERE_Conditions.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/31_WHERE_Conditions.md
- **`[Ref-8]`** SAP Samples GitHub — *ABAP Cheat Sheet: Performance Notes (`32_Performance_Notes.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/32_Performance_Notes.md
- **`[Ref-11]`** SAP Samples GitHub — *ABAP Cheat Sheet: ABAP for Cloud Development (`19_ABAP_for_Cloud_Development.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/19_ABAP_for_Cloud_Development.md
- **`[Ref-12]`** SAP Samples GitHub — *ABAP Cheat Sheet: Internal Tables (`01_Internal_Tables.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/01_Internal_Tables.md

---

**Previous:** [← 02-Step21-Database-Tables-Keys-Locks-and-SAP-LUW.md](./02-Step21-Database-Tables-Keys-Locks-and-SAP-LUW.md) | **Next Up:** [04-Steps24-and-25-SQL-Joins-Subqueries-and-DB-Performance.md →](./04-Steps24-and-25-SQL-Joins-Subqueries-and-DB-Performance.md)
