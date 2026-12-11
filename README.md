# NSCT-Course-Content

Study content pack for the **NSCT 2027** test (NSTC — National Science and Technology Council, Pakistan), organized per course. It contains VU handout chapter splits, midterm/final-term supplements, missing-topic notes, and updated-content notes, plus the syllabus framework document.

## Repository structure

```
NSCT-Course-Content/
├── NSCT 2027 - Framework, Design and Specification.pdf   # official syllabus framework
├── README.md
└── courses/
    └── <COURSE_CODE>_<Course_Name>/
        ├── full_handout.pdf        # complete VU handout (when available)
        ├── chapters/               # handout split into per-lecture PDFs
        ├── supplements/            # exam prep material
        │   ├── midterm/
        │   │   ├── quizzes-mcqs/
        │   │   └── short-notes/
        │   └── final-term/
        │       ├── quizzes-mcqs/
        │       └── short-notes/
        ├── missing_topics/         # notes for syllabus topics not in the handout
        └── updated_content/        # notes on changed/legacy syllabus content
```

Not every course has every folder — a folder exists only when that content type is available (e.g. slide-format handouts are not split into `chapters/`).

## Naming conventions

- **Course folders:** `COURSECODE_Title_Case_With_Underscores` (e.g. `CS201_Programming_Fundamentals`). Combined/duplicate course codes are kept as separate folders (e.g. `CS401_Computer_Architecture` and `CS401_Computer_Architecture_CE02`).
- **Chapter files:** `Chapter_NN_Lecture_NN.pdf`, zero-padded, numbered in handout order.
- **Notes:** descriptive `snake_case.md` (e.g. `stack_rolling_and_unrolling.md`).
- **Supplements:** keep the original source filename when it is already descriptive.

## Guidelines for adding content

1. Put new material in the matching course folder and content-type subfolder; create the subfolder only if it does not exist.
2. A course must map to a code in the NSCT 2027 framework before getting a folder.
3. Do not commit files larger than **100 MiB** — GitHub rejects them. Files over ~50 MiB should be avoided where possible (the two `full_handout.pdf` files for CS315 and CS409 are the current exceptions).
4. Keep `.qoder-state/` and other local tooling state out of commits (it is gitignored).
5. One logical change per commit, with a message like `add <COURSE_CODE> <content-type>` (e.g. `add CS301 midterm supplements`).

## Coverage notes

- 40 courses currently have folders.
- 21 courses have chapter-split handouts; slide-format handouts are kept as `full_handout.pdf` only.
- 16 courses have no VU handout available; their folders hold supplements and notes only.