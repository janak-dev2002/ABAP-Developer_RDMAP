# Lesson 01: First Program, Variables, Elementary/DDIC Types & Constants

> **Covers Roadmap Steps 7, 8, 9 & 10** `[Ref-1]`
> - **Step 7:** *Write Your First ABAP Program*
> - **Step 8:** *Learn ABAP Variables*
> - **Step 9:** *Learn ABAP Data Types*
> - **Step 10:** *Learn Constants*
>
> **Sources Bound:** `[Ref-1]`, `[Ref-2]`, `[Ref-3]`, `[Ref-4]`, `[Ref-5]`, `[Ref-6]`, `[Ref-15]`

---

## 1. Plain-English Core Idea

Every ABAP program—whether a 20-year-old SAP GUI report or a brand-new 2027 ABAP Cloud class—follows the same four-stage rhythm: **introduce the program unit, declare or infer data containers, process business rules, and emit output** `[Ref-1]`, `[Ref-5]`.

If you come from **Java, C#, or SQL**:
- ABAP keywords are **case-insensitive** (`data`, `DATA`, and `Data` mean the same thing, though uppercase keywords + lowercase identifiers is the universal SAP convention) `[Ref-3]`, `[Ref-4]`.
- Every ABAP statement ends with a **period `.`** (not a semicolon `;`) `[Ref-3]`, `[Ref-5]`.
- Single quotes `'...'` create fixed-length character literals, whereas backticks `` `...` `` create variable-length `string` literals (and pipes `|...|` create String Templates!) `[Ref-5]`, `[Ref-13]`.

---

## 2. Step 7 Deep Dive: Your First ABAP Program & Anatomy

### The 4-Part Structure of an Executable ABAP Unit `[Ref-1]`

```mermaid
flowchart LR
    P["1. Program Header (REPORT or CLASS)"] --> D["2. Declarations (TYPES, CONSTANTS, DATA)"]
    D --> L["3. Processing Logic (Calculations, SQL, Conditions, Loops)"]
    L --> O["4. Output (Classic WRITE or Cloud out->write)"]
```

### Side-by-Side: Classic SAP GUI (`SE38`) vs. Modern ABAP Cloud (`Eclipse ADT`)

Depending on where you practice, here is the exact same "First Program" in both environments `[Ref-1]`, `[Ref-2]`, `[Ref-5]`, `[Ref-15]`:

#### A. Classic Executable Report (`SAP GUI` → `SE38`, Run with `F8`) `[Ref-1]`, `[Ref-15]`
```abap
REPORT z_first_program.

* 1. Declarations
DATA lv_greeting TYPE string.

" 2. Processing Logic
lv_greeting = 'My First ABAP Program'.

" 3. Output (Classic List Screen)
WRITE: / lv_greeting.
```

#### B. Modern ABAP Cloud Console Class (`Eclipse ADT`, Run with `F9`) `[Ref-2]`, `[Ref-5]`
```abap
CLASS zcl_first_program DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    INTERFACES if_oo_adt_classrun.
ENDCLASS.

CLASS zcl_first_program IMPLEMENTATION.
  METHOD if_oo_adt_classrun~main.
    " Declarations + Processing Logic (Inline Modern Style)
    DATA(lv_greeting) = `My First ABAP Program`.

    " Output (Eclipse ADT Console)
    out->write( lv_greeting ).
  ENDMETHOD.
ENDCLASS.
```

### Four Essential Syntax Mechanics to Notice Immediately `[Ref-3]`, `[Ref-4]`, `[Ref-5]`
1. **Period `.` Ends Every Statement:** Forgetting the period at the end of a line is the #1 day-one syntax error in ABAP `[Ref-3]`.
2. **Comments (`*` vs. `"`):**
   - `*` in **column 1** (very first character of a line) comments out the entire line `[Ref-3]`.
   - `"` anywhere on a line comments out the rest of that line (**Clean ABAP strongly prefers `"` comments** because they indent cleanly with your code!) `[Ref-4]`.
3. **Chained Statements (`:` + `,`):**
   - In legacy code you will often see `WRITE: 'Hello', lv_name.` or `DATA: lv_a TYPE i, lv_b TYPE i.`—the colon `:` repeats the keyword for each comma-separated part until the period `.` `[Ref-3]`, `[Ref-5]`.
   - **Clean ABAP Rule `[Ref-4]`:** Avoid chaining unrelated declarations with `DATA:`; write one clear statement per line instead.
