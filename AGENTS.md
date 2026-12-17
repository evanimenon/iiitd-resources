# AGENTS.md — Contributor & Ingestion Guide for `iiitd-resources`

This repository archives IIIT-Delhi B.Tech course materials (`Lectures`, `Tutorials`, `Labs`, `Assignments`, `Quizzes`, `Exams`, `Readings`, etc.).
Use this guide when a contributor asks an AI agent to organize and import their local offline course folders into `iiitd-resources`.

---

## Core Principles

1. **Read-Only on the User's Local Folder:** Never move, rename, or delete files in the contributor's source directory. Always **copy** into the repository.
2. **Ask Before Assuming, Wait Before Writing:** Course names, section splits, abbreviations, and ambiguous filenames must be confirmed with the user before copying files or modifying `README.md`.
3. **Protect User Quota (Token Discipline):**
   - Never ingest full multi-page PDFs or raw binary files into LLM context.
   - Never dump the full TechTree JSON or unrelated repository folders into context; filter via a short local script.
   - Respect the inspection mode chosen by the user at the start of the session.
4. **No Placeholder Files:** Never create dummy files (such as `hello.c` or empty `.gitkeep` files) just to create directories.

---

## Step 0: Upfront Preferences & Token-Budget Gate (Do This First)

Before scanning PDF contents or making any edits, ask the user these three things in one brief message:

