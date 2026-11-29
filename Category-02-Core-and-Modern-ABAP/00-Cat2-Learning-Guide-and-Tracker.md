# Category 2: Core & Modern ABAP Language — Learning Guide & Tracker

> **Roadmap Phase:** Category 2 of 10 (`Steps 7–18` & `Steps 32–35` — 16 Steps of 90) `[Ref-1]`
> **Estimated Study Time:** ~10–15 Hours (for developers who already know Java/Python/SQL) or 3–5 Weeks (for coding beginners building every snippet hands-on) `[Ref-1]`
> **Goal:** Master both **Classic Enterprise ABAP** (so you can read and maintain any existing SAP codebase) and **Modern 2027 Clean / Cloud ABAP** (inline declarations, internal tables, field symbols, constructor expressions, string templates, and timezone-safe timestamps) before touching database tables in Category 3.

---

## 1. Your Sequential Learning Flow

Work through these 7 focused lessons in numerical order:

```mermaid
flowchart TD
    G0["00 (You Are Here): Category 2 Learning Guide & Tracker"] --> G1
    G1["01: Steps 7–10 — First Program, Variables, Elementary/DDIC Types & Constants"] --> G2
    G2["02: Steps 11–13 — Operators, Conditionals & Loops"] --> G3
    G3["03: Steps 14, 16, 17 — Structures, Work Areas & Internal Table Operations"] --> G4
    G4["04: Steps 15 & 18 — Table Types (Standard/Sorted/Hashed) & Field Symbols"] --> G5
    G5["05: Steps 32 & 33 — Modern ABAP Syntax & Constructor Expressions"] --> G6
    G6["06: Steps 34 & 35 — String Processing, Dates, Timestamps & Time Zones"] --> G7
    G7["07: Portfolio Project 1 (Employee Report), Cheat Sheet & 20-Q Quiz"]
```

| Order | Study Document | Roadmap Steps Covered | Core Outcome |
| :---: | :--- | :---: | :--- |
| **01** | [01-Steps7-to-10-Program-Structure-Variables-Types-Constants.md](./01-Steps7-to-10-Program-Structure-Variables-Types-Constants.md) | **Steps 7, 8, 9, 10** | Write your first Classic (`SE38`) & Cloud (`ADT`) ABAP programs, master `DATA` vs. `DATA(...)`, all 9 elementary types (`C`, `N`, `I`, `P`, `F`, `D`, `T`, `STRING`, `XSTRING`), DDIC types, and `CONSTANTS`. |
| **02** | [02-Steps11-to-13-Operators-Conditionals-and-Loops.md](./02-Steps11-to-13-Operators-Conditionals-and-Loops.md) | **Steps 11, 12, 13** | Use arithmetic, comparison, and logical operators cleanly; write `IF`/`CASE` branches and `DO`/`WHILE`/`LOOP AT` loops; avoid `sy-index` vs. `sy-tabix` bugs. |
| **03** | [03-Steps14-16-17-Structures-Work-Areas-and-Internal-Tables.md](./03-Steps14-16-17-Structures-Work-Areas-and-Internal-Tables.md) | **Steps 14, 16, 17** | Model multi-field business records with **Structures**, understand **Work Areas**, and perform core **Internal Table** CRUD (`APPEND`, `INSERT`, `READ`, `LOOP AT`, `MODIFY`, `DELETE`). |
| **04** | [04-Steps15-and-18-Table-Types-Performance-and-Field-Symbols.md](./04-Steps15-and-18-Table-Types-Performance-and-Field-Symbols.md) | **Steps 15 & 18** | Choose between `Standard` (`O(n)`), `Sorted` (`O(log n)`), and `Hashed` (`O(1)`) tables for performance, and modify rows in-place at pointer speed using **Field Symbols (`<fs>`)**. |
| **05** | [05-Steps32-and-33-Modern-ABAP-and-Constructor-Expressions.md](./05-Steps32-and-33-Modern-ABAP-and-Constructor-Expressions.md) | **Steps 32 & 33** | Replace verbose 2005 boilerplate with modern constructor expressions (`VALUE`, `NEW`, `CONV`, `CAST`, `CORRESPONDING`, `COND`, `SWITCH`, `FOR`, `REDUCE`, `FILTER`) while keeping Clean ABAP readability. |
| **06** | [06-Steps34-and-35-Strings-Dates-Timestamps-and-Timezones.md](./06-Steps34-and-35-Strings-Dates-Timestamps-and-Timezones.md) | **Steps 34 & 35** | Process enterprise text with **String Templates** (`\|...\|`) & string functions, perform calendar date math, and handle UTC timestamps (`utclong`) across global time zones. |
| **07** | [07-Cat2-Capstone-Project1-Cheat-Sheet-and-Quiz.md](./07-Cat2-Capstone-Project1-Cheat-Sheet-and-Quiz.md) | **Project 1 + Review** | Build **Portfolio Project 1 (*Employee Management Report*)** end-to-end in both Classic & Cloud ABAP, review the 5-minute Cheat Sheet, and pass the 20-Question Checkpoint Quiz. |