4. **Slash `/` in Classic `WRITE`:** In `WRITE: / lv_greeting.`, the `/` starts a **new line** on the classic SAP GUI list output `[Ref-15]`.

---

## 3. Step 8 Deep Dive: ABAP Variables (Classic vs. Modern Inline)

A **variable** (called a named **data object** in SAP documentation) holds changeable data in memory during execution `[Ref-1]`, `[Ref-5]`.

### 1. Traditional Upfront Declaration (`DATA`) `[Ref-1]`, `[Ref-5]`
```abap
DATA lv_name TYPE string.
DATA lv_age  TYPE i VALUE 25.

lv_name = 'Alex'.
```
- `VALUE` sets an optional starting value; if omitted, ABAP automatically initializes every variable to a clean type-specific **initial value** (`0` for numbers, spaces for `c`, empty `""` for `string`, `'00000000'` for date `d`—never `null`!) `[Ref-5]`.

### 2. Modern Inline Declaration (`DATA(...)` & `FINAL(...)`) `[Ref-1]`, `[Ref-4]`, `[Ref-5]`
Introduced in modern ABAP (7.40+), inline declarations let the compiler infer the exact type from the right-hand side at the exact point you first need the variable `[Ref-1]`, `[Ref-5]`:

```abap
DATA(lv_name)  = `Alex`.     " Inferred as TYPE string (because of backticks!)
DATA(lv_count) = 10.         " Inferred as TYPE i (4-byte integer)

" Immutable variable: cannot be modified after initialization!
FINAL(lv_tax_year) = 2027.
```

> **Watch Out for Quote Inference (`'Alex'` vs. `` `Alex` ``) `[Ref-5]`, `[Ref-13]`:**
> - `DATA(lv_a) = 'Alex'.` infers fixed-length **`TYPE c LENGTH 4`** (and `'   '` trailing spaces get stripped!).
> - ``DATA(lv_b) = `Alex`.`` infers variable-length **`TYPE string`**—almost always what you want for inline text!

### 3. Naming Conventions: Legacy Prefixes vs. Clean ABAP `[Ref-1]`, `[Ref-4]`
- **Enterprise Legacy Code:** Heavily uses Hungarian prefixes like `lv_` (local variable), `gv_` (global variable), `ls_` (local structure), `lt_` (local internal table), `lo_` (local object) `[Ref-1]`, `[Ref-4]`.
- **Clean ABAP Styleguide `[Ref-4]`:** Recommends dropping prefixes in new small OO methods (`customer_name` instead of `lv_customer_name`), **or** following your project team's agreed convention consistently. We show `lv_`/`ls_`/`lt_` where helpful in foundational examples because you will read them daily in real SAP systems and in the roadmap `[Ref-1]`.

---

## 4. Step 9 Deep Dive: ABAP Elementary & Dictionary Data Types

### All 9 Core Elementary Data Types from Step 9 `[Ref-1]`, `[Ref-5]`, `[Ref-6]`

SAP groups elementary built-in types into **Fixed-Length** (some require `LENGTH` / `DECIMALS`, called *incomplete types*) and **Variable-Length** `[Ref-5]`:

| Type | Category | Length / Precision | Initial Value | Enterprise Use Case & Key Rule |
| :---: | :--- | :--- | :---: | :--- |
| **`c`** | Text field (Fixed) | `1` to `262,143` chars (default `1`!) | Spaces `' '` | Fixed codes (e.g., Status `'A'`, Country `'DE'`). *Warning:* `DATA lv_code TYPE c.` without `LENGTH` is **only 1 character long**! `[Ref-5]` |
| **`n`** | Numeric text (Fixed) | `1` to `262,143` digits (default `1`) | Zeros `'0..0'` | Leading-zero identifiers like Document Numbers `'0000100045'` or ZIP codes (not for math!) `[Ref-5]`. |
| **`i`** | Integer (4-byte) | `-2,147,483,648` to `+2,147,483,647` | `0` | Counters, indexes, quantities without decimals. *(Modern ABAP also adds 8-byte `int8`)* `[Ref-5]`, `[Ref-6]`. |
| **`p`** | **Packed Number** | `1` to `16` bytes (`DECIMALS 0..14`) | `0` | **Mandatory for financial prices, currencies & exact quantities** (like Java `BigDecimal`) `[Ref-5]`, `[Ref-6]`. |
| **`f`** | Binary Float (8-byte) | ~15–17 significant digits | `0` | Scientific approximations ONLY. **Never use `TYPE f` for money** due to binary rounding errors! *(Prefer `p` or decimal float `decfloat34`)* `[Ref-4]`, `[Ref-6]`. |
| **`d`** | Date (Fixed) | `8` chars (`YYYYMMDD`) | `'00000000'` | Calendar dates, e.g., `'20271129'` for Nov 29, 2027 `[Ref-5]`, `[Ref-14]`. |
| **`t`** | Time (Fixed) | `6` chars (`HHMMSS`) | `'000000'` | 24-hour clock time, e.g., `'143000'` for 2:30 PM `[Ref-5]`, `[Ref-14]`. |
| **`string`** | Text string (Dynamic) | Dynamic (grows/shrinks in memory) | Empty `""` | Descriptions, JSON payloads, messages, names `[Ref-5]`, `[Ref-13]`. |
| **`xstring`** | Byte string (Dynamic) | Dynamic raw hexadecimal bytes | Empty | PDFs, images, Excel attachments, cryptographic hashes *(fixed-length cousin is `x`)* `[Ref-5]`. |

```abap
" Examples of explicit elementary declarations:
DATA lv_country_code TYPE c LENGTH 2 VALUE 'LK'.
DATA lv_emp_number   TYPE n LENGTH 6 VALUE '42'.     " Stored as '000042'!
DATA lv_headcount    TYPE i          VALUE 150.
DATA lv_unit_price   TYPE p LENGTH 8 DECIMALS 2 VALUE '1499.95'.
DATA lv_hire_date    TYPE d          VALUE '20260401'.
DATA lv_shift_start  TYPE t          VALUE '083000'.
DATA lv_full_name    TYPE string     VALUE `Sangeeth Perera`.
DATA lv_pdf_bytes    TYPE xstring.
```

> **Packed Number Literal Rule (`TYPE p`) `[Ref-5]`, `[Ref-6]`:** Notice `'1499.95'` is written inside single quotes! Because ABAP uses `.` to end statements, decimal literals in `VALUE` or assignments are written as character literals `'1499.95'` (or constructed cleanly in expressions).

### Local `TYPES` vs. Centralized ABAP Dictionary (DDIC) Types `[Ref-1]`, `[Ref-5]`

In real SAP S/4HANA projects, you rarely scatter `TYPE p LENGTH 8 DECIMALS 2` across 500 programs `[Ref-1]`. Instead:
1. **Local Types (`TYPES`):** Defined inside a class or program for internal helper shapes:
   ```abap
   TYPES ty_salary TYPE p LENGTH 8 DECIMALS 2.
   DATA lv_base_salary TYPE ty_salary.
   ```
2. **Global Dictionary / CDS Types (The Professional Standard) `[Ref-1]`, `[Ref-5]`:**
   You reference a centrally governed Data Element or CDS/Table field (e.g., `TYPE bukrs` for Company Code or `TYPE /dmo/travel_id` in ABAP Cloud) so if SAP or your architect updates a business definition, every program stays 100% consistent `[Ref-1]`, `[Ref-5]`:
   ```abap
   " Referencing a global ABAP Cloud / DDIC Data Element:
   DATA lv_currency TYPE /dmo/currency_code VALUE 'USD'.
   ```

---

## 5. Step 10 Deep Dive: Constants & Enumerations (No Magic Values!)

Scattering unexplained "magic values" like `'A'`, `'X'`, or `'0.18'` across thousands of lines makes code fragile and impossible to maintain `[Ref-1]`, `[Ref-4]`.

### 1. Single & Structured Constants (`CONSTANTS`) `[Ref-1]`, `[Ref-4]`, `[Ref-5]`
```abap
" Single Constant (Step 10 Roadmap Example):
CONSTANTS gc_active_status TYPE c LENGTH 1 VALUE 'A'.

" Clean ABAP Best Practice: Group related constants into one Structure!
CONSTANTS:
  BEGIN OF gc_order_status,
    open      TYPE c LENGTH 1 VALUE 'O',
    approved  TYPE c LENGTH 1 VALUE 'A',
    cancelled TYPE c LENGTH 1 VALUE 'C',
  END OF gc_order_status.

" Usage reads like plain English:
DATA(lv_current_status) = gc_order_status-approved.
```

