# Reading guide: *Python Programming and Numerical Methods*, Part 1

Kong, Siauw & Bayen (2020), Academic Press. Part 1 "Introduction to Python Programming" is chapters 1–13 (about 230 pages). Part 2 (numerical methods: linear algebra, regression, interpolation, root finding and more) comes later.

The book's own copy is in this Project. The authors also host the full text free online, with runnable notebooks, at pythonnumericalmethods.berkeley.edu. That version is easier to follow in Colab.

## Things to know before starting
- **Written for Python 3.7 (2019–20).** Almost everything still works. Where something has changed, the book companion chat should flag it.
- **Skip the installation steps** (Miniconda, Anaconda prompt, IPython shell in chapter 1 and Appendix A). Colab already has Python, NumPy, SciPy and Matplotlib. IPython "magic" commands such as `%timeit` work in Colab cells.
- **Some extras need installing in Colab:** `line_profiler` (chapter 8) and `cartopy` (map plotting, chapter 12). Use `!pip install …` in a cell.
- Each chapter ends with "Summary and Problems". Doing a few problems per chapter is where the learning happens. Reword them into building-science versions if that helps.

## Chapter by chapter

Status key: ✅ done · 🟡 reading · ⬜ not started. Plan key: **review** = you've practised most of this, skim and do the problems · **core** = new and important · **PhD** = directly useful for the assembly engine · **later** = wait for the matching curriculum phase · **skip** = not needed now.

| Ch | Topic | Plan | Why / notes | Status |
|---|---|---|---|---|
| 1 | Python basics: calculator, packages, Jupyter, logical operators | review | Skip the installation pages. Logical operators are worth a careful read | ⬜ |
| 2 | Variables, strings, lists, tuples, **sets**, dictionaries, **NumPy arrays** | review + core | Sets (2.5) and NumPy (2.7) are new. NumPy starts Phase 2 early | ⬜ |
| 3 | Functions: basics, **scope**, **nested functions**, **lambda**, **functions as arguments** | review + core | 3.2–3.5 are new. Functions as arguments is used for sorting and filtering materials by rules | ⬜ |
| 4 | Branching: if/else, **ternary operator** | review | Short chapter | ⬜ |
| 5 | Iteration: for, **while**, **comprehensions** | review + core | While loops and comprehensions are on the skills list as not started | ⬜ |
| 6 | Recursion, divide and conquer | PhD | A natural way to think about the engine's "dependency-driven search": a layer that needs something brings in another layer, which may need something too | ⬜ |
| 7 | Object-oriented programming: classes, objects, inheritance | PhD, core | Highest value for the PhD. Nested Phoenix's levels (material → element → assembly → building) were first written as Python classes, and the engine can be too | ⬜ |
| 8 | Complexity, Big-O, profiling | PhD | Why trying every layer combination explodes, and how to measure it. Read before designing the engine's search | ⬜ |
| 9 | Representation of numbers: binary, floating point, round-off | core | Why `0.1 + 0.2 != 0.3` and why U-value comparisons need a tolerance | ⬜ |
| 10 | Errors, good practice, `try/except`, type checking, debugging | core | Useful immediately. Matches "checks written into the pipeline" in the PhD automation direction | ⬜ |
| 11 | Reading and writing data: TXT, **CSV**, pickle, **JSON**, HDF5 | core (11.1, 11.2, 11.4) · skip (11.3, 11.5) | CSV and JSON are how rule tables and material data will be stored. Pickle and HDF5 can wait | ⬜ |
| 12 | Visualisation: 2D/3D plots, maps, animations | later (Phase 3) | Read when Phase 3 starts. The animation section ties in with the data storytelling interest | ⬜ |
| 13 | Parallel computing | skip | Not needed for this work. Colab gives only a couple of cores anyway | ⬜ |

## Suggested order (Adrian's to change)
1. Chapters 1–5 quickly as review, doing a few problems each and noting anything that surprises you.
2. Chapter 10 (errors and debugging), because it pays off straight away.
3. Chapters 7, 6, 8: the assembly-engine block, ideally before the engine's design settles.
4. Chapters 9 and 11 (core sections).
5. Chapter 12 when Phase 3 begins. Chapter 13 can be skipped.

## For the chats
- **Book companion chat:** answers questions as Adrian reads, chapter by chapter. Explain using the book's own examples first, then a building-science version. Don't paste long passages from the book. Flag where Python has moved on since 3.7. At the end of a chapter, update the Status column here and suggest 2–3 Daily Python questions for the tutor chat to add.
- **Tutor chat:** add Daily Python questions for each chapter Adrian finishes. Tick topics in `skills.md` only once he's practised them.

*Last reviewed: 2026-12-14*
