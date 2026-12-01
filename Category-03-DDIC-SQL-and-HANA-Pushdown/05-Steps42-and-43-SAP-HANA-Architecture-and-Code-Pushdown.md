# Lesson 05: SAP HANA Columnar Architecture & Code Pushdown

> **Covers Roadmap Steps 42 & 43** `[Ref-1]`
> - **Step 42:** *Understand SAP HANA (`In-memory processing`, `Columnar storage`, `SQL`, `Database pushdown`, `Analytical workloads`, `Performance considerations`)*
> - **Step 43:** *Learn Code Pushdown (`Data-to-Code` vs. `Code-to-Data`, 3-Tier Pushdown Hierarchy: `ABAP SQL → CDS → AMDP`, and Engineering Trade-offs)*
>
> **Sources Bound:** `[Ref-1]`, `[Ref-3]`, `[Ref-4]`, `[Ref-6]`, `[Ref-8]`, `[Ref-10]`, `[Ref-14]`

---

## 1. Plain-English Core Idea

For thirty years (SAP R/3 and SAP ECC), ABAP ran on traditional disk-based, **row-oriented** databases (Oracle, DB2, SQL Server). Disk I/O was the bottleneck, and SAP had to stay portable across five database vendors—so ABAP developers pulled raw rows into application-server memory and did heavy math in ABAP loops (`Data-to-Code`) `[Ref-1]`.

**SAP S/4HANA and ABAP Cloud flipped this architecture upside down.** Every modern SAP S/4HANA and SAP BTP ABAP system runs exclusively on **SAP HANA**—an **in-memory, columnar, massively parallel database platform** `[Ref-1]`, `[Ref-14]`. You do *not* need to become a HANA database administrator (`Step 42`), **but** understanding how HANA stores columns in RAM and executes **Code Pushdown** (`Step 43`) is the dividing line between legacy 2005 ABAP coders and 2027 S/4HANA engineers `[Ref-1]`, `[Ref-14]`.

---

## 2. Step 42 Deep Dive: How SAP HANA Works for ABAP Developers

### 1. In-Memory Computing + Persistence Safety `[Ref-1]`, `[Ref-14]`
- Traditional databases keep active tables on SSD/disk and cache only hot pages in RAM. **SAP HANA holds the entire active working dataset directly in main memory (RAM)**, reading data orders of magnitude faster than disk seeks `[Ref-1]`, `[Ref-14]`.
- *Does "in-memory" mean data is lost if power fails?* **No!** Every committed transaction (`Database LUW`) writes synchronously to persistent **redo logs** plus periodic disk **savepoints**, guaranteeing 100% ACID durability.

### 2. Row Store vs. Columnar Store (The Single Most Important Diagram in Category 3!) `[Ref-1]`, `[Ref-14]`

Imagine a `ZSALES` table with 3 rows and 4 columns (`Order`, `Country`, `Product`, `Amount`):

| Order | Country | Product | Amount |
| :---: | :---: | :---: | :---: |
| `5001` | `LK` | `LAPTOP` | `1500` |
| `5002` | `DE` | `MOUSE` | `50` |
| `5003` | `LK` | `MONITOR` | `400` |

Look at how a traditional **Row Store** vs. **SAP HANA Columnar Store** lays out those exact 12 cells in linear memory addresses `[Ref-14]`:

```mermaid
flowchart TD
    subgraph Row ["Traditional Row Store (Contiguous by Record)"]
        R["[5001 | LK | LAPTOP | 1500] → [5002 | DE | MOUSE | 50] → [5003 | LK | MONITOR | 400]"]
    end

    subgraph Col ["SAP HANA Column Store (Contiguous Vector per Column!)"]
        C1["Order Vector:   [5001 | 5002 | 5003]"]
        C2["Country Vector: [LK   | DE   | LK  ]"]
        C3["Product Vector: [LAPTOP | MOUSE | MONITOR]"]
        C4["Amount Vector:  [1500 | 50   | 400 ]"]
    end
```

### Four Massive Consequences for Your ABAP Code `[Ref-1]`, `[Ref-8]`, `[Ref-14]`

