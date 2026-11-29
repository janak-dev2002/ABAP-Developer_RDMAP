# Lesson 04: Internal Table Types (`Standard`, `Sorted`, `Hashed`) & Field Symbols

> **Covers Roadmap Steps 15 & 18** `[Ref-1]`
> - **Step 15:** *Understand Internal Table Types (`Standard`, `Sorted`, `Hashed`)*
> - **Step 18:** *Learn Field Symbols (`FIELD-SYMBOL(<...>)`)*
>
> **Sources Bound:** `[Ref-1]`, `[Ref-3]`, `[Ref-4]`, `[Ref-10]`, `[Ref-11]`

---

## 1. Plain-English Core Idea

As the 2027 roadmap warns: *"A program can produce correct results and still be unusable if it takes several minutes to execute"* `[Ref-1]`.

In enterprise SAP systems, an internal table doesn't hold 5 test rows—it often holds **50,000 Sales Order items** or **200,000 Accounting entries**. Two decisions determine whether your ABAP logic finishes in **15 milliseconds** or **8 minutes** `[Ref-1]`, `[Ref-10]`, `[Ref-11]`:
1. **Choosing the right Internal Table Type (`Step 15`):** Picking `Standard` vs. `Sorted` vs. `Hashed` is identical to choosing `ArrayList` vs. `TreeMap` vs. `HashMap` in Java `[Ref-1]`, `[Ref-10]`.
2. **Avoiding unnecessary row copying (`Step 18`):** Using **Field Symbols (`<fs>`)** gives you direct, zero-copy reference-like access to internal table rows in RAM `[Ref-1]`, `[Ref-11]`.

---

## 2. Step 15 Deep Dive: `Standard` vs. `Sorted` vs. `Hashed` Tables

### Complete Comparison Matrix `[Ref-1]`, `[Ref-4]`, `[Ref-10]`

| Feature | `STANDARD TABLE` | `SORTED TABLE` | `HASHED TABLE` |
| :--- | :--- | :--- | :--- |
| **Java Mental Model** | `ArrayList<T>` | Sorted list / `TreeSet` / `TreeMap` | `HashMap<K, V>` / `HashSet<T>` |
| **Primary Index (`1, 2, 3...`)?** | **Yes** (Index table) `[Ref-10]` | **Yes** (Index table) `[Ref-10]` | **No** (Pure key access only!) `[Ref-10]` |
| **Key Uniqueness** | `NON-UNIQUE` (or `EMPTY KEY`) `[Ref-10]` | `UNIQUE` or `NON-UNIQUE` `[Ref-10]` | **Must be `UNIQUE`** `[Ref-10]` |
| **Key Lookup Speed (Big-O)** | **`O(n)` Linear Scan** *(slow on large tables unless manually sorted + `BINARY SEARCH`)* `[Ref-10]` | **`O(log n)` Binary Search** *(automatic!)* `[Ref-10]` | **`O(1)` Constant Time** *(instant hash calculation whether 100 or 1,000,000 rows!)* `[Ref-10]` |
| **Partial Key `LOOP AT ... WHERE`?** | Full table scan `O(n)` | **Fast range scan** when filtering left-aligned key fields! `[Ref-10]` | Full scan *(unless full unique key is given)* `[Ref-10]` |
| **Can You `SORT` It Later?** | Yes (`SORT lt_std BY ...`) `[Ref-10]` | No (already kept sorted automatically on every `INSERT`!) `[Ref-10]` | Only into a separate target or classic sort instability—avoid; order is undefined `[Ref-10]`. |

### Exact Declarations for All Three Table Types `[Ref-10]`

```abap
TYPES:
  BEGIN OF ty_material,
    mat_id   TYPE n LENGTH 8,
    category TYPE c LENGTH 10,
    price    TYPE p LENGTH 8 DECIMALS 2,
  END OF ty_material.

" 1. STANDARD TABLE: Sequential append-friendly list
DATA lt_std_materials TYPE STANDARD TABLE OF ty_material
  WITH EMPTY KEY.

" 2. SORTED TABLE: Automatically maintained in ascending key order (Category + Mat_ID)
DATA lt_sorted_materials TYPE SORTED TABLE OF ty_material
  WITH NON-UNIQUE KEY category mat_id.

" 3. HASHED TABLE: Instant O(1) lookup by unique primary key (Mat_ID)
DATA lt_hashed_materials TYPE HASHED TABLE OF ty_material
  WITH UNIQUE KEY mat_id.
```

### Decision Flowchart: Which Table Type Should You Pick? `[Ref-1]`, `[Ref-4]`, `[Ref-10]`

