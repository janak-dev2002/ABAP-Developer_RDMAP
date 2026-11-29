# Lesson 06: String Processing, Dates, Timestamps & Time Zones

> **Covers Roadmap Steps 34 & 35** `[Ref-1]`
> - **Step 34:** *Learn String Processing (Concatenation, Templates, Searching, Replacing, Splitting)*
> - **Step 35:** *Learn Date and Time Handling (SAP Date/Time Formats, Date Arithmetic, Timestamps, Time Zones)*
>
> **Sources Bound:** `[Ref-1]`, `[Ref-3]`, `[Ref-4]`, `[Ref-13]`, `[Ref-14]`

---

## 1. Plain-English Core Idea

Enterprise ERP software revolves around two everyday realities `[Ref-1]`:
1. **Human & API Text (`Step 34`):** Formatting invoice descriptions, parsing CSV/EDI strings, stripping leading zeros from SAP document numbers, and generating localized user messages `[Ref-1]`, `[Ref-13]`.
2. **Calendar & Global Clock Rules (`Step 35`):** Calculating net-30 payment due dates, computing employee tenure, and recording exact UTC audit timestamps when a warehouse in Colombo ships an order approved in Frankfurt and billed in New York `[Ref-1]`, `[Ref-14]`.

---

## 2. Step 34 Deep Dive: String Processing in ABAP

### 1. Fixed Text (`TYPE c`) vs. Dynamic String (`TYPE string`) `[Ref-13]`
Before manipulating text, remember one crucial memory difference `[Ref-13]`:
- **`TYPE c LENGTH 10`:** Always padded with trailing spaces to 10 characters; assigning `'Hello'` stores `'Hello     '`, and standard `CONCATENATE` ignores trailing spaces on `TYPE c`!
- **`TYPE string` (Backticks `` `...` `` or Templates `|...|`):** Variable-length; preserves intentional trailing spaces and grows dynamically `[Ref-13]`.

### 2. String Templates (`|...|`) — Your #1 Modern Formatting Tool `[Ref-1]`, `[Ref-4]`, `[Ref-13]`

Enclosed in pipe symbols `|...|`, **String Templates** embed variables, expressions, and method calls directly inside `{ ... }` (like JavaScript `` `${x}` `` or Python `f"{x}"`—plus built-in SAP enterprise formatters!) `[Ref-1]`, `[Ref-13]`:

```abap
DATA(lv_name)    = `Amaya Silva`.
DATA lv_doc_num  TYPE n LENGTH 8 VALUE '4501'.   " Stored as '00004501' (complete length required for TYPE n)
DATA(lv_due)     = CONV d( '20271215' ).
DATA(lv_amount)  = CONV decfloat34( '12500.50' ).

" 1. Basic Roadmap Example:
DATA(lv_msg) = |Customer { lv_name } created successfully|.

" 2. Enterprise Formatting Options inside String Templates:
DATA(lv_invoice_line) =
  |Doc: { lv_doc_num ALPHA = OUT } \| Due: { lv_due DATE = ISO } \| Total: { lv_amount NUMBER = USER }|.
" Result: "Doc: 4501 | Due: 2027-12-15 | Total: 12,500.50" (formatted per user settings!)
```
*(Notice `\|` escapes a literal pipe character inside a template, and `ALPHA = OUT` cleanly strips leading zeros without calling legacy conversion function modules! `[Ref-13]`)*

### 3. Concatenation, Splitting, Searching & Replacing `[Ref-1]`, `[Ref-13]`

ABAP gives you **both** statement-based syntax (seen everywhere in existing code) and modern **built-in string functions / operators** `[Ref-13]`:

```abap
" --- A. CONCATENATION (&& and &&= vs. CONCATENATE) ---
DATA(lv_full_title) = `SAP` && ` ` && `S/4HANA`.     " 'SAP S/4HANA'
lv_full_title &&= ` Cloud`.                          " 'SAP S/4HANA Cloud'

" Joining an Internal Table of strings with a delimiter:
TYPES tt_parts TYPE STANDARD TABLE OF string WITH EMPTY KEY.
DATA(lt_tags) = VALUE tt_parts( ( `CDS` ) ( `RAP` ) ( `CleanCore` ) ).
CONCATENATE LINES OF lt_tags INTO DATA(lv_csv) SEPARATED BY `, `.
" lv_csv = 'CDS, RAP, CleanCore'

" --- B. SPLITTING (SPLIT ... AT ... INTO TABLE) ---
SPLIT lv_csv AT `, ` INTO TABLE DATA(lt_parsed_tags).
" lt_parsed_tags now has 3 rows: 'CDS', 'RAP', 'CleanCore'

" --- C. SEARCHING (Built-in predicates & FIND) ---
IF contains( val = lv_csv sub = `RAP` ).             " Case-sensitive check (use case = abap_false to ignore case)
  FIND FIRST OCCURRENCE OF `RAP` IN lv_csv MATCH OFFSET DATA(lv_pos).
  " lv_pos = 5 (0-based character offset; sy-subrc = 0)
ENDIF.

" --- D. REPLACING (Built-in replace( ) & REPLACE statement) ---
DATA(lv_updated) = replace( val = lv_csv sub = `CleanCore` with = `ABAP Cloud` occ = 0 ).
" occ = 0 replaces ALL occurrences! (occ = 1 replaces first only)
" Statement equivalent that mutates in place:
REPLACE ALL OCCURRENCES OF `, ` IN lv_updated WITH ` | `.

" --- E. HANDY DAILY HELPERS (strlen, to_upper, condense) ---
DATA(lv_len)   = strlen( lv_updated ).               " Character count
DATA(lv_upper) = to_upper( lv_updated ).             " Uppercase conversion
DATA(lv_clean) = condense( `   Extra    Spaces   ` ). " 'Extra Spaces' (trims & collapses whitespace)
```

---

## 3. Step 35 Deep Dive: Date, Time, Timestamps & Time Zones

> **Roadmap Golden Rule `[Ref-1]`:** *"Never assume all enterprise systems operate in one time zone."*

### Visual Architecture: Local Calendar Fields vs. Global UTC Timestamps `[Ref-14]`

```mermaid
flowchart LR
    UTC["Global Event Moment: utclong (Exact UTC to 100ns)"]
    UTC -->|"CONVERT UTCLONG ... TIME ZONE 'CET'"| DE["Frankfurt User: Date (d) + Time (t)"]
    UTC -->|"CONVERT UTCLONG ... TIME ZONE 'INDIA'"| LK["South Asia User: Date (d) + Time (t)"]
    UTC -->|"CONVERT UTCLONG ... TIME ZONE 'EST'"| US["New York User: Date (d) + Time (t)"]
```

### 1. SAP Date (`TYPE d`) & Time (`TYPE t`) Formats `[Ref-1]`, `[Ref-14]`

| Type | Internal Format | Initial Value | Getting Current Value (Classic) | Getting Current Value (ABAP Cloud `[Ref-14]`) |
| :---: | :--- | :---: | :--- | :--- |
| **`d`** | `YYYYMMDD` (8 chars, e.g., `'20271129'`) | `'00000000'` | `sy-datum` (server) / `sy-datlo` (user) | **`cl_abap_context_info=>get_system_date( )`** *(UTC)* or XCO user date |
| **`t`** | `HHMMSS` (6 chars, 24-hr, e.g., `'143000'`) | `'000000'` | `sy-uzeit` (server) / `sy-timlo` (user) | **`cl_abap_context_info=>get_system_time( )`** *(UTC)* or XCO user time |

> **Important ABAP Cloud Rule `[Ref-14]`:** In **ABAP for Cloud Development**, direct use of `sy-datum`, `sy-uzeit`, `sy-datlo`, and `sy-timlo` is forbidden because cloud servers run on UTC infrastructure independent of tenant users. Always use `cl_abap_context_info` (or `xco_cp=>sy`) in ABAP Cloud `[Ref-14]`!

### 2. Calendar Date Arithmetic (Built Right Into `TYPE d`!) `[Ref-1]`, `[Ref-14]`

One of ABAP's coolest superpowers is that whenever you perform math on a valid **`TYPE d`** variable, the ABAP runtime automatically converts `YYYYMMDD` into **"days since 0001-01-01"**, handles 28/29/30/31-day months and leap years, and converts the result back to `YYYYMMDD` `[Ref-14]`:

```abap
DATA(lv_invoice_date) = CONV d( '20280215' ).   " 2028 is a leap year!

" 1. Add 30 calendar days cleanly across February -> March:
DATA(lv_due_date) = lv_invoice_date.
lv_due_date += 30.                              " Result: '20280316' (TYPE d)

" 2. Days between two dates:
DATA(lv_hire_date) = CONV d( '20250601' ).
DATA(lv_today)     = cl_abap_context_info=>get_system_date( ).
DATA(lv_days_employed) = lv_today - lv_hire_date.   " Integer number of days!

" 3. Extracting Year / Month / Day cleanly (Substring or Offset+Length):
DATA(lv_year)  = lv_invoice_date+0(4).          " '2028' (or substring( val = lv_invoice_date off = 0 len = 4 ))
DATA(lv_month) = lv_invoice_date+4(2).          " '02'
DATA(lv_day)   = lv_invoice_date+6(2).          " '15'
```