> **Why Lesson 03 pairs `Steps 14, 16, 17` before Lesson 04 (`Steps 15 & 18`):** Step 14 introduces Internal Tables using simple integers (`TABLE OF i`), while real SAP tables hold multi-column rows (**Structures**, Step 16) processed via **Work Areas** (Step 17) or **Field Symbols** (Step 18). Learning Structures and Work Areas right alongside Internal Tables lets Lesson 04 focus 100% on real multi-column table performance (`Standard` vs. `Sorted` vs. `Hashed`) and zero-copy Field Symbols!

---

## 2. Dual-Environment Legend: Classic (`SE38`) vs. Modern Cloud (`ADT`)

Enterprise SAP landscapes contain decades of existing Standard ABAP alongside modern S/4HANA and SAP BTP ABAP Cloud code `[Ref-1]`, `[Ref-2]`. Throughout Category 2, we teach **both** so you can run every example regardless of which SAP environment you have access to:

| Environment | How You Create & Run Practice Code | Console Output Statement | Language Scope |
| :--- | :--- | :--- | :--- |
| **Classic Standard ABAP** (`SAP GUI` → `SE38` / `SE80` or `ADT`) | Executable Report (`REPORT z_demo.`) → Press **`F8`** | `WRITE: / lv_text.` `[Ref-1]`, `[Ref-15]` | Unrestricted Standard ABAP |
| **Modern ABAP Cloud** (`Eclipse ADT` on S/4HANA Cloud or SAP BTP ABAP Trial) | Global Class implementing `if_oo_adt_classrun` → Press **`F9`** | `out->write( lv_text ).` `[Ref-2]`, `[Ref-5]` | Restricted Cloud-Ready ABAP (`ABAP for Cloud Development`) |

> **95% of Core Logic Is Identical!** Variables, `IF`/`CASE`, `LOOP AT`, Structures, `Standard`/`Sorted`/`Hashed` Internal Tables, Field Symbols, Constructor Expressions (`VALUE`, `COND`, `REDUCE`), String Templates, and `utclong` timestamps work in **both** Classic and ABAP Cloud! Whenever a statement is Classic-only (like `WRITE` or `sy-datum`), we explicitly flag its ABAP Cloud equivalent (`out->write( )` or `cl_abap_context_info`) `[Ref-3]`, `[Ref-5]`, `[Ref-14]`.

---

## 3. Granular Syllabus Checklist (Strictly Bound to Blog Steps 7–18 & 32–35)

Check off each item as you complete the corresponding study file `[Ref-1]`:

- [ ] **Step 7: Write Your First ABAP Program** (`01-Steps7-to-10-...md`)
  - [ ] Classic `REPORT z_first_program.` + `WRITE` & Cloud `if_oo_adt_classrun` + `out->write( )`
  - [ ] 4-part structure: `Program → Declarations → Processing Logic → Output`