```mermaid
flowchart TD
    Q1{"How will your code mostly READ this table?"}
    Q1 -->|"Exact Unique Key Lookups (e.g., Lookup Customer by ID inside a loop)"| H["HASHED TABLE (WITH UNIQUE KEY id) -> O(1) Instant!"]
    Q1 -->|"Range / Partial-Key Loops (e.g., All items for Order #500 in sorted order)"| S["SORTED TABLE (WITH UNIQUE/NON-UNIQUE KEY ...) -> O(log n)!"]
    Q1 -->|"Sequential Single Pass, Small List, or Dynamic User Re-Sorting"| STD["STANDARD TABLE (WITH EMPTY KEY)"]
    Q1 -->|"Need BOTH fast ID lookup AND fast Department loop?"| SEC["Add a Secondary Key! (WITH NON-UNIQUE SORTED KEY by_dept COMPONENTS department)"]
```

### Why Nested `STANDARD TABLE` Lookups Kill SAP Servers (And the Fix!) `[Ref-1]`, `[Ref-10]`
- **Anti-Pattern (`O(n × m)` Disaster):** Looping over 50,000 Sales Orders and running `READ TABLE lt_customers WITH KEY id = ...` on a **Standard Table** of 50,000 Customers triggers up to **2.5 billion row comparisons**!
- **2027 Clean Fix (`O(n)`):** Declare `lt_customers` as a **`HASHED TABLE WITH UNIQUE KEY customer_id`** (and read with `KEY primary_key` / table expression `lt_customers[ KEY primary_key customer_id = ... ]`)—now 50,000 lookups take milliseconds `[Ref-4]`, `[Ref-10]`!

### Bonus Pro Skill: Secondary Table Keys `[Ref-10]`
Need `O(1)` unique lookup by `id` **AND** fast `O(log n)` `LOOP AT ... WHERE` by `department` on the **same** table? Attach a **Secondary Key** `[Ref-10]`:
```abap
DATA lt_emp_multi TYPE HASHED TABLE OF ty_employee
  WITH UNIQUE KEY id
  WITH NON-UNIQUE SORTED KEY by_dept COMPONENTS department.

" Fast O(log n) loop using the secondary key explicitly:
LOOP AT lt_emp_multi INTO DATA(ls_emp)
  USING KEY by_dept WHERE department = 'IT'.
ENDLOOP.
```

---

## 3. Step 18 Deep Dive: Field Symbols (`FIELD-SYMBOL(<...>)`)

### Work Area Copy vs. Field Symbol Direct Memory Pointer `[Ref-1]`, `[Ref-10]`, `[Ref-11]`

A **Field Symbol** (always written inside angle brackets `<...>`, e.g., `<ls_emp>` or `<lv_number>`) is **not** a variable holding its own copy of data. Instead, it is a **dereferenced symbolic alias (like a safe C++ reference)** that points directly to an existing memory address `[Ref-1]`, `[Ref-11]`!

```mermaid
flowchart TD
    subgraph Copy ["Work Area (LOOP AT lt_tab INTO DATA(ls_row))"]
        T1["Internal Table Row #1 in RAM"] -->|"1. Copies bytes out"| W1["Separate Work Area ls_row"]
        W1 -->|"2. Requires MODIFY to copy bytes back"| T1
    end

    subgraph ZeroCopy ["Field Symbol (LOOP AT lt_tab ASSIGNING FIELD-SYMBOL(<ls_row>))"]
        T2["Internal Table Row #1 in RAM"] <-->|"Points directly to Row #1 in place (Zero Copy!)"| FS["Field Symbol <ls_row>"]
    end
```

### 1. Modifying Internal Table Rows Efficiently (Roadmap Step 18 Example) `[Ref-1]`, `[Ref-10]`

#### Scalar Table Example (`[Ref-1]`):
```abap
DATA lt_numbers TYPE STANDARD TABLE OF i WITH EMPTY KEY.
APPEND 10 TO lt_numbers.
APPEND 20 TO lt_numbers.

LOOP AT lt_numbers ASSIGNING FIELD-SYMBOL(<lv_number>).
  <lv_number> = <lv_number> * 2.   " Directly doubles the row inside lt_numbers! No MODIFY needed!
ENDLOOP.
" lt_numbers now contains: 20, 40
```

#### Structured Business Table Example:
```abap
LOOP AT lt_employees ASSIGNING FIELD-SYMBOL(<ls_emp>) WHERE department = 'IT'.
  " Directly mutates the row inside lt_employees in RAM — zero row copy, zero MODIFY statement!
  <ls_emp>-salary *= '1.10'.
ENDLOOP.
```
> **Key Safety Note on `SORTED` / `HASHED` Tables `[Ref-10]`:** While `<ls_emp>` is assigned to a `SORTED` or `HASHED` table row, you can freely modify **non-key** fields (like `salary` or `name`), while ABAP protects the **primary key fields** (like `id`) as read-only so you can't corrupt the sort/hash index!