1. **Why `SELECT country, SUM( amount )` Flies at CPU-Cache Speed:**
   On a 350-column S/4HANA table (`ACDOCA`) with 50 million rows, a **Row Store** must step over all 348 irrelevant columns of every single row just to reach `country` and `amount`. **SAP HANA's Column Store only touches the 2 contiguous RAM vectors (`Country` and `Amount`)**—ignoring 99.4% of the table completely and scanning millions of integers per millisecond across multiple CPU cores `[Ref-14]`!
2. **Why `SELECT *` Is Doubly Toxic on SAP HANA (`Step 25` + `Step 42`):**
   When you write `SELECT *` on a 250-column HANA column-store table, you force HANA to visit **all 250 separate column vectors** and perform expensive **tuple/row reconstruction** in memory—destroying HANA's #1 architectural advantage `[Ref-1]`, `[Ref-8]`, `[Ref-14]`!
3. **Dictionary Compression:**
   Inside the `Country` column vector, `'LK'` might repeat 5 million times. HANA stores `'LK'` **once** in a tiny dictionary (`1 = 'DE'`, `2 = 'LK'`) and stores bit-packed integers `[2, 1, 2, ...]` in the vector—slashing RAM footprint by 5x–10x and allowing equality comparisons on tiny integer codes `[Ref-14]`.
4. **HTAP (Transactional + Analytical Workloads on One Table) & S/4HANA Simplification:**
   In classic SAP ECC, slow disk databases needed dozens of redundant pre-aggregated total and secondary index tables (`GLT0`, `BSIS`, `BSAS`, `VBUK`). Because SAP HANA aggregates millions of columnar values on the fly in milliseconds, **SAP S/4HANA eliminated redundant aggregate tables** (consolidating Finance into the single Universal Journal `ACDOCA`) `[Ref-1]`, `[Ref-14]`!
   - **Secondary Indexes on HANA:** Because every column in a Column Store effectively acts like its own compressed dictionary vector, S/4HANA needs **far fewer single-column secondary indexes** than classic databases (multi-column secondary indexes are created selectively only when proven necessary by SQL traces) `[Ref-14]`.

---

## 3. Step 43 Deep Dive: Code Pushdown (`Data-to-Code` vs. `Code-to-Data`)

Look at the paradigm shift defined in Step 43 `[Ref-1]`:

```mermaid
flowchart LR
    subgraph Old ["Traditional Data-to-Code (Pre-HANA Anti-Pattern)"]
        O1[("Database")] -- "Transfer 1,000,000 Raw Rows" --> O2["AS ABAP Internal Table<br/>LOOP + IF + READ + SUM"]
        O2 --> O3["20 Summary Rows"]
    end

    subgraph New ["Modern Code-to-Data / Code Pushdown (2027 Standard)"]
        N1[("SAP HANA<br/>Filter + Join + Calculate + Aggregate")] -- "Transfer ONLY 20 Summary Rows!" --> N2["AS ABAP<br/>Clean Formatting / Service Output"]
    end
```

### Concrete Side-by-Side Comparison: Calculating Country Sales Revenue `[Ref-1]`, `[Ref-6]`, `[Ref-8]`

#### A. Traditional `Data-to-Code` (Slow, High Memory, Heavy Network Traffic)
```abap
" Pulls EVERY order & EVERY item across the network into ABAP RAM!
SELECT order_id, customer_id, status FROM zcat3_so_hdr INTO TABLE @DATA(lt_hdr).
SELECT order_id, item_no, quantity, unit_price FROM zcat3_so_itm INTO TABLE @DATA(lt_itm).
SELECT customer_id, country_code FROM zcat3_cust INTO TABLE @DATA(lt_cust).

" Loops through hundreds of thousands of rows on the ABAP server to filter, join, and sum...
```