1. **Local source path(s):** Where the offline course folders/files live.
2. **Inspection mode for ambiguous filenames** (files whose role or course isn't obvious from path/filename alone, e.g., `doc1.pdf`, `scan_04.pdf`):
   - **Mode A — Filenames & Folders Only (Recommended Default, Minimal Tokens):** Never open or parse PDF contents. Infer from paths/names/timestamps and ask the user in a single batch about any unclear files.
   - **Mode B — Page-1 Text Extraction Only (Low Tokens):** Only for *genuinely ambiguous* files (skip obvious names like `Lec_03.pdf` or `Quiz1.pdf`), extract **page 1 plain text** locally using `pdftotext -f 1 -l 1` or Python (`pypdf`), capped at ~800 characters. **Hard rule:** If page 1 yields no text (scanned PDF), ask the user—do **not** fall back to visual inspection.
   - **Mode C — Visual / Multimodal Page-1 Inspection (High Tokens, Explicit Opt-In Only):** Only if the user explicitly requests it, restricted strictly to **page 1** of ambiguous files, with an upfront warning if many files require inspection.
3. **Office documents (`.docx`, `.pptx`):** Ask whether to keep originals or convert them to `.pdf` (recent repository cleanup prefers `.pdf` where practical).

Strictly obey the chosen mode for the entire session.

---

## Step 1: Course Discovery & TechTree Lookup

Resolve each local course folder using this exact precedence order:

1. **Existing Repository First (`README.md` + top-level directories):**
   - Reuse established folder abbreviations (e.g., `OS`, `M3`, `PoE`, `DSA`, `DBMS`, `PNS`).
   - Check existing subdirectories to see whether the course splits by section (e.g., `OS/OS-A 2025`, `PNS/PNS-A 2026`) or uses a single offering folder (`AP/AP 2025`).
2. **IIIT-Delhi TechTree Fallback (`https://techtree.iiitd.edu.in/static/Courses.json`):**
   - Use TechTree to look up official **Course Code**, **Course Name**, and **Cluster** (`CSE`, `MTH`, `ECE`, `BIO`, `SSH`, `HCD`) for unmapped or new courses.
   - **Filter locally — never load the full JSON into context.** Example command:
     ```bash
     python3 -c '
     import json, sys, urllib.request
     q = [a.lower() for a in sys.argv[1:]]
     with urllib.request.urlopen("https://techtree.iiitd.edu.in/static/Courses.json", timeout=15) as r:
         rows = json.load(r)["data"]
     for row in rows:
         acr = (row.get("Course Acronym") or "").strip()
         code = (row.get("Course Code") or "").strip()
         name = (row.get("Course Name") or "").split("#")[0].strip()
         if any(k in f"{acr} {code} {name}".lower() for k in q):
             print(acr or "-", "|", code, "|", name, "| Cluster:", row.get("Cluster", ""), "| Sem:", row.get("Semester", ""))
     ' OS BDA
     ```
   - Map `Cluster` to the `README.md` table:
     - `CSE` → `Computer Science`
     - `MTH` / `MATHS` → `Mathematics`
     - `ECE` → `Electronics`
     - `BIO` / `CB` → `Biology`
     - `SSH` → `Social Sciences & Humanities`
     - `HCD` / `DES` → `Design`
   - **TechTree Caveats (Why Confirmation Is Mandatory):**
     - **Acronym collisions:** Multiple courses share acronyms (e.g., `CM` in TechTree is `BIO546/CSE585` *Computing for Medicine*, `CGAS` is `BIO544` *Computational Gastronomy*, and several acronyms repeat).
     - **Missing acronyms:** Dozens of TechTree entries have an empty `Course Acronym` (e.g., `ECO201`, `SSH529/729`), so search by keywords too.
     - **Repo overrides TechTree:** If the repo uses `M3` and TechTree uses `M-III`, always keep `M3`.

---

## Step 2: Mandatory Clarification Gate

Before copying files or editing `README.md`, present all uncertainties to the user in **one concise checklist** and wait for answers:

- **Course identity:** Confirm `Folder Abbreviation`, `Course Code`, `Course Name`, and `README.md` discipline table for any new, colliding, or uncertain course.
- **Offering details:** Confirm **Year** (e.g., `2026`) and **Section** (e.g., `Section A` → `OS-A 2026` vs unsectioned `OS 2026`).
- **Folder ambiguities:** Ask if related local folders (e.g., `CL` and `CM`, or `EVS` and `EVS_NEW`) are distinct courses or belong in one folder.
- **Uncertain files:** List any files whose category or descriptive filename remains unclear under the chosen inspection mode.

---

## Step 3: Canonical Structure, Filtering & Hygiene

### Canonical Target Path
All **new** contributions must follow the clean standard (do **not** copy legacy inconsistencies like `QUIZES/`, `LECTURES/`, or `DSA L/` from older folders):

```text
ABBREVIATION/
└── ABBREVIATION[-SECTION] YEAR/
    ├── Lectures/
    ├── Tutorials/
    ├── Labs/
    ├── Assignments/
    ├── Quizzes/
    ├── Worksheets/
    ├── Readings/
    ├── Midsem/
    ├── Endsem/
    ├── Exams/
    ├── Project/
    └── Books/
```

Use **Title Case plural** component folders (pick only the folders needed; use `Midsem/` + `Endsem/` or `Exams/` consistently within an offering).

### What to Include vs. Exclude
- **Include:** Official lecture slides/notes, tutorials, worksheets, lab handouts, assignment prompts, official rubrics/solutions, past quiz/exam papers, course readings, and syllabi.
- **Exclude by default** (skip unless the user explicitly asks to include):
  - Personal student submissions/solutions (files containing roll numbers, student names, `submission`, `draft`, `backup`, `my_*`).
  - Local environments, scratch directories, and generated study artifacts (`.venv`, `node_modules`, `__pycache__`, `.DS_Store`, `*.tmp`, `extracted_text/`, `prepared_blocks/`, `*_tutor*.md`, `study_log.md`, chunked study splits).
  - Large media recordings (`.mp4`, `.mov`, `.mp3`) unless explicitly requested.

### Size, Deduplication & `.gitignore` Checks
- **File size limits:**
  - **>= 95 MB:** Hard stop (GitHub blocks files > 100 MB). Ask the user whether to skip, compress, or split.
  - **> 25 MB:** Flag in the dry-run table so the user can confirm before staging.
- **Deduplication:** Compare SHA-256 hashes against existing files in the target offering folder so identical files aren't added twice under different names.
- **`.gitignore` trap check:** `.gitignore` includes legacy entries (`/AI`, `/CADD`, `/ML`, `/TCOM`, `/Semester 1-M24/...`). Run `git check-ignore -v` on newly added paths so files aren't silently ignored.

---

## Step 4: Dry-Run Plan (Wait for Approval)

Before copying any file or editing `README.md`, present:

1. **Confirmed Course & Offering Summary** (Folder, Code, Full Name, Discipline, Year/Section).
2. **Mapping Table:**
   `| Local Source | Target Repo Path | Action (Copy / Convert / Skip) | Size | Notes |`
3. **Proposed `README.md` Update** (new offering link or alphabetical new row).

**Do not copy files, edit `README.md`, or commit until the user approves the dry-run plan.**

---

## Step 5: Execute, Sync `README.md` & Verify

After approval:

1. **Copy (and optionally convert) approved files** into the target offering directory using clear, descriptive filenames (e.g., `Lec 01 - Introduction.pdf`, `Quiz 1.pdf`, `Assignment 1.pdf`).
2. **Update `README.md`:**
   - If the course row exists, append the new offering link in chronological order (e.g., `· [Section A 2026](OS/OS-A%202026)`).
   - If it is a new course, insert a row **alphabetically by `Folder`** in the matching discipline table.
   - Ask whether the contributor wants to be added/updated in the `Contributors` table.
3. **Pre-Commit / Pre-PR Checks:**
   - Verify `git status` contains only intended files (no ignored paths, no personal/temp files, no files >= 95 MB).
   - Verify all new relative links in `README.md` resolve to real directories in the repository.
   - Confirm the user's local source directory is unmodified.
   - Commit on a descriptive branch (e.g., `add-os-a-2026` or `add-evs-2026`) and open a PR with a brief summary of what was added.

> **Tip for contributors:** Because this repository holds ~2.5 GB of PDFs, you can contribute using a shallow clone (`git clone --depth 1 <your-fork-url>`) instead of downloading full git history.