> **Date Validity Trap (`'20270231'`) `[Ref-14]`:** Because `TYPE d` is stored as 8 characters, assigning `'20270231'` directly with `=` does NOT throw an immediate error—until math converts it to `0` (`'00000000'`)! Validate untrusted external dates with **`EXACT d( lv_input )`** inside a `TRY ... CATCH cx_sy_conversion_no_date` block `[Ref-14]`.

### 3. UTC Timestamps (`utclong`) & Time Zone Conversions `[Ref-1]`, `[Ref-14]`

A separate `Date` + `Time` pair without a time zone is **ambiguous** in global systems `[Ref-1]`. For audit logs (`Created At`, `Changed At`), event ordering, and SLA timers, use SAP's modern built-in 8-byte UTC timestamp type **`utclong`** (accurate to 100 nanoseconds; legacy tables also use packed-number DDIC types `TIMESTAMP` / `TIMESTAMPL` with `GET TIME STAMP FIELD ...`) `[Ref-14]`:

```abap
" 1. Capture exact current UTC moment:
DATA(lv_now_utc) = utclong_current( ).

" 2. Add or subtract time (use negative numbers to subtract!):
DATA(lv_sla_deadline) = utclong_add(
  val     = lv_now_utc
  days    = 2
  hours   = 4
  minutes = -30
).

" 3. Exact elapsed seconds between two UTC timestamps (returns decfloat34):
DATA(lv_elapsed_sec) = utclong_diff(
  high = lv_sla_deadline
  low  = lv_now_utc
).

" 4. Convert UTC Timestamp -> User's Local Date & Time safely!
TRY.
    DATA(lv_user_tz) = cl_abap_context_info=>get_user_time_zone( ).

    CONVERT UTCLONG lv_now_utc
      INTO DATE DATA(lv_local_date)
           TIME DATA(lv_local_time)
      TIME ZONE lv_user_tz.
  CATCH cx_abap_context_info_error cx_sy_conversion_no_date_time.
    " Fallback to UTC if user timezone is unconfigured or invalid
ENDTRY.
```

---

## 4. Key Takeaways & Verified References

1. **Prefer `TYPE string` & String Templates (`|...|`)** for all modern text formatting—including `ALPHA = OUT` and `DATE = ISO` `[Ref-1]`, `[Ref-4]`, `[Ref-13]`.
2. **Use `&&`, `SPLIT`, `contains( )`, `replace( )`, and `condense( )`** for crisp text parsing `[Ref-13]`.
3. **Separate Calendar Dates (`TYPE d`) from Exact Moments (`utclong`):** Use `TYPE d` for calendar dates (birthdays, fiscal periods), **`utclong`** (`utclong_current`, `utclong_add`, `utclong_diff`) for exact audit timestamps, and **`CONVERT UTCLONG ... TIME ZONE`** whenever presenting moments to regional users `[Ref-1]`, `[Ref-14]`.

### References Used in This Lesson
- **`[Ref-1]`** DotCube Technologies — *How to Become an ABAP Developer in 2027 (Steps 34 & 35)*: https://www.dotcubetechnologies.com/blogs/how-to-become-abap-developer-2027?hl=en-IN
- **`[Ref-3]`** SAP Help Portal — *ABAP Keyword Documentation*: https://help.sap.com/docs/abap-keyword-documentation
- **`[Ref-4]`** SAP Official GitHub — *Clean ABAP Styleguide (Strings)*: https://github.com/SAP/styleguides/blob/main/clean-abap/CleanABAP.md
- **`[Ref-13]`** SAP Samples GitHub — *ABAP Cheat Sheet: String Processing (`07_String_Processing.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/07_String_Processing.md
- **`[Ref-14]`** SAP Samples GitHub — *ABAP Cheat Sheet: Date, Time, and Time Stamp (`23_Date_and_Time.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/23_Date_and_Time.md

---

**Previous:** [← 05-Steps32-and-33-Modern-ABAP-and-Constructor-Expressions.md](./05-Steps32-and-33-Modern-ABAP-and-Constructor-Expressions.md) | **Next Up:** [07-Cat2-Capstone-Project1-Cheat-Sheet-and-Quiz.md →](./07-Cat2-Capstone-Project1-Cheat-Sheet-and-Quiz.md)
