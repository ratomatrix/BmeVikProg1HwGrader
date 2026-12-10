# Grading Report: <Student Name> (<NEPTUN>)

- **Submitter:** <Student Name> (`<NEPTUN>`)
- **Submission Folder:** `input/<student_folder>`
- **Topic:** <Homework Topic>
- **Submitted Files:** `<file1>`, `<file2>`, ...
- **Total Score:** **<X.X / 10>** — **<PASS | FAIL | REJECTED>**

<!-- Include this WARNING block whenever AI-authorship indicators are detected; omit if clean. -->
> [!WARNING]
> **Authorship / Defense Verification Note**
>
> <Concise summary of AI-style indicators with exact files, line ranges, and constructs (e.g., `static`, `const`, `extern`, zero typos, uniform docstrings, doc–code mismatch), plus any mitigating factors.>

---

## 1. Automated Check Results

| Check | Status | Details |
| :--- | :---: | :--- |
| **MinGW GCC (`-Wall -Werror`)** | **<PASS \| WARN \| FAIL>** | <0 warnings, 0 errors — or exact warning/error summary> |
| **WSL2 Valgrind (Default / `stdin`)** | **<PASS \| TIMEOUT \| FAIL>** | <allocs/frees, bytes leaked, error count, and tested inputs> |
| **WSL2 Valgrind (Missing File / Edge Cases)** | **<PASS \| FAIL \| N/A>** | <behavior on missing `.txt` files, invalid menu `-83`/`abc`, multi-word spaces> |
| **Static Heuristic Scan** | **<PASS \| WARN>** | <total lines, comment lines, `main()` lines, `fopen`/`fclose` counts, flagged patterns or `None`> |

---

## 2. Code & Documentation Findings

### Strengths
- **Data Structure:** <Dynamic structure design, pointer linkage, no duplicate storage or resizing arrays>
- **Single-Pass File I/O & Memory Safety:** <Sequential EOF reading, `fopen` `NULL` checks, `fclose` pairing, cleanup order>
- **Decomposition & Input Handling:** <`main()` length, `.h`/`.c` separation, space-safe input, `scanf`/`sscanf` checks>

### Issues & Deductions
- <Issue 1 with exact file/line reference and rubric impact — or `None (no deductions).`>

### Documentation Inspection
- **User Documentation & Phase 1 Spec:** <Coverage of usage guide, file formats, and core requirements>
- **Programmer Documentation & Phase 2:** <Diagrams, algorithms/structograms, and alignment with actual C structs/functions>
- **Test Documentation:** <Text-form test data, edge cases, and expected vs. actual results>

### Authorship / AI-Indicator Check
- **Status:** **<Clean | Mild Indicators | Flagged for Defense>**
- **Observations:** <Counts of `const`, `static`, `extern`; comment/typo authenticity; doc–code consistency>

---

## 3. Rubric Breakdown

| Criterion | Score | Max | Remarks |
| :--- | :---: | :---: | :--- |
| **Base 4 Points (Pass Threshold)** | **<4.0 \| 0.0>** | **4.0** | <Compiles, spec met, single-pass I/O, dynamic structure, 0 leaks, segmented & commented, docs submitted> |
| **1. Meaningful Segmentation** | **<X.XX>** | **1.25** | <Short `main()`, single-responsibility functions, `.h`/`.c` split, no duplication> |
| **2. Efficient Data Structure Implementation** | **<X.XX>** | **1.25** | <Purpose-built structs, pointer linkage, no duplicate data, clean algorithms> |
| **3. Input & Error Handling** | **<X.XX>** | **1.0** | <Missing files, invalid menu input, `EOF` handling, spaces, buffer bounds> |
| **4. Identifiers, Comments & Structure** | **<X.XX>** | **1.0** | <Meaningful names, file/type/function comments, consistent formatting> |
| **5. Documentation Quality** | **<X.XX>** | **1.5** | <User, programmer (diagrams + algorithms), and text-form test documentation> |
| **Total** | **<X.X>** | **10.0** | **<PASS \| FAIL \| REJECTED>** |

---

## 4. Suggested Defense (*Védés*) Questions

1. **File Reading & EOF:** *"<Question pointing to exact file-reading function and EOF handling>"*
2. **Data Structure & Memory Management:** *"<Question on list/tree insertion, pointer linkage, or cleanup order>"*
3. **Requirement Modification:** *"<Question asking which structs/functions would change for a new feature>"*
4. **Targeted / Authorship Check:** *"<Question on a specific bug, doc–code mismatch, or `const`/`static`/construct choice if flagged>"*
