# Lesson 07: Portfolio Project 1 (*Employee Management Report*), Cheat Sheet & 20-Q Quiz

> **Covers Portfolio Project 1 (`[Ref-1]`) + Complete Category 2 Mastery Check (`Steps 7–18` & `32–35`)**
> **Sources Bound:** `[Ref-1]` through `[Ref-15]`

---

## Part A: Hands-On Capstone Lab — Portfolio Project 1 (*Employee Management Report*)

The 2027 Roadmap names **Project 1: Employee Management Report** as your very first portfolio milestone `[Ref-1]`. Below is a complete, runnable, clean-coded implementation that brings **all 16 steps of Category 2** together in one cohesive business scenario:
- **Business Rules Implemented:**
  1. Store employee records (`ID` with leading zeros, `Name`, `Department`, `Status`, `Hire Date`, `Salary`) in a **`HASHED TABLE`** with a **`SORTED` Secondary Key** (`Steps 9, 10, 14, 15, 16, 32`).
  2. Apply an automatic **10% merit raise** in-place to active employees hired more than 365 days ago using **`ASSIGNING FIELD-SYMBOL(<ls_emp>)`** and **Date Arithmetic** (`Steps 11, 12, 13, 18, 35`).
  3. Extract active IT staff via **`FILTER`**, compute total company payroll via **`REDUCE`**, and format a clean report using **`COND`**, **`FOR`**, **`utclong`**, and **String Templates (`ALPHA = OUT`, `DATE = ISO`)** (`Steps 32, 33, 34, 35`).

### Version 1: Modern ABAP Cloud Class (`Eclipse ADT` — Run with `F9`) `[Ref-2]`, `[Ref-5]`, `[Ref-10]`, `[Ref-12]`, `[Ref-13]`, `[Ref-14]`