### 2. Standalone `ASSIGN`, Safety Check (`IS ASSIGNED`), and `UNASSIGN` `[Ref-11]`

Outside of `LOOP AT` or `READ TABLE ... ASSIGNING`, you can bind a field symbol to a variable, structure component, or table expression—and **always check `IS ASSIGNED`** before touching an uncertain assignment (accessing an unassigned field symbol triggers short dump `GETWA_NOT_ASSIGNED`!) `[Ref-11]`:

```abap
FIELD-SYMBOLS <ls_target> TYPE ty_employee.

READ TABLE lt_employees ASSIGNING <ls_target> WITH KEY id = 101.
IF <ls_target> IS ASSIGNED.
  <ls_target>-department = 'EXEC'.
  UNASSIGN <ls_target>.            " Detaches the field symbol when finished
ENDIF.
```

### 3. Quick Comparison: Work Area vs. Field Symbol vs. Data Reference (`REF TO`) `[Ref-4]`, `[Ref-10]`, `[Ref-11]`

| Access Mode | Syntax in `LOOP AT` / `READ TABLE` | Best Used When... |
| :--- | :--- | :--- |
| **Work Area (`INTO`)** | `INTO DATA(ls_row)` | Reading small/narrow rows without modifying the table, or when you intentionally want a detached local copy `[Ref-4]`, `[Ref-10]`. |
| **Field Symbol (`ASSIGNING`)** | `ASSIGNING FIELD-SYMBOL(<ls_row>)` | **Modifying rows in place**, or reading **wide/deep structures** inside loops without copying memory `[Ref-1]`, `[Ref-4]`, `[Ref-10]`. |
| **Data Reference (`REFERENCE INTO`)** | `REFERENCE INTO DATA(lr_row)` (`lr_row->salary`) | Passing a row reference into OO methods or storing references inside objects (since field symbols cannot be class attributes!) `[Ref-4]`, `[Ref-11]`. |

---

## 4. Key Takeaways & Verified References

1. **Match Table Type to Access Pattern (`Step 15`):** Use `STANDARD` for simple sequential lists, `SORTED` (`O(log n)`) for ordered/partial-key range loops, and `HASHED` (`O(1)`) for unique key lookups `[Ref-1]`, `[Ref-10]`.
2. **Use `ASSIGNING FIELD-SYMBOL(<...>)` for In-Place Updates (`Step 18`):** Eliminates both memory-copy overhead and manual `MODIFY` statements `[Ref-1]`, `[Ref-10]`, `[Ref-11]`.
3. **Guard Against `GETWA_NOT_ASSIGNED`:** Whenever an assignment might fail (e.g., `READ TABLE ... ASSIGNING` or dynamic `ASSIGN`), verify `IF <fs> IS ASSIGNED` before dereferencing `[Ref-11]`.

### References Used in This Lesson
- **`[Ref-1]`** DotCube Technologies — *How to Become an ABAP Developer in 2027 (Steps 15 & 18)*: https://www.dotcubetechnologies.com/blogs/how-to-become-abap-developer-2027?hl=en-IN
- **`[Ref-3]`** SAP Help Portal — *ABAP Keyword Documentation*: https://help.sap.com/docs/abap-keyword-documentation
- **`[Ref-4]`** SAP Official GitHub — *Clean ABAP Styleguide (Tables: Right Table Type, LOOP AT Modes)*: https://github.com/SAP/styleguides/blob/main/clean-abap/CleanABAP.md
- **`[Ref-10]`** SAP Samples GitHub — *ABAP Cheat Sheet: Internal Tables (`01_Internal_Tables.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/01_Internal_Tables.md
- **`[Ref-11]`** SAP Samples GitHub — *ABAP Cheat Sheet: Dynamic Programming — Field Symbols & Data References (`06_Dynamic_Programming.md`)*: https://github.com/SAP-samples/abap-cheat-sheets/blob/main/06_Dynamic_Programming.md

---

**Previous:** [← 03-Steps14-16-17-Structures-Work-Areas-and-Internal-Tables.md](./03-Steps14-16-17-Structures-Work-Areas-and-Internal-Tables.md) | **Next Up:** [05-Steps32-and-33-Modern-ABAP-and-Constructor-Expressions.md →](./05-Steps32-and-33-Modern-ABAP-and-Constructor-Expressions.md)