- [ ] **Step 8: Learn ABAP Variables** (`01-Steps7-to-10-...md`)
  - [ ] Traditional `DATA lv_name TYPE string.` vs. inline `DATA(lv_name) = 'Alex'.` & `FINAL(...)`
- [ ] **Step 9: Learn ABAP Data Types** (`01-Steps7-to-10-...md`)
  - [ ] All 9 core types: `C`, `N`, `I`, `P`, `F`, `D`, `T`, `STRING`, `XSTRING`
  - [ ] Local `TYPES` vs. centralized **SAP Dictionary (DDIC)** types
- [ ] **Step 10: Learn Constants** (`01-Steps7-to-10-...md`)
  - [ ] `CONSTANTS`, structured constants, and `ENUM` vs. magic values
- [ ] **Step 11: Learn Operators** (`02-Steps11-to-13-...md`)
  - [ ] Arithmetic (`+`, `-`, `*`, `/`, `DIV`, `MOD`), Comparison (`=`, `<>`, `<`, `>`, `<=`, `>=`), Logical (`AND`, `OR`, `NOT`)
- [ ] **Step 12: Learn Conditional Statements** (`02-Steps11-to-13-...md`)
  - [ ] `IF / ELSEIF / ELSE / ENDIF` and `CASE / WHEN / WHEN OTHERS / ENDCASE`
- [ ] **Step 13: Learn Loops** (`02-Steps11-to-13-...md`)
  - [ ] `DO`, `WHILE`, `LOOP AT`, loop exits (`CONTINUE`, `CHECK`, `EXIT`), `sy-index` vs. `sy-tabix`
- [ ] **Step 14: Master Internal Tables** (`03-Steps14-16-17-...md`)
  - [ ] `Database → Internal Table → ABAP Processing` mental model & core CRUD operations
- [ ] **Step 16: Learn Structures** (`03-Steps14-16-17-...md`)
  - [ ] Grouping related fields (`Employee: ID, Name, Department, Salary`) & component access (`-`)
- [ ] **Step 17: Learn Work Areas** (`03-Steps14-16-17-...md`)
  - [ ] `Internal Table → Work Area → Process Record` & maintaining legacy work-area code
- [ ] **Step 15: Understand Internal Table Types** (`04-Steps15-and-18-...md`)
  - [ ] `Standard Tables` vs. `Sorted Tables` vs. `Hashed Tables` & performance impact
- [ ] **Step 18: Learn Field Symbols** (`04-Steps15-and-18-...md`)
  - [ ] `FIELD-SYMBOL(<...>)` reference-like in-place access for fast internal table updates
- [ ] **Step 32: Learn Modern ABAP Syntax** (`05-Steps32-and-33-...md`)
  - [ ] `DATA(...)`, `VALUE`, `NEW`, `CONV`, `CAST`, `CORRESPONDING`, `COND`, `SWITCH`, `REDUCE`, `FILTER`, `FOR`
- [ ] **Step 33: Learn ABAP Expressions** (`05-Steps32-and-33-...md`)
  - [ ] Expression-oriented ABAP & Clean ABAP readability rules
- [ ] **Step 34: Learn String Processing** (`06-Steps34-and-35-...md`)
  - [ ] Concatenation, String Templates (`|...|`), Searching, Replacing, Splitting
- [ ] **Step 35: Learn Date and Time Handling** (`06-Steps34-and-35-...md`)
  - [ ] SAP date (`D`) & time (`T`) formats, date arithmetic, UTC timestamps (`utclong`), and Time Zones
- [ ] **Category 2 Capstone & Mastery Gate** (`07-Cat2-Capstone-Project1-Cheat-Sheet-and-Quiz.md`)
  - [ ] Complete **Portfolio Project 1: Employee Management Report**
  - [ ] Score at least **17 / 20** on the Category 2 Checkpoint Quiz without peeking at the answers.

---

## 4. Master Verified Reference Registry