```abap
CLASS zcl_cat2_employee_report DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    INTERFACES if_oo_adt_classrun.
ENDCLASS.

CLASS zcl_cat2_employee_report IMPLEMENTATION.
  METHOD if_oo_adt_classrun~main.
    " 1. Structured Constants (Step 10 — Zero Magic Values)
    CONSTANTS:
      BEGIN OF lc_status,
        active   TYPE c LENGTH 1 VALUE 'A',
        inactive TYPE c LENGTH 1 VALUE 'I',
      END OF lc_status.

    " 2. Local Types, Structure & Multi-Key Internal Table Type (Steps 9, 15, 16)
    TYPES ty_emp_id TYPE n LENGTH 6.
    TYPES ty_dept   TYPE c LENGTH 10.
    TYPES ty_salary TYPE p LENGTH 8 DECIMALS 2.

    TYPES:
      BEGIN OF ty_employee,
        id         TYPE ty_emp_id,
        name       TYPE string,
        department TYPE ty_dept,
        status     TYPE c LENGTH 1,
        hire_date  TYPE d,
        salary     TYPE ty_salary,
      END OF ty_employee.

    TYPES tt_employees TYPE HASHED TABLE OF ty_employee
      WITH UNIQUE KEY id
      WITH NON-UNIQUE SORTED KEY by_dept COMPONENTS status department.

    TYPES tt_report_lines TYPE STANDARD TABLE OF string WITH EMPTY KEY.
    TYPES ty_total_budget TYPE p LENGTH 10 DECIMALS 2.

    " 3. Populate In-Memory Employee Table via VALUE #( ... ) (Steps 8, 14, 32)
    DATA(lt_employees) = VALUE tt_employees(
      ( id = '101' name = `Amaya Silva`    department = 'FINANCE' status = lc_status-active   hire_date = '20240315' salary = '85000.00' )
      ( id = '102' name = `Kasun Fernando` department = 'IT'      status = lc_status-active   hire_date = '20250110' salary = '92000.00' )
      ( id = '103' name = `Nimali Perera`  department = 'IT'      status = lc_status-active   hire_date = '20260801' salary = '78000.00' )
      ( id = '104' name = `Ruwan Dias`     department = 'SALES'   status = lc_status-inactive hire_date = '20231120' salary = '70000.00' )
    ).

    " 4. Date Math + In-Place Merit Raise via Field Symbol (Steps 11–13, 18, 35)
    DATA(lv_today)   = cl_abap_context_info=>get_system_date( ).
    DATA(lv_run_utc) = utclong_current( ).

    LOOP AT lt_employees ASSIGNING FIELD-SYMBOL(<ls_emp>)
      WHERE status = lc_status-active.

      DATA(lv_tenure_days) = lv_today - <ls_emp>-hire_date.
      IF lv_tenure_days > 365.
        <ls_emp>-salary *= '1.10'.   " Zero-copy in-place 10% raise!
      ENDIF.
    ENDLOOP.

    " 5. Fast Secondary-Key FILTER + REDUCE Total Payroll (Steps 15, 32, 33)
    DATA(lt_active_it) = FILTER #(
      lt_employees USING KEY by_dept
      WHERE status     = lc_status-active
        AND department = CONV ty_dept( 'IT' )
    ).

    DATA(lv_active_payroll) = REDUCE ty_total_budget(
      INIT lv_sum = CONV ty_total_budget( 0 )
      FOR ls_row IN lt_employees WHERE ( status = lc_status-active )
      NEXT lv_sum = lv_sum + ls_row-salary
    ).

    " 6. Format Output Lines with FOR, COND & String Templates (Steps 32–34)
    DATA(lt_output) = VALUE tt_report_lines(
      FOR ls_e IN lt_employees
      LET lv_badge = COND string( WHEN ls_e-status = lc_status-active
                                  THEN `ACTIVE`
                                  ELSE `INACTIVE` )
      IN ( |ID: { ls_e-id ALPHA = OUT } \| { ls_e-name } ({ condense( CONV string( ls_e-department ) ) }) | &&
           |\| Hired: { ls_e-hire_date DATE = ISO } \| [{ lv_badge }] \| Salary: { ls_e-salary }| )
    ).

    " 7. Emit Report to ADT Console (Step 7)
    out->write( |=== EMPLOYEE MANAGEMENT REPORT (UTC: { lv_run_utc }) ===| ).
    out->write( lt_output ).
    out->write( |Active IT Headcount: { lines( lt_active_it ) } \| Total Active Payroll: { lv_active_payroll }| ).
  ENDMETHOD.
ENDCLASS.
```

### Version 2: Classic SAP GUI Adaptation (`SE38` — Run with `F8`) `[Ref-1]`, `[Ref-15]`
If you are practicing in Classic SAP GUI (`SE38`) on an on-premise system instead of Eclipse ADT, the **entire core logic (Steps 1–6 above) stays 99% identical**—simply wrap it in `REPORT z_cat2_employee_report.`, swap `cl_abap_context_info=>get_system_date( )` for `sy-datum` (if on an older non-cloud release), and replace Step 7's `out->write(...)` with:
```abap
WRITE: / |=== EMPLOYEE MANAGEMENT REPORT (Run Date: { lv_today DATE = ISO }) ===|.
LOOP AT lt_output INTO DATA(lv_line).
  WRITE: / lv_line.
ENDLOOP.
WRITE: / |Active IT Headcount: { lines( lt_active_it ) } \| Total Active Payroll: { lv_active_payroll }|.
```

---

## Part B: 5-Minute Rapid-Revision Cheat Sheet

### 1. Core Syntax, Types & Constants (`Steps 7–10`) `[Ref-1]`, `[Ref-4]`, `[Ref-5]`, `[Ref-6]`
- **Every statement ends with `.`**; prefer `"` comments over column-1 `*`; use backticks `` `...` `` or `|...|` for `TYPE string` (single quotes `'...'` create fixed-length `TYPE c`).
- **9 Core Elementary Types:** `c` (fixed text), `n` (numeric text with leading zeros), `i` (4-byte int), **`p` (packed decimal — mandatory for currency/money!)**, `f` (binary float — never for money), `d` (`YYYYMMDD`), `t` (`HHMMSS`), `string` (dynamic text), `xstring` (dynamic bytes).
- **Professional Rule:** Use centralized **DDIC types** for business fields and **`CONSTANTS` / `ENUM`** instead of magic values.