#### B. Modern `Code Pushdown` in ABAP SQL (1 Query, Sub-Second HANA Execution!) `[Ref-1]`, `[Ref-6]`, `[Ref-8]`
```abap
SELECT FROM zcat3_so_hdr AS h
  INNER JOIN zcat3_cust   AS c ON c~customer_id = h~customer_id
  INNER JOIN zcat3_so_itm AS i ON i~order_id    = h~order_id
  FIELDS c~country_code,
         h~currency_code,
         COUNT( DISTINCT h~order_id )                 AS order_count,
         SUM( CAST( i~quantity   AS DEC( 15, 2 ) ) *
              CAST( i~unit_price AS DEC( 15, 2 ) ) )  AS total_revenue
  WHERE h~status     = 'A'
    AND h~order_date >= @lv_year_start
  GROUP BY c~country_code, h~currency_code
  ORDER BY total_revenue DESCENDING
  INTO TABLE @DATA(lt_country_revenue).
```
- **Rows moved over the network:** Instead of `1,000,000` raw header/item records, SAP HANA returns **only 1 row per active country** (e.g., `12 rows`)!

---

## 4. The 3-Tier Code Pushdown Pyramid in Modern SAP

SAP provides **three official pushdown mechanisms**, ordered strictly from **most portable & maintainable (top choice)** to **most specialized (last resort)** `[Ref-6]`, `[Ref-8]`, `[Ref-10]`, `[Ref-14]`:

```mermaid
flowchart TD
    T1["Tier 1 (Default Choice inside ABAP Classes):<br/>Modern ABAP SQL (JOIN, CASE, GROUP BY, CTEs, Window & Built-in SQL Functions)"]
    T2["Tier 2 (Enterprise Data Modeling Standard — Category 7):<br/>ABAP Core Data Services (CDS View Entities with Associations & Annotations)"]
    T3["Tier 3 (Specialized HANA Escape Hatch):<br/>AMDP & CDS Table Functions (Native SAP HANA SQLScript inside ABAP Classes)"]

    T1 --> T2 --> T3
```

| Tier | Technology | When to Choose It `[Ref-6]`, `[Ref-8]`, `[Ref-10]` |
| :--- | :--- | :--- |
| **Tier 1** | **Modern ABAP SQL** (`Steps 22–24`) | Local data retrieval, joins, filtering, expressions, `CASE`, `GROUP BY`, `WITH` CTEs, and window functions inside an ABAP class method `[Ref-6]`. |
| **Tier 2** | **ABAP CDS View Entities** (`Steps 44–48`, *Category 7*) | Whenever a data model, calculation, or association will be **reused** across multiple reports, OData APIs, RAP Business Objects, Fiori apps, or protected by DCL row-level security `[Ref-1]`, `[Ref-8]`. |
| **Tier 3** | **AMDP (`ABAP Managed Database Procedures`)** `[Ref-10]` | **Only** when neither ABAP SQL nor CDS View Entities can express a specialized HANA-native algorithm (e.g., complex multi-step tabular `SQLScript` logic, HANA spatial/predictive/text libraries, or backing a `CDS Table Function`) `[Ref-10]`. |

### Quick Architectural Awareness: What an AMDP Class Looks Like (`[Ref-10]`)
You do not write AMDPs for everyday CRUD—SAP's official AMDP documentation explicitly states: *"The use of AMDP is not recommended if the same task can be achieved using ABAP SQL (or ABAP CDS)"* `[Ref-10]`. Still, recognize its signature when reading S/4HANA performance-critical classes (editable **only in Eclipse ADT**):
1. Global class implements marker interface **`if_amdp_marker_hdb`** `[Ref-10]`.
2. Method parameters must be **`VALUE(...)` pass-by-value** (no `RETURNING` on AMDP procedures) `[Ref-10]`.
3. Implementation delegates directly to HANA **`SQLSCRIPT`**:
   ```abap
   METHOD get_top_revenue BY DATABASE PROCEDURE
                          FOR HDB
                          LANGUAGE SQLSCRIPT
                          OPTIONS READ-ONLY
                          USING zcat3_so_hdr.
     et_top = SELECT customer_id, SUM( gross_amount ) AS total
                FROM zcat3_so_hdr
                WHERE client = SESSION_CONTEXT('CLIENT')
                GROUP BY customer_id;
   ENDMETHOD.
   ```

---

## 5. Engineering Wisdom: When NOT to Over-Push Down!

Code Pushdown is **not** an excuse to cram 400 lines of unreadable business workflow into one monstrous SQL statement `[Ref-4]`, `[Ref-8]`, `[Ref-14]`:

1. **Avoid HANA Pushdown Blockers & Intermediate Data Materialization `[Ref-14]`:**
   SAP HANA's SQL Optimizer tries to **absorb** `Table Scan → Join → Aggregation → Limit` into a single fast **Column Search** `[Ref-14]`. Overly convoluted queries—such as joining *on top of* an already aggregated subquery, non-equi range joins over huge unindexed columns, or dragging `STRING`/`CLOB` columns through 8-way joins—force HANA to **materialize** massive temporary tables in RAM (`Stacked Column Searches`), risking slow queries or Out-of-Memory (`OOM`) spikes `[Ref-14]`!
2. **Preserve Clean ABAP Readability & Unit Testability `[Ref-4]`:**
   - **Push down set-based data reduction** (`Filtering`, `Joining`, `Grouping`, `Summing`) so only the relevant dataset reaches ABAP `[Ref-1]`, `[Ref-8]`.
   - **Keep domain state machines, validations, and multi-step procedural rules** in small, clean, unit-testable Object-Oriented ABAP methods (`Categories 4 & 6`) `[Ref-1]`, `[Ref-4]`.
3. **Never Perform Single-Row Writes in Loops Calling HANA:**
   HANA's Column Store is optimized for **set-based bulk reads and array writes** (`Delta Merge` architecture)—firing 20,000 tiny single-row `INSERT`s in a loop stresses delta storage far more than one `INSERT dbtab FROM TABLE @lt_rows` `[Ref-8]`, `[Ref-14]`.

---

## 6. Key Takeaways & Verified References

- **SAP HANA (`Step 42`)** stores business tables in **RAM** using compressed **Columnar Vectors**, making selective column projections (`SELECT c1, c2`), filters, and aggregations blazingly fast while making `SELECT *` extra wasteful `[Ref-1]`, `[Ref-14]`.
- **Code Pushdown (`Step 43`)** shifts set-based `Filter + Join + Calculate + Aggregate` work from ABAP loops (`Data-to-Code`) down into SAP HANA (`Code-to-Data`), slashing network transfer and memory usage `[Ref-1]`, `[Ref-8]`.
- **Follow the 3-Tier Hierarchy:** Reach for **Modern ABAP SQL** and **ABAP CDS View Entities** first; reserve **AMDP (`SQLScript`)** strictly for HANA-specific logic that ABAP SQL and CDS cannot express `[Ref-10]`, `[Ref-14]`.

### References Used in This Lesson
- **`[Ref-1]`** DotCube Technologies — *How to Become an ABAP Developer in 2027 (Steps 42 & 43)*: https://www.dotcubetechnologies.com/blogs/how-to-become-abap-developer-2027?hl=en-IN
- **`[Ref-3]`** SAP Help Portal — *ABAP Keyword Documentation*: https://help.sap.com/docs/abap-keyword-documentation
- **`[Ref-4]`** SAP Official GitHub — *Clean ABAP Styleguide*: https://github.com/SAP/styleguides/blob/main/clean-abap/CleanABAP.md
- **`[Ref-6]`** SAP Samples GitHub — *ABAP Cheat Sheet: ABAP SQL (`03_ABAP_SQL.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/03_ABAP_SQL.md
- **`[Ref-8]`** SAP Samples GitHub — *ABAP Cheat Sheet: Performance Notes (`32_Performance_Notes.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/32_Performance_Notes.md
- **`[Ref-10]`** SAP Samples GitHub — *ABAP Cheat Sheet: ABAP Managed Database Procedures (`12_AMDP.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/12_AMDP.md
- **`[Ref-14]`** SAP Help Portal — *SAP HANA Performance Guide for Developers (Column Store, SQL Optimizer, Absorption & Pushdown Blockers)*: https://help.sap.com/docs/SAP_HANA_PLATFORM/9de0171a6027400bb3b9bee385222eff/45b03e4d89634e289ce1fcee268bb100.html

---

**Previous:** [← 04-Steps24-and-25-SQL-Joins-Subqueries-and-DB-Performance.md](./04-Steps24-and-25-SQL-Joins-Subqueries-and-DB-Performance.md) | **Next Up:** [06-Cat3-Capstone-Sales-Report-Cheat-Sheet-and-Quiz.md →](./06-Cat3-Capstone-Sales-Report-Cheat-Sheet-and-Quiz.md)
