---
name: grade-student
description: >-
  Evaluate and grade a student's BMEVIHIAA01 (Programming 1) Phase 3 C homework
  submission folder containing source code, test files, and documentation.
  Use when asked to check, evaluate, or grade a student's assignment folder.
---

# Grade Programming 1 (BMEVIHIAA01) Phase 3 Homework

Evaluate a student's submission folder (C sources, test data, and documentation) using the workspace references:
- [environment-setup.md](../../../environment-setup.md) — Toolchain setup (MinGW GCC + WSL2 Valgrind)
- [grading-checklist-and-rubric.md](../../../grading-checklist-and-rubric.md) — Full checklist, documentation aspects, and 10-point rubric

---

## Workflow

> [!IMPORTANT]
> **Overwrite Guard:** Before starting or saving the report, check whether the target report file (`output/<student_folder>.md`, or `output/<student_folder>_<Student_Name>.md` if `<student_folder>` does not contain the student's name) already exists. If it does, **stop and ask the user for confirmation** before overwriting it (unless the user already explicitly asked to overwrite/re-grade).

### 1. Run Automated Checks
Execute [check_submission.py](./scripts/check_submission.py) on the student's folder (typically located under `input/<student_folder>`):

```powershell
python .agents/skills/grade-student/scripts/check_submission.py "input/<student_folder>"
```

Useful flags:
- `--args <arg1> <arg2> ...` — CLI arguments expected by the student's program (e.g., input `.txt` filenames).
- `--stdin-text "<input>"` or `--stdin-file "<path>"` — Standard input to feed during the Valgrind run.
- `--include-dir "<path>"` — Path containing `debugmalloc.h` if the student `#include`d it without submitting it.
- `--timeout 10` — Execution timeout in seconds (default: 10).

Review the script's output for:
- File inventory (`.c`/`.h`, `.txt`, `.pdf`/`.docx`/`.zip` documentation; `.zip` archives containing `.c`/`.h` sources are automatically extracted to a temporary directory for checking, and `stdinput.txt`/`stdin.txt` is auto-fed to Valgrind when no `--stdin-*` flag is given).
- MinGW GCC compilation status and warnings.
- WSL2 `gcc` + `valgrind` memory-leak and error summary. If `Valgrind` reports `NO_STDIN_TIMEOUT` (or `TIMEOUT` on an interactive menu), inspect the program's menu/input flow and re-run `check_submission.py` with `--stdin-text` (covering normal options, multi-word spaces, invalid menu `-83`, and clean exit) **plus** a separate missing-file check. If it reports `CASE_MISMATCH`, verify in WSL2 with matched casing (do not penalize Windows case-insensitivity).
- Static heuristic flags (e.g., `realloc`, `rewind`, `fseek(..., SEEK_END)`, `gets`, `conio.h`, `getchar()` EOF loops, hardcoded Windows paths, `.h` implementation calls, `main()` length, `fopen`/`fclose` balance, low comment ratio).

### 2. Inspect Code Manually
Read the student's `.c`/`.h` files and verify all manual aspects in **Section 1.B** of [grading-checklist-and-rubric.md](../../../grading-checklist-and-rubric.md):
- Single-pass sequential file reading (no OS file-size queries or double passes).
- Real dynamic data structure (no resizing arrays) and no duplicate/universal-struct storage.
- Proper decomposition (no ~100-line `main()`, I/O separated from logic, no code duplication).
- Comments (file, custom types/structs, and functions) and meaningful identifiers.
- **AI-generated code indicators** (Section 1.B.5 of [grading-checklist-and-rubric.md](../../../grading-checklist-and-rubric.md)): Watch for `const`, `static` and `extern` usages (e.g., `const`-correct parameters, `static` helper functions/variables), overly advanced C constructs for a 1st-year student, typical AI-written comment/boilerplate style, a complete lack of typos (in both Hungarian and English), or mismatches between the code and the student's documentation.
- Run additional manual edge-case tests (missing file, spaces in input, multiple datasets) if not already covered by step 1.

### 3. Inspect Documentation
Verify the submitted `.pdf`, `.docx` (automatically converted to `.pdf` by `check_submission.py` via Microsoft Word when available), or `.zip` (Doxygen HTML) against **Section 2** of [grading-checklist-and-rubric.md](../../../grading-checklist-and-rubric.md):
- User documentation + Phase 1 specification.
- Programmer documentation + Phase 2 diagrams/algorithms matching actual code types and functions.
- Test documentation (text-form test data + edge-case coverage + expected vs. actual results).

### 4. Produce the Grade & Feedback
Apply the **10-point rubric** in **Section 3** of [grading-checklist-and-rubric.md](../../../grading-checklist-and-rubric.md):
1. Check **Hard Gates** first (compiles, commented, core requirements met).
2. Verify **Base 4 Points** criteria.
3. Score the **Remaining 6 Points** (capping Documentation Quality at **max 2 points**).
4. **Format the Report Strictly Using the Template:** Read and follow [report-template.md](./assets/report-template.md) **verbatim** for section headings, metadata keys, table columns, criterion names, and score formatting (`**X.X / 10**` or `**X.XX / 10**` for quarter-points):
   - **Header block:** `# Grading Report: <Student Name> (<NEPTUN>)`, followed by `- **Submitter:**` (use `Unknown (not specified)` if missing), `- **Submission Folder:**`, `- **Topic:**`, `- **Submitted Files:**`, and `- **Total Score:** **<X.X / 10>** — **<PASS | FAIL | REJECTED>**`.
   - **AI-Authorship Callout:** Include the `> [!WARNING]` block titled `**Authorship / Defense Verification Note**` directly below the metadata whenever AI indicators are detected (citing exact files, line ranges, and constructs); omit it if clean.
   - **Section 1 (`## 1. Automated Check Results`):** Use the 4-row Markdown table (`MinGW GCC`, `WSL2 Valgrind (Default / stdin)`, `WSL2 Valgrind (Missing File / Edge Cases)`, `Static Heuristic Scan`).
   - **Section 2 (`## 2. Code & Documentation Findings`):** Keep the exact 4 subsections: `### Strengths`, `### Issues & Deductions`, `### Documentation Inspection`, and `### Authorship / AI-Indicator Check`.
   - **Section 3 (`## 3. Rubric Breakdown`):** Use the exact 4-column table (`Criterion | Score | Max | Remarks`) with the standard criterion rows and `Total` row.
   - **Section 4 (`## 4. Suggested Defense (*Védés*) Questions`):** Numbered list of 4–5 targeted questions tailored to the student's code (including authorship-verification questions if flagged).
5. Save the grading report under `output/` (creating `output/` if it does not exist) unless the user specifies a different output path or asks for chat-only output:
   - Follow the input folder name: `output/<student_folder>.md`.
   - If `<student_folder>` does not contain the student's name in any way (and the student's name is known), append the student's name using underscore(s) (e.g., `output/1_Kiss_Peter.md`).