### 2. Operators, Conditionals & Loops (`Steps 11–13`) `[Ref-1]`, `[Ref-6]`, `[Ref-7]`, `[Ref-8]`
- **Always put spaces around `-`** in math (`a - b` vs. structure field `a-b`); `DIV` = integer quotient, `MOD` = remainder.
- **Booleans:** `abap_bool` (`abap_true` = `'X'`, `abap_false` = `' '`) + `xsdbool( cond )`.
- **Loop System Fields:** **`sy-index`** counts `DO`/`WHILE` passes; **`sy-tabix`** holds current row index in `LOOP AT` / `READ TABLE`; **`sy-subrc = 0`** means success.

### 3. Structures, Internal Tables & Field Symbols (`Steps 14–18`) `[Ref-1]`, `[Ref-9]`, `[Ref-10]`, `[Ref-11]`
| Table Type | Key Rule | Lookup Speed | Best Use Case |
| :--- | :--- | :---: | :--- |
| **`STANDARD TABLE`** | `NON-UNIQUE` / `EMPTY KEY` | **`O(n)`** linear | Small sequential lists, append-heavy output buffers |
| **`SORTED TABLE`** | `UNIQUE` / `NON-UNIQUE` | **`O(log n)`** binary | Ordered data, partial-key `LOOP AT ... WHERE` ranges |
| **`HASHED TABLE`** | **`UNIQUE` ONLY** | **`O(1)`** constant | Instant unique-key lookups on large datasets |
- **Work Area (`INTO DATA(ls)`):** Copies row bytes; requires `MODIFY` to write changes back.
- **Field Symbol (`ASSIGNING FIELD-SYMBOL(<ls>)`):** Zero-copy direct pointer; mutates non-key fields in-place immediately! Guard uncertain assignments with `IF <fs> IS ASSIGNED`.

### 4. Modern Expressions, Strings & Dates (`Steps 32–35`) `[Ref-1]`, `[Ref-12]`, `[Ref-13]`, `[Ref-14]`
- **11 Modern Constructs (`Step 32`):** `DATA(...)`, `VALUE`, `NEW`, `CONV`, `CAST`, `CORRESPONDING`, `COND`, `SWITCH`, `FILTER` *(requires Sorted/Hashed key!)*, `FOR`, `REDUCE`.
- **String Essentials (`Step 34`):** Templates `|Text { expr }|` (`ALPHA = OUT`, `DATE = ISO`, `NUMBER = USER`), `&&`, `SPLIT`, `contains( )`, `replace( )`, `condense( )`, `strlen( )`.
- **Dates & Timezones (`Step 35`):** `TYPE d` supports native calendar math (`lv_date + 30`, `lv_d2 - lv_d1`); use **`utclong`** (`utclong_current( )`, `utclong_add( )`, `utclong_diff( )`) + **`CONVERT UTCLONG ... TIME ZONE`** for global systems (and `cl_abap_context_info` instead of `sy-datum` in ABAP Cloud!).

---

## Part C: 20-Question Checkpoint Quiz

Test your Category 2 mastery! Answer each question mentally before clicking **Reveal Answer**. Aim for **17 / 20 or higher** before starting Category 3.

---

**Q1. What are the 4 structural parts of an executable ABAP program from Step 7, and how does console output differ between Classic SAP GUI (`SE38`) and ABAP Cloud (`Eclipse ADT`)?**
<details>
<summary>Reveal Answer</summary>

