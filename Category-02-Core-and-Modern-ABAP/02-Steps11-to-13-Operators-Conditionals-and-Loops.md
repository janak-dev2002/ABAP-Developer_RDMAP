# Lesson 02: Operators, Conditional Statements & Loops

> **Covers Roadmap Steps 11, 12 & 13** `[Ref-1]`
> - **Step 11:** *Learn Operators (Arithmetic, Comparison, Logical)*
> - **Step 12:** *Learn Conditional Statements (`IF`, `CASE`)*
> - **Step 13:** *Learn Loops (`DO`, `WHILE`, `LOOP AT`)*
>
> **Sources Bound:** `[Ref-1]`, `[Ref-3]`, `[Ref-4]`, `[Ref-6]`, `[Ref-7]`, `[Ref-8]`, `[Ref-10]`

---

## 1. Plain-English Core Idea

Once your program holds data in variables and constants, **control flow** brings business rules to life—calculating discounts, checking credit limits, branching by document status, and iterating over records `[Ref-1]`, `[Ref-8]`.

Coming from Java or SQL, ABAP's operators and loops feel remarkably readable because ABAP uses **English words** (`AND`, `OR`, `NOT`, `DIV`, `MOD`, `IS INITIAL`) instead of cryptic punctuation (`&&`, `||`, `!`), and every block explicitly closes with `ENDIF.`, `ENDCASE.`, `ENDDO.`, `ENDWHILE.`, or `ENDLOOP.` instead of curly braces `{ }` `[Ref-7]`, `[Ref-8]`.

---

## 2. Step 11 Deep Dive: ABAP Operators

### 1. Arithmetic Operators `[Ref-1]`, `[Ref-6]`

> **Crucial Whitespace Rule `[Ref-6]`:** Always put **spaces** around arithmetic operators (`lv_a - lv_b`, NOT `lv_a-lv_b`!). Without spaces, `-` is parsed as the **Structure Component Selector** (meaning field `lv_b` inside structure `lv_a`)!

| Operator | Meaning | Example (`lv_x = 10`, `lv_y = 3`) | Result / Notes |
| :---: | :--- | :--- | :--- |
| **`+`**, **`-`**, **`*`** | Add, Subtract, Multiply | `lv_x * lv_y` | `30` `[Ref-1]`, `[Ref-6]` |
| **`/`** | Standard Division | `lv_x / lv_y` | Rounds to target type (`3` if assigned to `TYPE i`; `'3.33'` if `TYPE p DECIMALS 2`)! *(Dividing by `0` raises `CX_SY_ZERODIVIDE`)* `[Ref-6]`. |
| **`DIV`** | Integer Quotient | `lv_x DIV lv_y` | `3` (whole-number division without rounding up; unlike `/`, integer `10 / 6` rounds to `2`, whereas `10 DIV 6` is `1`!) `[Ref-6]`. |
| **`MOD`** | Remainder (Modulo) | `lv_x MOD lv_y` | `1` `[Ref-6]`. |
| **`**`** | Power / Exponent | `2 ** 3` | `8` `[Ref-6]`. |
| **`+=`**, **`-=`**, **`*=`**, **`/=`** | Calculation Assignment | `lv_total += lv_amount.` | Modern shorthand for `lv_total = lv_total + lv_amount.` `[Ref-4]`, `[Ref-6]`. |

### 2. Comparison Operators & Predicates `[Ref-1]`, `[Ref-4]`, `[Ref-7]`

Clean ABAP strongly recommends **symbolic operators** (`=`, `<>`, `<`, `>=`) over obsolete two-letter aliases (`EQ`, `NE`, `LT`, `GE`) that you may still spot in 1990s code `[Ref-4]`, `[Ref-7]`:

| Modern Symbol | Legacy Alias *(Read-Only)* | Meaning |
| :---: | :---: | :--- |
| **`=`** | `EQ` | Equal to *(works for both assignment and comparison depending on context!)* `[Ref-7]` |
| **`<>`** | `NE` | Not equal to `[Ref-1]`, `[Ref-7]` |
| **`<`** / **`>`** | `LT` / `GT` | Less than / Greater than `[Ref-1]`, `[Ref-7]` |
| **`<=`** / **`>=`** | `LE` / `GE` | Less than or equal / Greater than or equal `[Ref-1]`, `[Ref-7]` |

**High-Value ABAP Predicates & String Comparisons `[Ref-4]`, `[Ref-7]`:**
- **`lv_var IS INITIAL` / `IS NOT INITIAL`:** Cleanest way to check if any variable, structure, or internal table still holds its default empty value (`0`, `""`, `'00000000'`, or `0` rows) `[Ref-4]`, `[Ref-7]`.
- **`lv_val BETWEEN lv_low AND lv_high`:** Inclusive range check (`lv_val >= lv_low AND lv_val <= lv_high`) `[Ref-7]`.
- **Character Comparisons (`CS` / `CP`):** `lv_text CS 'SAP'` (*Contains String*, case-insensitive) and `lv_code CP 'INV-*'` (*Covers Pattern* with `*` and `+` wildcards) `[Ref-7]`.

