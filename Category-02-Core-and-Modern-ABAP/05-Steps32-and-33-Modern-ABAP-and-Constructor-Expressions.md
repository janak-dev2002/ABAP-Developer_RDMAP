# Lesson 05: Modern ABAP Syntax & Constructor Expressions

> **Covers Roadmap Steps 32 & 33** `[Ref-1]`
> - **Step 32:** *Learn Modern ABAP Syntax (`DATA(...)`, `VALUE`, `NEW`, `CONV`, `CAST`, `CORRESPONDING`, `COND`, `SWITCH`, `REDUCE`, `FILTER`, `FOR`)*
> - **Step 33:** *Learn ABAP Expressions (Expression-oriented code & Readability)*
>
> **Sources Bound:** `[Ref-1]`, `[Ref-3]`, `[Ref-4]`, `[Ref-10]`, `[Ref-12]`

---

## 1. Plain-English Core Idea

As Step 32 of the roadmap puts it: **"Don't write 2027 ABAP entirely like code from 2005"** `[Ref-1]`.

Starting with ABAP 7.40 and continuing through S/4HANA and ABAP Cloud, SAP transformed ABAP from a verbose, statement-by-statement procedural language into a concise, **expression-oriented language** (similar to Java Streams, C# LINQ, and TypeScript) `[Ref-1]`, `[Ref-12]`.

Every **Constructor Expression** follows one universal grammar `[Ref-12]`:
```abap
OPERATOR type_or_#( parameters )
```
- **Explicit Type (`VALUE ty_employee( ... )`):** Required when the compiler cannot guess the type from the left-hand side (for example, `DATA(ls_emp) = VALUE ty_employee( ... ).`) `[Ref-12]`.
- **Inferred `#` Symbol (`VALUE #( ... )`):** Stands for *"use the exact type already known from the target variable or method parameter!"* `[Ref-12]`.

---

## 2. Visual Map of All 11 Step 32 Modern Constructs

```mermaid
flowchart TD
    M["Modern ABAP Expressions (Steps 32 & 33)"]
    M --> G1["1. Build & Map Data: DATA(...), VALUE, NEW, CORRESPONDING"]
    M --> G2["2. Convert & Cast Types: CONV, CAST"]
    M --> G3["3. Inline Decisions: COND, SWITCH"]
    M --> G4["4. Functional Table Ops: FOR, REDUCE, FILTER"]
```

---

## 3. Step 32 Deep Dive: All 11 Modern Constructs with Examples

Let's use a shared `ty_employee` structure across our examples so every operator is crystal clear `[Ref-12]`:
```abap
TYPES:
  BEGIN OF ty_employee,
    id         TYPE i,
    name       TYPE string,
    department TYPE c LENGTH 10,
    salary     TYPE p LENGTH 8 DECIMALS 2,
  END OF ty_employee.

TYPES tt_employees TYPE SORTED TABLE OF ty_employee WITH UNIQUE KEY id
  WITH NON-UNIQUE SORTED KEY by_dept COMPONENTS department.
```

### 1. `DATA(...)` & `FINAL(...)` — Inline Declarations `[Ref-1]`, `[Ref-5]`, `[Ref-12]`
Declares a variable (or immutable `FINAL` value) right at its first write position—eliminating 40-line variable blocks at the top of a method `[Ref-4]`, `[Ref-12]`:
```abap
DATA(lv_total)      = 100.                 " TYPE i
FINAL(lv_company)   = `Rizing Enterprise`. " Immutable TYPE string
```

### 2. `VALUE` — Construct Structures & Internal Tables in Place `[Ref-1]`, `[Ref-12]`
Replaces dozens of repetitive `ls-field = ...` and `APPEND` statements! Notice the **inner parentheses `( ... )`** for each row of an Internal Table `[Ref-12]`:

```abap
" Build a 3-row Internal Table in ONE clean expression:
DATA(lt_employees) = VALUE tt_employees(
  ( id = 101 name = `Amaya Silva`    department = 'FINANCE' salary = '85000.00' )
  ( id = 102 name = `Kasun Fernando` department = 'IT'      salary = '92000.00' )
  ( id = 103 name = `Nimali Perera`  department = 'IT'      salary = '98000.00' )
).

" Add a 4th row while KEEPING existing rows using BASE:
lt_employees = VALUE #( BASE lt_employees
  ( id = 104 name = `Ruwan Dias` department = 'SALES' salary = '78000.00' )
).
```

### 3. `NEW` — Instantiate Classes & Anonymous Data References `[Ref-1]`, `[Ref-12]`
Replaces legacy `CREATE OBJECT lo_calc.` and `CREATE DATA lr_data.` (just like `new` in Java!) `[Ref-4]`, `[Ref-12]`:
```abap
" Instantiate an Object-Oriented ABAP class (covered deeply in Category 4):
" DATA(lo_Order_Service) = NEW zcl_order_service( iv_region = 'APAC' ).

" Create a heap Data Reference to an integer initialized to 42:
DATA(lr_counter) = NEW i( 42 ).
```

### 4. `CONV` — Clean Inline Type Conversion `[Ref-1]`, `[Ref-12]`
When calling a method that expects a rigorous `TYPE string` or `TYPE d`, `CONV` converts a compatible value inline without declaring throwaway helper variables `[Ref-4]`, `[Ref-12]`:
```abap
" Convert character literal directly to Date (TYPE d) or Packed/Decfloat:
DATA(lv_cutoff_date) = CONV d( '20271231' ).
DATA(lv_tax_rate)    = CONV decfloat34( '0.18' ).
```
*(Tip: Use `EXACT type( ... )` instead of `CONV` whenever you want ABAP to throw a catchable exception if rounding or truncation would lose data! `[Ref-12]`)*

### 5. `CAST` — Upcasting & Downcasting References `[Ref-1]`, `[Ref-12]`
Replaces the legacy `?= ` downcast operator when working with polymorphic OO interfaces/classes or RTTI type descriptors `[Ref-4]`, `[Ref-12]`:
```abap
" Downcast generic root object reference back to specific subclass inline:
" DATA(lo_vip_customer) = CAST zcl_vip_customer( lo_generic_partner ).
```

### 6. `CORRESPONDING` — Map Matching Fields Between Structures or Tables `[Ref-1]`, `[Ref-12]`
Copies identically named fields from a source structure/table into a target (and supports explicit `MAPPING` and `EXCEPT` rules—much safer than old `MOVE-CORRESPONDING`!) `[Ref-12]`:
```abap
TYPES:
  BEGIN OF ty_emp_public_dto,
    emp_id    TYPE i,
    full_name TYPE string,
    department TYPE c LENGTH 10,
  END OF ty_emp_public_dto.

DATA(ls_source) = lt_employees[ id = 102 ].

" Maps matching 'department' automatically + renames id->emp_id & name->full_name:
DATA(ls_dto) = CORRESPONDING ty_emp_public_dto(
  ls_source
  MAPPING emp_id    = id
          full_name = name
).
```

### 7. `COND` & 8. `SWITCH` — Inline Conditional Expressions (`Step 33`) `[Ref-1]`, `[Ref-12]`
Instead of repeating `lv_status_text = ...` inside every branch of an `IF` or `CASE`, compute the value directly as an expression `[Ref-1]`, `[Ref-12]`:

```abap
DATA(lv_active) = abap_true.

" COND (Step 33 Roadmap Example — like a readable ternary a ? b : c):
DATA(lv_status_text) = COND string(
  WHEN lv_active = abap_true THEN `Active`
  ELSE `Inactive`
).

" SWITCH (Single-variable discrete matching):
DATA(lv_dept_title) = SWITCH string( ls_source-department
  WHEN 'IT'      THEN `Information Technology`
  WHEN 'FINANCE' THEN `Finance & Accounting`
  WHEN 'SALES'   THEN `Global Sales`
  ELSE `General Operations`
).
```

### 9. `FILTER` — High-Speed Subset Extraction from Internal Tables `[Ref-1]`, `[Ref-12]`
Extracts matching rows into a new internal table in one shot **without** writing a manual `LOOP`.
> **Mandatory Rule for `FILTER` `[Ref-12]`:** The source table **must** have a **`SORTED`** or **`HASHED`** primary key (or secondary key via `USING KEY`) covering the `WHERE` columns—SAP enforces this so `FILTER` is guaranteed to be fast!

```abap
" Extract ONLY 'IT' employees in 1 line using our secondary sorted key 'by_dept':
" (Note: FILTER requires exact type match on the right-hand side, so CONV #( 'IT' ) matches c LENGTH 10!)
DATA(lt_it_team) = FILTER #( lt_employees USING KEY by_dept WHERE department = CONV #( 'IT' ) ).
```

### 10. `FOR` — Iteration Expressions (Table Comprehensions) `[Ref-1]`, `[Ref-12]`
Transforms rows from one table shape into another (like Java `.stream().filter().map().toList()`) inside `VALUE #(...)` `[Ref-12]`:

```abap
TYPES tt_names TYPE STANDARD TABLE OF string WITH EMPTY KEY.

" Project only names of employees earning >= 90,000 into a string list:
DATA(lt_high_earner_names) = VALUE tt_names(
  FOR ls_e IN lt_employees
  WHERE ( salary >= '90000.00' )
  ( ls_e-name )
).
" Result: [ 'Kasun Fernando', 'Nimali Perera' ]
```

### 11. `REDUCE` — Aggregate a Table into a Single Result `[Ref-1]`, `[Ref-12]`
Folds an entire table into a single number, summary structure, or joined string (like Java `.reduce()` or SQL `SUM()`) `[Ref-12]`:

```abap
TYPES ty_total_pay TYPE p LENGTH 10 DECIMALS 2.

" Calculate total IT payroll in one expression:
DATA(lv_it_payroll) = REDUCE ty_total_pay(
  INIT lv_sum = CONV ty_total_pay( 0 )
  FOR ls_e IN lt_employees WHERE ( department = 'IT' )
  NEXT lv_sum = lv_sum + ls_e-salary
).
" Result: '190000.00'
```

---

## 4. Step 33 Deep Dive: Clean ABAP Readability Guardrails

Step 33 of the roadmap gives a golden senior-developer warning `[Ref-1]`:
> *"Don't use expressions merely to make code shorter. Prioritize readability."*

Both the **Clean ABAP Styleguide (`[Ref-4]`)** and **SAP Official Cheat Sheets (`[Ref-12]`)** emphasize two trade-offs when writing expression-oriented ABAP:
1. **Debuggability:** Inside a giant 25-line nested `VALUE #( FOR ... REDUCE #( COND #( SWITCH #( ... ) ) ) )`, you **cannot step line-by-line** in the ABAP Debugger the way you can inside a standard `LOOP AT` `[Ref-12]`.
2. **Cognitive Load:** Never nest `COND` inside `COND` or chain 5 constructors on one line `[Ref-4]`.

### Compare All Three Styles:
| Style | Verdict | Why |
| :--- | :---: | :--- |
| **2005 Legacy:** 18 lines of `CLEAR`, field assignments, and `APPEND` | Verbose | Repetitive boilerplate hides business intent `[Ref-1]`. |
| **2027 Clean Modern:** `VALUE #( ... )`, simple `COND`, `CORRESPONDING`, or 1-level `FOR`/`REDUCE` | **Best Practice** | Concise, self-documenting, and immediately understandable `[Ref-1]`, `[Ref-4]`. |
| **"Clever" Golfed Code:** 4 nested `FOR` + `REDUCE` + `SWITCH` + `CONV` in one statement | **Anti-Pattern** | Impossible to debug at 2 AM during a production incident `[Ref-1]`, `[Ref-4]`, `[Ref-12]`. |

---

## 5. Key Takeaways & Verified References

- **`#` means compile-time type inference**, NOT dynamic/untyped variables—ABAP remains 100% strongly statically typed `[Ref-12]`.
- Master the daily big six first (**`DATA(...)`**, **`VALUE`**, **`NEW`**, **`CONV`**, **`CORRESPONDING`**, **`COND`/`SWITCH`**), then apply **`FILTER`**, **`FOR`**, and **`REDUCE`** for clean functional collection transformations `[Ref-1]`, `[Ref-12]`.
- Whenever a `FOR` or `REDUCE` grows complex or needs multi-step debugging, **a clean `LOOP AT ... ASSIGNING FIELD-SYMBOL(...)` is clearer and faster** `[Ref-4]`, `[Ref-12]`.

### References Used in This Lesson
- **`[Ref-1]`** DotCube Technologies — *How to Become an ABAP Developer in 2027 (Steps 32 & 33)*: https://www.dotcubetechnologies.com/blogs/how-to-become-abap-developer-2027?hl=en-IN
- **`[Ref-3]`** SAP Help Portal — *ABAP Keyword Documentation*: https://help.sap.com/docs/abap-keyword-documentation
- **`[Ref-4]`** SAP Official GitHub — *Clean ABAP Styleguide (Language: Prefer Object Orientation & New Constructs, Keep Expressions Readable)*: https://github.com/SAP/styleguides/blob/main/clean-abap/CleanABAP.md
- **`[Ref-10]`** SAP Samples GitHub — *ABAP Cheat Sheet: Internal Tables (`01_Internal_Tables.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/01_Internal_Tables.md
- **`[Ref-12]`** SAP Samples GitHub — *ABAP Cheat Sheet: Constructor Expressions (`05_Constructor_Expressions.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/05_Constructor_Expressions.md

---

**Previous:** [← 04-Steps15-and-18-Table-Types-Performance-and-Field-Symbols.md](./04-Steps15-and-18-Table-Types-Performance-and-Field-Symbols.md) | **Next Up:** [06-Steps34-and-35-Strings-Dates-Timestamps-and-Timezones.md →](./06-Steps34-and-35-Strings-Dates-Timestamps-and-Timezones.md)