1. **4 Parts:** `Program/Class Header → Declarations → Processing Logic → Output` `[Ref-1]`.
2. **Output:** Classic reports (`REPORT`) use `WRITE` (`F8`), whereas ABAP Cloud classes implement `if_oo_adt_classrun` and call `out->write( ... )` (`F9`) `[Ref-1]`, `[Ref-2]`, `[Ref-5]`.
</details>

---

**Q2. A junior developer writes `DATA lv_city TYPE c. lv_city = 'Colombo'.` What value is actually stored in `lv_city`, and why?**
<details>
<summary>Reveal Answer</summary>

**`'C'`**! Because `TYPE c` is an incomplete fixed-length character type whose default length is **`1`** when `LENGTH` is omitted. Use `TYPE c LENGTH 30` or dynamic `TYPE string` `[Ref-5]`.
</details>

---

**Q3. What is the inferred data type of `lv_a` vs. `lv_b` in `DATA(lv_a) = 'SAP '.` vs. ``DATA(lv_b) = `SAP `.``?**
<details>
<summary>Reveal Answer</summary>

- `lv_a` (single quotes) is inferred as fixed-length **`TYPE c LENGTH 4`** (and trailing space behavior follows fixed text fields).
- `lv_b` (backticks) is inferred as variable-length **`TYPE string`** preserving the trailing space (`strlen( lv_b ) = 4`) `[Ref-5]`, `[Ref-13]`.
</details>

---

**Q4. Why must financial prices and accounting amounts in ABAP NEVER use `TYPE f`? Which elementary type from Step 9 is designed for exact currency math?**
<details>
<summary>Reveal Answer</summary>

`TYPE f` is a binary floating-point number that suffers from base-2 rounding inaccuracies. Always use **Packed Numbers (`TYPE p LENGTH ... DECIMALS ...`)** (or decimal floating-point `decfloat34`) for exact financial calculations `[Ref-4]`, `[Ref-6]`.
</details>

---

**Q5. Why does `lv_net = lv_gross-lv_tax.` fail with a syntax error in ABAP?**
<details>
<summary>Reveal Answer</summary>

Without spaces around `-`, ABAP parses `lv_gross-lv_tax` as accessing component `lv_tax` of structure `lv_gross`! Arithmetic subtraction requires spaces: **`lv_net = lv_gross - lv_tax.`** `[Ref-6]`, `[Ref-9]`.
</details>

---

**Q6. For integer variables `lv_a = 10` and `lv_b = 6`, what is the difference between `DATA(lv_r1) = lv_a / lv_b.` (assigned to `TYPE i`) and `DATA(lv_r2) = lv_a DIV lv_b.`?**
<details>
<summary>Reveal Answer</summary>

Standard `/` rounds half-up when assigned to an integer (`10 / 6` = `1.666...` → **`2`**), whereas **`DIV`** returns the truncated whole-number integer quotient (**`1`**, with `10 MOD 6` = `4`) `[Ref-6]`.
</details>

---

**Q7. How are boolean values (`true` / `false`) idiomatically represented in Clean ABAP?**
<details>
<summary>Reveal Answer</summary>

Using type **`abap_bool`** with built-in constants **`abap_true` (`'X'`)** and **`abap_false` (`' '`)**, and converting logical expressions via **`xsdbool( <condition> )`** `[Ref-4]`, `[Ref-7]`.
</details>

---

**Q8. Inside a `LOOP AT lt_orders INTO DATA(ls_order).`, a developer logs `sy-index` expecting row numbers `1, 2, 3...` Why is this a bug, and which system variable should they check instead?**
<details>
<summary>Reveal Answer</summary>