### 2. Modern Enumerated Types (`TYPES BEGIN OF ENUM`) `[Ref-4]`, `[Ref-5]`
When you want strict compile-time type safety (so nobody can accidentally pass `'Z'` into a status variable), modern ABAP supports **Enumerations** `[Ref-4]`, `[Ref-5]`:
```abap
TYPES:
  BEGIN OF ENUM ty_priority STRUCTURE gc_priority,
    low,
    medium,
    high,
  END OF ENUM ty_priority STRUCTURE gc_priority.

DATA(lv_ticket_priority) = gc_priority-high.
```

---

## 6. Common Beginner Pitfalls to Avoid

1. **Forgetting `LENGTH` on `TYPE c` or `TYPE n`:** Writing `DATA lv_name TYPE c.` creates a **1-character** variable, silently truncating `'Alex'` into `'A'`! Always specify `LENGTH` on `c`/`n`, or use `TYPE string` `[Ref-5]`.
2. **Using `TYPE f` for Currency/Financial Math:** Binary floating-point `0.1 + 0.2` produces `0.30000000000000004`. Always use **`TYPE p DECIMALS ...`** (or `decfloat34`) for accounting and pricing `[Ref-4]`, `[Ref-6]`.
3. **Using Single Quotes with Inline `DATA(...)` for Dynamic Text:** `DATA(lv_msg) = 'Hello '.` strips the trailing space and locks `lv_msg` to fixed length 5. Use backticks ``DATA(lv_msg) = `Hello `.`` or String Templates `|Hello |` when you want `TYPE string` `[Ref-5]`, `[Ref-13]`.

---

## 7. Key Takeaways & Verified References

- **Executable ABAP** always flows through `Program/Class → Declarations → Processing Logic → Output` (`WRITE` in `SE38`, `out->write( )` in `ADT`) `[Ref-1]`, `[Ref-5]`.
- **Read both styles fluently:** Classic code declares `DATA` at the top; modern Clean ABAP declares `DATA(...)` / `FINAL(...)` inline right where needed `[Ref-1]`, `[Ref-4]`.
- **Type discipline:** Know the 9 core elementary types (`C`, `N`, `I`, `P`, `F`, `D`, `T`, `STRING`, `XSTRING`), use `P` for money, prefer centralized **DDIC types** for business fields, and replace magic literals with **`CONSTANTS`** or **`ENUM`** `[Ref-1]`, `[Ref-4]`, `[Ref-5]`.

### References Used in This Lesson
- **`[Ref-1]`** DotCube Technologies — *How to Become an ABAP Developer in 2027 (Steps 7–10)*: https://www.dotcubetechnologies.com/blogs/how-to-become-abap-developer-2027?hl=en-IN
- **`[Ref-2]`** SAP Learning — *Acquiring Core ABAP Skills*: https://learning.sap.com/learning-journeys/acquire-core-abap-skills
- **`[Ref-3]`** SAP Help Portal — *ABAP Keyword Documentation*: https://help.sap.com/docs/abap-keyword-documentation
- **`[Ref-4]`** SAP Official GitHub — *Clean ABAP Styleguide (Names, Constants, Data Types, Comments)*: https://github.com/SAP/styleguides/blob/main/clean-abap/CleanABAP.md
- **`[Ref-5]`** SAP Samples GitHub — *ABAP Cheat Sheet: Data Types and Data Objects (`16_Data_Types_and_Objects.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/16_Data_Types_and_Objects.md
- **`[Ref-6]`** SAP Samples GitHub — *ABAP Cheat Sheet: Numeric Operations in ABAP (`29_Numeric_Operations.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/29_Numeric_Operations.md
- **`[Ref-15]`** SAP Samples GitHub — *ABAP Cheat Sheet: Selection Screens and Classic Lists (`20_Selection_Screens_Lists.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/20_Selection_Screens_Lists.md

---

**Previous:** [← 00-Cat2-Learning-Guide-and-Tracker.md](./00-Cat2-Learning-Guide-and-Tracker.md) | **Next Up:** [02-Steps11-to-13-Operators-Conditionals-and-Loops.md →](./02-Steps11-to-13-Operators-Conditionals-and-Loops.md)
