# Lesson 03: Structures, Work Areas & Mastering Internal Tables

> **Covers Roadmap Steps 14, 16 & 17** `[Ref-1]`
> - **Step 14:** *Master Internal Tables*
> - **Step 16:** *Learn Structures*
> - **Step 17:** *Learn Work Areas*
>
> **Sources Bound:** `[Ref-1]`, `[Ref-3]`, `[Ref-4]`, `[Ref-9]`, `[Ref-10]`, `[Ref-12]`

---

## 1. Plain-English Core Idea

If you remember only **one** concept from Category 2, make it this pair: **Structures** and **Internal Tables** `[Ref-1]`, `[Ref-9]`, `[Ref-10]`.

- A **Structure** is **one single business record** in memory (like a Java `record Employee(...)`, POJO, or a single row from a SQL table) `[Ref-1]`, `[Ref-9]`.
- An **Internal Table (`itab`)** is a **dynamic, multi-row table in ABAP memory** (like `List<Employee>` or `Map<Integer, Employee>` on steroids—with built-in SQL-like keys, `WHERE` filtering, sorting, and binary/hash lookups!) `[Ref-1]`, `[Ref-10]`.
- A **Work Area** is simply a **Structure variable** used to hold, inspect, or construct **one row at a time** while moving data into or out of an Internal Table `[Ref-1]`, `[Ref-10]`.

---

## 2. Visual Mental Model: How SAP Processes Enterprise Data

```mermaid
flowchart LR
    DB[("SAP HANA Database Table (Persistent Rows)")] -->|"SELECT INTO TABLE"| IT["Internal Table lt_employees (0..N Rows in ABAP RAM)"]
    IT <-->|"1 Row at a Time (READ / LOOP / APPEND)"| WA["Work Area ls_employee (Single Structure Variable)"]
    WA --> Logic["Business Logic (Validate, Calculate, Format)"]
```

---

## 3. Step 14 (Part 1): Your First Scalar Internal Table `[Ref-1]`, `[Ref-10]`

Before grouping multiple columns together, Step 14 of the roadmap starts with the simplest possible Internal Table—a dynamic list of integers `[Ref-1]`:

```abap
" 1. Declare an Internal Table of integers (WITH EMPTY KEY is Clean/Cloud best practice for general lists)
DATA lt_numbers TYPE STANDARD TABLE OF i WITH EMPTY KEY.

" 2. Add rows to the end of the table (Classic APPEND)
APPEND 10 TO lt_numbers.
APPEND 20 TO lt_numbers.
APPEND 30 TO lt_numbers.

" 3. Loop through every row into an inline work-area variable
LOOP AT lt_numbers INTO DATA(lv_number).
  " Classic: WRITE: / lv_number.
  " Cloud:   out->write( lv_number ).
ENDLOOP.
```
*(In Lesson 05, you'll see how `VALUE #( ( 10 ) ( 20 ) ( 30 ) )` builds `lt_numbers` in a single expression! `[Ref-10]`, `[Ref-12]`)*

---

## 4. Step 16 Deep Dive: Structures (Modeling One Business Row)

Real business records aren't lone integers—an Employee has an `ID`, `Name`, `Department`, and `Salary` `[Ref-1]`. A **Structure** groups those related fields under one roof `[Ref-1]`, `[Ref-9]`.

### 1. Defining a Structured Type (`TYPES: BEGIN OF ...`) & Creating a Structure `[Ref-9]`

```abap
" Step 16 Blueprint (Structured Data Type — reserves ZERO memory):
TYPES:
  BEGIN OF ty_employee,
    id         TYPE i,
    name       TYPE string,
    department TYPE c LENGTH 10,
    salary     TYPE p LENGTH 8 DECIMALS 2,
  END OF ty_employee.

" Actual Structure Variable in memory (Work Area):
DATA ls_employee TYPE ty_employee.
```
*(In real enterprise projects, you can also type a structure directly against a global ABAP Dictionary structure or database table, e.g., `DATA ls_travel TYPE /dmo/travel.` `[Ref-1]`, `[Ref-9]`.)*

### 2. Accessing Fields with the Component Selector (`-`) `[Ref-9]`

Use a hyphen `-` (**with NO spaces around it!**) to read or write individual fields of a structure `[Ref-9]`:

```abap
" Classic field-by-field population:
ls_employee-id         = 101.
ls_employee-name       = `Amaya Silva`.
ls_employee-department = 'FINANCE'.
ls_employee-salary     = '85000.00'.

" Modern Clean ABAP population using VALUE #( ... ):
ls_employee = VALUE #(
  id         = 101
  name       = `Amaya Silva`
  department = 'FINANCE'
  salary     = '85000.00'
).

" Reset all fields of the structure back to initial values (0 / '' / spaces):
CLEAR ls_employee.
```

### 3. Flat, Nested & Deep Structures `[Ref-9]`
- **Flat Structure:** Contains only fixed-length elementary types (`c`, `n`, `i`, `p`, `d`, `t`) `[Ref-9]`.
- **Nested Structure:** A structure where at least one component is *another structure* (e.g., `ls_employee-address-city`) `[Ref-9]`.
- **Deep Structure:** Contains at least one dynamic/reference component—such as a **`string`**, **`xstring`**, object reference, or even an entire nested **Internal Table** (common in JSON/OData payloads like `Order Header` containing an `Items` table!) `[Ref-9]`.

---

## 5. Step 17 & Step 14 (Part 2): Work Areas & Core Internal Table Operations

Now combine **Step 16 (Structure)** + **Step 14 (Internal Table)** + **Step 17 (Work Area)**!
An Internal Table of employees is simply **many `ty_employee` rows stacked together**, and a **Work Area (`ls_emp`)** is a single `ty_employee` structure used to pass rows in or copy rows out `[Ref-1]`, `[Ref-10]`:

```abap
" Define a reusable Table Type (Clean ABAP best practice — needed for method parameters!):
TYPES tt_employees TYPE STANDARD TABLE OF ty_employee WITH DEFAULT KEY.

DATA lt_employees TYPE tt_employees.
DATA ls_emp       TYPE ty_employee.   " <-- Explicit Classic Work Area
```

### All 7 Core Internal Table Operations You Will Use Every Day `[Ref-1]`, `[Ref-10]`

#### 1. Adding Rows (`APPEND` vs. `INSERT` vs. `VALUE`) `[Ref-10]`
```abap
" Classic Work Area style (still everywhere in existing SAP systems!):
CLEAR ls_emp.                                " ALWAYS clear reusable work areas before filling!
ls_emp-id         = 101.
ls_emp-name       = `Amaya Silva`.
ls_emp-department = 'FINANCE'.
ls_emp-salary     = '85000.00'.
APPEND ls_emp TO lt_employees.               " Adds to bottom of Standard Table

" INSERT works across ALL table types (Standard, Sorted, AND Hashed!):
INSERT VALUE #(
  id         = 102
  name       = `Kasun Fernando`
  department = 'IT'
  salary     = '92000.00'
) INTO TABLE lt_employees.
```
> **Clean ABAP Tip `[Ref-4]`, `[Ref-10]`:** Prefer `INSERT ... INTO TABLE` when working generically across table types, because `APPEND` can fail or dump if adding out-of-order keys to `SORTED` tables and is forbidden on `HASHED` tables!

#### 2. Counting Rows (`lines( )`) & Checking Empty (`IS INITIAL`) `[Ref-4]`, `[Ref-10]`
```abap
IF lt_employees IS NOT INITIAL.
  DATA(lv_count) = lines( lt_employees ).    " Built-in function: returns row count (e.g., 2)
ENDIF.
```

#### 3. Reading a Single Row (`READ TABLE` vs. Modern Table Expression `[...]`) `[Ref-4]`, `[Ref-10]`

Compare **Classic Work Area `READ TABLE`** (essential to read legacy code) with **Modern Table Expressions** `[Ref-4]`, `[Ref-10]`:

```abap
" A. Classic READ TABLE into a Work Area (checks sy-subrc = 0):
READ TABLE lt_employees INTO DATA(ls_found) WITH KEY id = 102.
IF sy-subrc = 0.
  " Found! ls_found holds a COPY of row 102
ENDIF.

" B. Modern Table Expression (throws CX_SY_ITAB_LINE_NOT_FOUND if missing unless OPTIONAL/DEFAULT used):
DATA(ls_safe) = VALUE #( lt_employees[ id = 102 ] OPTIONAL ).
IF ls_safe IS NOT INITIAL.
  " Found cleanly without touching sy-subrc!
ENDIF.

" Check existence ONLY (without copying any data into a work area!):
IF line_exists( lt_employees[ department = 'IT' ] ).
  " At least one IT employee exists!
ENDIF.
```

#### 4. Looping & Filtering (`LOOP AT ... INTO ... WHERE`) `[Ref-1]`, `[Ref-10]`
```abap
LOOP AT lt_employees INTO DATA(ls_it_emp) WHERE department = 'IT'.
  " ls_it_emp is a Work Area COPY of each matching row
ENDLOOP.
```

#### 5. Updating Rows via Work Area (`MODIFY`) `[Ref-10]`
> **Crucial Work Area Memory Rule `[Ref-1]`, `[Ref-10]`:** Because `INTO ls_emp` creates an **independent copy** in the work area, changing `ls_emp-salary` alone **does NOT update the internal table** until you call `MODIFY`! *(In Lesson 04, you'll see why `ASSIGNING FIELD-SYMBOL` skips both the copy and `MODIFY`!)*

```abap
LOOP AT lt_employees INTO ls_emp WHERE department = 'FINANCE'.
  ls_emp-salary += '5000.00'.
  MODIFY lt_employees FROM ls_emp.           " Copies modified work area back to current row (sy-tabix)
ENDLOOP.
```

#### 6. Sorting & Deleting Rows (`SORT`, `DELETE`) `[Ref-10]`
```abap
" Sort a Standard Table descending by salary, then ascending by name:
SORT lt_employees BY salary DESCENDING name ASCENDING.

" Delete all rows matching a condition:
DELETE lt_employees WHERE salary < '50000.00'.
```

#### 7. Emptying Memory (`CLEAR` vs. `FREE`) `[Ref-10]`
- **`CLEAR lt_employees.`** — Deletes all rows (`0` lines), keeping initial allocated memory buffer ready if you immediately refill the table `[Ref-10]`.
- **`FREE lt_employees.`** — Deletes all rows **and releases the underlying RAM back to the server** (useful after processing giant tables) `[Ref-10]`.

---

## 6. Two Classic Work-Area Bugs You Must Never Write

1. **Forgetting `CLEAR ls_emp` When Reusing a Classic Work Area in a Loop:**
   If row 1 sets `ls_emp-bonus = 500` and row 2 doesn't assign `ls_emp-bonus`, row 2 accidentally inherits row 1's `500`! Either `CLEAR ls_emp.` at the start of every iteration, or construct fresh rows with `VALUE #( ... )` `[Ref-4]`, `[Ref-10]`.
2. **Obsolete Internal Tables `WITH HEADER LINE` (`OCCURS 0`):**
   20-year-old ABAP allowed `DATA lt_emp TYPE TABLE OF ty_employee WITH HEADER LINE.`, creating a table and a work area **with the exact same name** (`lt_emp` meant the work area in some statements and the table in `lt_emp[]`!). This is **strictly forbidden** in OO ABAP, Clean ABAP, and ABAP Cloud `[Ref-4]`, `[Ref-10]`.

---

## 7. Key Takeaways & Verified References

- **Structure (`ty_employee` / `ls_emp`)** = 1 row with named components accessed via `-` `[Ref-1]`, `[Ref-9]`.
- **Internal Table (`lt_employees`)** = 0..N rows in memory `[Ref-1]`, `[Ref-10]`.
- **Work Area** = A single structure variable holding a **copy** of one row; modifying a work area never alters the internal table unless written back via `MODIFY` `[Ref-1]`, `[Ref-10]`.
- Prefer **`VALUE #( ... )`**, **`INSERT ... INTO TABLE`**, **`line_exists( ... )`**, and **Table Expressions `lt_tab[ ... ]`** in new 2027 code while staying fluent in `APPEND` and `READ TABLE` for existing codebases `[Ref-1]`, `[Ref-4]`, `[Ref-10]`.

### References Used in This Lesson
- **`[Ref-1]`** DotCube Technologies — *How to Become an ABAP Developer in 2027 (Steps 14, 16, 17)*: https://www.dotcubetechnologies.com/blogs/how-to-become-abap-developer-2027?hl=en-IN
- **`[Ref-3]`** SAP Help Portal — *ABAP Keyword Documentation*: https://help.sap.com/docs/abap-keyword-documentation
- **`[Ref-4]`** SAP Official GitHub — *Clean ABAP Styleguide (Tables)*: https://github.com/SAP/styleguides/blob/main/clean-abap/CleanABAP.md
- **`[Ref-9]`** SAP Samples GitHub — *ABAP Cheat Sheet: Structures (`02_Structures.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/02_Structures.md
- **`[Ref-10]`** SAP Samples GitHub — *ABAP Cheat Sheet: Internal Tables (`01_Internal_Tables.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/01_Internal_Tables.md
- **`[Ref-12]`** SAP Samples GitHub — *ABAP Cheat Sheet: Constructor Expressions (`05_Constructor_Expressions.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/05_Constructor_Expressions.md

---

**Previous:** [← 02-Steps11-to-13-Operators-Conditionals-and-Loops.md](./02-Steps11-to-13-Operators-Conditionals-and-Loops.md) | **Next Up:** [04-Steps15-and-18-Table-Types-Performance-and-Field-Symbols.md →](./04-Steps15-and-18-Table-Types-Performance-and-Field-Symbols.md)