`sy-index` is only updated by **`DO`** and **`WHILE`** loops (inside `LOOP AT`, it stays `0` or holds an outer `DO` loop's value!). **`LOOP AT`** updates **`sy-tabix`** with the current table row index `[Ref-8]`, `[Ref-10]`.
</details>

---

**Q9. Why does the Clean ABAP styleguide warn against using `CHECK <condition>.` outside of loops?**
<details>
<summary>Reveal Answer</summary>

Inside a loop, a failed `CHECK` skips to the next loop iteration (like `CONTINUE`), **but outside a loop, a failed `CHECK` silently exits the entire method/procedure** (like `RETURN`)! Explicit `IF ... RETURN.` or `IF ... CONTINUE.` avoids accidental early exits `[Ref-4]`, `[Ref-8]`.
</details>

---

**Q10. Explain the exact difference between a `Structure`, a `Work Area`, and an `Internal Table`.**
<details>
<summary>Reveal Answer</summary>

- **Structure (`TYPES: BEGIN OF ...` / `DATA ls_...`):** A composite data object grouping related fields of **one single record** `[Ref-1]`, `[Ref-9]`.
- **Internal Table (`DATA lt_...`):** A dynamic in-memory collection storing **0 to N rows** of the same line type `[Ref-1]`, `[Ref-10]`.
- **Work Area:** A single Structure variable used as a temporary buffer to hold/process **one row copy at a time** when reading from or inserting into an Internal Table `[Ref-1]`, `[Ref-10]`.
</details>

---

**Q11. Look at this code:
```abap
LOOP AT lt_employees INTO DATA(ls_emp).
  ls_emp-salary += '1000.00'.
ENDLOOP.
```
After `ENDLOOP`, did any employee's salary inside `lt_employees` actually increase? Why or why not?**
<details>
<summary>Reveal Answer</summary>

**NO!** `INTO DATA(ls_emp)` copies each row into an independent local work area. Without `MODIFY lt_employees FROM ls_emp.` (or better yet, using **`ASSIGNING FIELD-SYMBOL(<ls_emp>)`**), changes to `ls_emp` are discarded on the next iteration `[Ref-1]`, `[Ref-10]`.
</details>

---

**Q12. Compare `STANDARD TABLE`, `SORTED TABLE`, and `HASHED TABLE` in terms of key uniqueness and Big-O key-read complexity.**
<details>
<summary>Reveal Answer</summary>

- **`STANDARD TABLE`:** `NON-UNIQUE` (or `EMPTY`) key → **`O(n)`** linear scan `[Ref-10]`.
- **`SORTED TABLE`:** `UNIQUE` or `NON-UNIQUE` key → **`O(log n)`** binary search `[Ref-10]`.
- **`HASHED TABLE`:** **`UNIQUE` key ONLY** → **`O(1)`** constant-time hash lookup regardless of table size `[Ref-10]`.
</details>

---

**Q13. Why is `INSERT ... INTO TABLE lt_tab` safer for generic internal tables than `APPEND ... TO lt_tab`?**
<details>
<summary>Reveal Answer</summary>

`APPEND` always tries to tack a row onto the physical end—which fails/dumps if the key violates sort order on a `SORTED TABLE` and is **syntax-forbidden on `HASHED TABLE`s**. **`INSERT ... INTO TABLE`** works properly across `Standard`, `Sorted`, AND `Hashed` tables `[Ref-4]`, `[Ref-10]`.
</details>

---

**Q14. What short dump occurs if you dereference a `FIELD-SYMBOL` after a failed `READ TABLE lt_tab ASSIGNING <fs> WITH KEY ...`, and how do you prevent it?**
<details>
<summary>Reveal Answer</summary>

Short dump **`GETWA_NOT_ASSIGNED`** (if `<fs>` was previously unassigned—or worse, silently mutating the *previous* assigned row if `<fs>` wasn't unassigned!). Prevent it by checking **`IF sy-subrc = 0 AND <fs> IS ASSIGNED`** (or `UNASSIGN <fs>` beforehand) `[Ref-10]`, `[Ref-11]`.
</details>

---

**Q15. What does the `#` symbol mean in `lt_employees = VALUE #( ( id = 101 name = 'Alex' ) ).`? Does it make ABAP dynamically typed?**
<details>
<summary>Reveal Answer</summary>

**No—ABAP remains 100% statically typed at compile time!** The `#` symbol simply instructs the compiler to infer the exact static type from the known target operand (`lt_employees`) `[Ref-12]`.
</details>

---

**Q16. You write `DATA(lt_subset) = FILTER #( lt_std_orders WHERE status = 'A' ).` on a plain `STANDARD TABLE` with `DEFAULT KEY`, and the compiler rejects it. Why?**
<details>
<summary>Reveal Answer</summary>

The **`FILTER`** operator requires the source internal table to have a **`SORTED`** or **`HASHED`** primary key (or secondary key specified via `USING KEY`) matching the `WHERE` fields so SAP can guarantee high-speed filtering rather than hidden `O(n)` full scans `[Ref-12]`.
</details>

---

**Q17. Which two modern constructor operators from Step 32 replace (a) mapping matching fields + renaming `emp_no -> id` between two structures, and (b) summing all `net_amount` values in an internal table into one total variable?**
<details>
<summary>Reveal Answer</summary>

- **(a)** **`CORRESPONDING #( ls_src MAPPING id = emp_no )`** `[Ref-12]`.
- **(b)** **`REDUCE ty_amount( INIT sum = 0 FOR row IN lt_orders NEXT sum = sum + row-net_amount )`** `[Ref-12]`.
</details>

---

**Q18. How do you format a numeric-text document number `lv_vbeln = '0000009876'` *without* leading zeros and a date `lv_date = '20270509'` as `2027-05-09` inside a single String Template?**
<details>
<summary>Reveal Answer</summary>

```abap
DATA(lv_text) = |Order { lv_vbeln ALPHA = OUT } on { lv_date DATE = ISO }|.
" Result: "Order 9876 on 2027-05-09"
```
`[Ref-13]`, `[Ref-14]`.
</details>

---

**Q19. Given `DATA(lv_start) = CONV d( '20280225' ).` (note: 2028 is a leap year!), what is the value of `lv_start += 5.`? And why is `sy-datum` disallowed in ABAP for Cloud Development?**
<details>
<summary>Reveal Answer</summary>

1. **`'20280301'`** (March 1, 2028)—because `TYPE d` arithmetic automatically accounts for leap-year February 29 (`25 + 5 → Feb 26, 27, 28, 29, Mar 1`) `[Ref-14]`.
2. In **ABAP Cloud**, server-level `sy-datum` / `sy-uzeit` are blocked because multi-region cloud infrastructure runs in UTC independent of user locales; use **`cl_abap_context_info=>get_system_date( )`** / **`get_user_time_zone( )`** (or `utclong_current( )`) instead `[Ref-14]`.
</details>

---

**Q20. Your global S/4HANA app records when a warehouse shipment leaves Singapore and displays that exact moment to a finance manager in New York (`'EST'`). Which built-in ABAP type, current-time function, and conversion statement should you use?**
<details>
<summary>Reveal Answer</summary>

Store the exact UTC moment in built-in type **`utclong`** captured via **`utclong_current( )`**, and convert it for display using:
```abap
CONVERT UTCLONG lv_shipped_utc
  INTO DATE DATA(lv_ny_date)
       TIME DATA(lv_ny_time)
  TIME ZONE 'EST'.
```
`[Ref-1]`, `[Ref-14]`.
</details>

---

## Congratulations on Completing Category 2!

Once you have run **Portfolio Project 1** and scored **17+ / 20** on the Checkpoint Quiz above, you possess both the Classic ABAP fluency to read legacy SAP code and the Modern 2027 Clean ABAP skills needed for S/4HANA and ABAP Cloud!

- Return to [00-Cat2-Learning-Guide-and-Tracker.md](./00-Cat2-Learning-Guide-and-Tracker.md) to check off all 16 steps, or
- Head back to the master [ABAP_2027_High_Level_Roadmap.md](../ABAP_2027_High_Level_Roadmap.md) when you're ready to start **Category 3: Database, DDIC & SAP HANA Pushdown (`Steps 19–25, 42–43`)**!