Every technical rule, syntax example, and performance note across Category 2 is strictly bound to these 15 verified primary and official SAP sources (zero unverified claims):

| Cite ID | Title | Publisher | Verified URL |
| :---: | :--- | :--- | :--- |
| **`[Ref-1]`** | *How to Become an ABAP Developer in 2027: Complete Roadmap (Steps 7–18, 32–35, Project 1)* | DotCube Technologies | https://www.dotcubetechnologies.com/blogs/how-to-become-abap-developer-2027?hl=en-IN |
| **`[Ref-2]`** | *Acquiring Core ABAP Skills (Learning Journey)* | SAP Learning | https://learning.sap.com/learning-journeys/acquire-core-abap-skills |
| **`[Ref-3]`** | *ABAP Keyword Documentation* | SAP Help Portal | https://help.sap.com/docs/abap-keyword-documentation |
| **`[Ref-4]`** | *Clean ABAP Official Styleguide* | SAP Official GitHub | https://github.com/SAP/styleguides/blob/main/clean-abap/CleanABAP.md |
| **`[Ref-5]`** | *ABAP Cheat Sheet: Data Types and Data Objects* | SAP Samples GitHub | https://github.com/SAP-samples/abap-cheat-sheets/blob/main/16_Data_Types_and_Objects.md |
| **`[Ref-6]`** | *ABAP Cheat Sheet: Numeric Operations in ABAP* | SAP Samples GitHub | https://github.com/SAP-samples/abap-cheat-sheets/blob/main/29_Numeric_Operations.md |
| **`[Ref-7]`** | *ABAP Cheat Sheet: Logical Expressions and Functions* | SAP Samples GitHub | https://github.com/SAP-samples/abap-cheat-sheets/blob/main/37_Logical_Expressions_and_Functions.md |
| **`[Ref-8]`** | *ABAP Cheat Sheet: Program Flow Logic* | SAP Samples GitHub | https://github.com/SAP-samples/abap-cheat-sheets/blob/main/13_Program_Flow_Logic.md |
| **`[Ref-9]`** | *ABAP Cheat Sheet: Structures* | SAP Samples GitHub | https://github.com/SAP-samples/abap-cheat-sheets/blob/main/02_Structures.md |
| **`[Ref-10]`** | *ABAP Cheat Sheet: Internal Tables* | SAP Samples GitHub | https://github.com/SAP-samples/abap-cheat-sheets/blob/main/01_Internal_Tables.md |
| **`[Ref-11]`** | *ABAP Cheat Sheet: Dynamic Programming (Field Symbols & Data References)* | SAP Samples GitHub | https://github.com/SAP-samples/abap-cheat-sheets/blob/main/06_Dynamic_Programming.md |
| **`[Ref-12]`** | *ABAP Cheat Sheet: Constructor Expressions* | SAP Samples GitHub | https://github.com/SAP-samples/abap-cheat-sheets/blob/main/05_Constructor_Expressions.md |
| **`[Ref-13]`** | *ABAP Cheat Sheet: String Processing* | SAP Samples GitHub | https://github.com/SAP-samples/abap-cheat-sheets/blob/main/07_String_Processing.md |
| **`[Ref-14]`** | *ABAP Cheat Sheet: Date, Time, and Time Stamp* | SAP Samples GitHub | https://github.com/SAP-samples/abap-cheat-sheets/blob/main/23_Date_and_Time.md |
| **`[Ref-15]`** | *ABAP Cheat Sheet: Selection Screens and Classic Lists* | SAP Samples GitHub | https://github.com/SAP-samples/abap-cheat-sheets/blob/main/20_Selection_Screens_Lists.md |

---

**Previous Category:** [← Category 1 Foundations](../Category-01-Foundations/00-Cat1-Learning-Guide-and-Tracker.md) | **Next Up:** [01-Steps7-to-10-Program-Structure-Variables-Types-Constants.md →](./01-Steps7-to-10-Program-Structure-Variables-Types-Constants.md)