### 3. Logical Operators & Clean Booleans `[Ref-1]`, `[Ref-4]`, `[Ref-7]`

- **`AND`**, **`OR`**, **`NOT`** combine or negate logical conditions (evaluated in precedence order: `NOT` → `AND` → `OR`; use parentheses `( ... )` whenever mixing `AND` and `OR`!) `[Ref-1]`, `[Ref-7]`.
- **How Booleans Work in ABAP (`abap_bool`) `[Ref-4]`, `[Ref-5]`, `[Ref-7]`:**
  Historically, ABAP had no native primitive `boolean` type; instead, SAP standardized on type **`abap_bool`** (`TYPE c LENGTH 1`) with built-in constants **`abap_true` (`'X'`)** and **`abap_false` (`' '`)**, plus **`xsdbool( <condition> )`** to convert a condition directly into an `abap_bool` value `[Ref-4]`, `[Ref-7]`:

```abap
" Clean ABAP Boolean Pattern:
DATA(lv_is_eligible) = xsdbool( lv_age >= 18 AND lv_status = gc_order_status-approved ).

IF lv_is_eligible = abap_true.
  " Process approved adult order
ENDIF.
```

---

## 3. Step 12 Deep Dive: Conditional Statements (`IF` & `CASE`)

```mermaid
flowchart TD
    Start(["Evaluate Business Rule"]) --> Q{"Multiple Complex Conditions or Single Variable Match?"}
    Q -->|"Ranges / Multiple Variables (e.g., age >= 18 AND credit_ok)"| IF["Use IF ... ELSEIF ... ELSE ... ENDIF."]
    Q -->|"Exact Values of ONE Variable (e.g., lv_status = 'A', 'I', 'P')"| CASE["Use CASE lv_status ... WHEN ... ENDCASE."]
```

### 1. `IF ... ELSEIF ... ELSE ... ENDIF.` `[Ref-1]`, `[Ref-8]`
Evaluates conditions top-to-bottom and executes **at most one** branch `[Ref-8]`:

```abap
IF lv_order_amount >= 10000 AND lv_vip_customer = abap_true.
  lv_discount_pct = 15.
ELSEIF lv_order_amount >= 5000.
  lv_discount_pct = 10.
ELSE.
  lv_discount_pct = 0.
ENDIF.
```

### 2. `CASE ... WHEN ... WHEN OTHERS ... ENDCASE.` `[Ref-1]`, `[Ref-8]`
Cleaner, faster to read, and less repetitive than chained `IF/ELSEIF` whenever inspecting a **single operand** against discrete constants `[Ref-4]`, `[Ref-8]`:

```abap
CASE lv_status.
  WHEN gc_status-active.
    lv_label = `Active`.

  WHEN gc_status-inactive OR gc_status-blocked.   " Multiple values in one WHEN!
    lv_label = `Unavailable`.

  WHEN OTHERS.                                    " Like Java's 'default:'
    lv_label = `Unknown`.
ENDCASE.
```
*(Note: Unlike C or Java `switch`, ABAP `CASE` **never falls through** to the next `WHEN`—no `break;` statement is needed! `[Ref-8]`)*

### Clean ABAP Conditional Rules `[Ref-4]`
- Prefer **positive conditions** (`IF is_valid = abap_true` over `IF is_invalid <> abap_true`) `[Ref-4]`.
- Keep nesting shallow (avoid `IF` inside `IF` inside `IF`—extract helper methods or guard clauses instead) `[Ref-4]`.

---

## 4. Step 13 Deep Dive: Loops (`DO`, `WHILE`, `LOOP AT`)

ABAP provides **three core loop statements** `[Ref-1]`, `[Ref-8]`:

### 1. `DO` — Unconditional / Fixed-Count Loop `[Ref-1]`, `[Ref-8]`
```abap
" Runs exactly 5 times (sy-index = 1, 2, 3, 4, 5)
DO 5 TIMES.
  " Classic output: WRITE: / sy-index.
  " Cloud output:   out->write( sy-index ).
ENDDO.
```
> **Infinite Loop Danger `[Ref-8]`:** Writing `DO.` *without* `n TIMES` creates an infinite loop unless an `EXIT.` statement is guaranteed to trigger inside it!

### 2. `WHILE` — Condition-Driven Loop `[Ref-1]`, `[Ref-8]`
Checks the condition **before** each pass (runs `0` times if initially false) `[Ref-8]`:
```abap
DATA(lv_remaining_stock) = 25.

WHILE lv_remaining_stock >= 10.
  lv_remaining_stock -= 10.
ENDWHILE.
" Result: lv_remaining_stock is now 5
```

### 3. `LOOP AT` — Internal Table Iteration (Your Daily Workhorse!) `[Ref-1]`, `[Ref-10]`
Iterates row-by-row over an in-memory **Internal Table** (deep-dived in Lessons 03 & 04) `[Ref-1]`, `[Ref-10]`:
```abap
LOOP AT lt_numbers INTO DATA(lv_number).
  " Classic: WRITE: / lv_number.
  " Cloud:   out->write( lv_number ).
ENDLOOP.
```

### 4. Loop Control Keywords (`CONTINUE`, `CHECK`, `EXIT`) `[Ref-4]`, `[Ref-8]`

| Statement | Exact Behavior Inside Any Loop (`DO`, `WHILE`, `LOOP AT`) | Clean ABAP Guidance `[Ref-4]` |
| :--- | :--- | :--- |
| **`CONTINUE.`** | Skips the rest of the **current** loop pass and jumps immediately to the **next** iteration `[Ref-8]`. | Clear and explicit (`IF ... CONTINUE. ENDIF.`). |
| **`CHECK <cond>.`** | Proceeds only if `<cond>` is true; if false, acts like `CONTINUE` inside a loop *(WARNING: outside a loop, `CHECK` exits the entire method!)* `[Ref-4]`, `[Ref-8]`. | **Avoid `CHECK` outside loops**; Clean ABAP prefers explicit `IF ... CONTINUE` or `IF ... RETURN` so readers never confuse loop-skip vs. method-exit `[Ref-4]`. |
| **`EXIT.`** | Terminates the **entire loop** immediately (like `break;` in Java) and continues after `ENDDO`/`ENDWHILE`/`ENDLOOP` *(WARNING: outside a loop, `EXIT` leaves the current method/program!)* `[Ref-4]`, `[Ref-8]`. | Use `EXIT` only to leave loops; use `RETURN` to leave methods `[Ref-4]`. |

---

## 5. Critical Enterprise Trap: `sy-index` vs. `sy-tabix`

One of the most famous ABAP interview and production-bug traps is confusing **`sy-index`** and **`sy-tabix`** inside loops `[Ref-8]`, `[Ref-10]`:

| Built-In System Field | Updated By | NOT Updated By! | Exact Meaning |
| :--- | :--- | :--- | :--- |
| **`sy-index`** | **`DO`** and **`WHILE`** loops (`1, 2, 3...`) | **`LOOP AT`** *(stays `0` or keeps outer `DO`'s value!)* | Loop pass counter for `DO` / `WHILE` `[Ref-8]`. |
| **`sy-tabix`** | **`LOOP AT`** and **`READ TABLE`** | **`DO`** and **`WHILE`** | Current row index of an index-based Internal Table `[Ref-8]`, `[Ref-10]`. |
| **`sy-subrc`** | `LOOP AT`, `READ TABLE`, `FIND`, `SELECT`, etc. | `DO`, arithmetic | Return code: **`0` = Success** (at least 1 row processed/found); **`4` = Not found / 0 rows matched** `[Ref-8]`, `[Ref-10]`. |

---

## 6. Key Takeaways & Verified References

1. **Always pad arithmetic `-` with spaces** (`a - b`), prefer `DIV`/`MOD` when you explicitly want integer quotient/remainder, and use symbolic comparisons (`=`, `<>`, `>=`) + `IS INITIAL` `[Ref-4]`, `[Ref-6]`, `[Ref-7]`.
2. **Use `abap_bool` (`abap_true` / `abap_false`) and `xsdbool(...)`** for crisp boolean logic `[Ref-4]`, `[Ref-7]`.
3. **Remember no fall-through in `CASE`**, and never mix up **`sy-index`** (`DO`/`WHILE`) with **`sy-tabix`** (`LOOP AT`) `[Ref-8]`, `[Ref-10]`.

### References Used in This Lesson
- **`[Ref-1]`** DotCube Technologies — *How to Become an ABAP Developer in 2027 (Steps 11–13)*: https://www.dotcubetechnologies.com/blogs/how-to-become-abap-developer-2027?hl=en-IN
- **`[Ref-3]`** SAP Help Portal — *ABAP Keyword Documentation*: https://help.sap.com/docs/abap-keyword-documentation
- **`[Ref-4]`** SAP Official GitHub — *Clean ABAP Styleguide (Booleans, Conditions, Loops)*: https://github.com/SAP/styleguides/blob/main/clean-abap/CleanABAP.md
- **`[Ref-6]`** SAP Samples GitHub — *ABAP Cheat Sheet: Numeric Operations in ABAP (`29_Numeric_Operations.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/29_Numeric_Operations.md
- **`[Ref-7]`** SAP Samples GitHub — *ABAP Cheat Sheet: Logical Expressions and Functions (`37_Logical_Expressions_and_Functions.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/37_Logical_Expressions_and_Functions.md
- **`[Ref-8]`** SAP Samples GitHub — *ABAP Cheat Sheet: Program Flow Logic (`13_Program_Flow_Logic.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/13_Program_Flow_Logic.md
- **`[Ref-10]`** SAP Samples GitHub — *ABAP Cheat Sheet: Internal Tables (`01_Internal_Tables.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/01_Internal_Tables.md

---

**Previous:** [← 01-Steps7-to-10-Program-Structure-Variables-Types-Constants.md](./01-Steps7-to-10-Program-Structure-Variables-Types-Constants.md) | **Next Up:** [03-Steps14-16-17-Structures-Work-Areas-and-Internal-Tables.md →](./03-Steps14-16-17-Structures-Work-Areas-and-Internal-Tables.md)
