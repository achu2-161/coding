# Progress log

Newest first. Each entry has the date, the chat it came from, what was done, and what's next.

---

## 2026-12-14 · Project manager: book Part 1
- Adrian added *Python Programming and Numerical Methods* (Kong, Siauw & Bayen, 2020) to the Project and is starting Part 1.
- Wrote the reading guide `book-part1.md`: chapters mapped to his skills (review, core, PhD-relevant, later, skip). Added a Book companion chat role.
- **Next up:** start chapter 1 in a new Book companion chat.

## 2026-12-14 · Project manager: PhD repo linked
- Adrian added the PhD repo (`phd-context`) to the Project for context. Rule: **no chat in this Project updates it**.
- Mapped the useful PhD files in `phd-context.md` (working-with-Claude zones, terminology, WP1 and the assembly engine, modelling taxonomy, Nested Phoenix OOP, data sources). Wrote the Project instructions. Aligned wording with the PhD rules (life cycle, effects, kg CO₂-e).
- Added an Assembly engine coach role to `chats.md`.

## 2026-11-26 · Project manager: Daily Python
- Adrian asked for a daily phone game to keep Python fresh during busy weeks. He chose a new, separate app (not Python Learn), wanted streaks, and asked for streak freezes.
- Built Daily Python: 67 verified questions on Phase 1, spaced repetition, streaks with freezes, and backup by copy and paste.
- **Next up:** play it daily. The tutor chat adds questions as new topics open up.
- Adrian's feedback: questions should be about coding only, not PhD content. Removed the terminology and LCA questions. Added an "Explain more" button that asks Claude.

## 2026-11-26 · CS50 / C-to-Python coaching
- Asked for an honest review of my CS50x submissions (copied into github.com/achu2-161/cs50, 69 branches). Said I don't fully remember or understand how many of them were solved, so finished assignments aren't a guide to my level.
- Said weeks on pointers and memory management felt like a lot of effort for little practical use afterwards.
- Want Claude to coach me through CS50 problem sets for learning only (no resubmitting).
- Asked about a side-by-side environment where Claude can see my code live.
- Asked how the CS50 starter code works (headers, libraries, where things live). Explained: .h = promise, .c = implementation, quotes vs <> in #include, make = shortcut for a clang command. Python equivalent is import.
- Asked how GitHub branching organises work, whether phd-context is structured well, and how to group repos by theme. Learned: topics are global, Lists are personal, custom properties are organisation-only.
- Made this repo private.
- **Next up (suggestions):**
  - Finish `compare_materials` first (curriculum says pick up here).
  - Then try the modules exercise: `ghg_factors.py` imported by `main.py`. Predict the output, and what happens if `main.py` moves to another folder.
  - Optional CS50 coaching track: Runoff in Python as the first problem set.

---

## 2026-11-26 · Project manager
- Set up this repo as the shared knowledge base: profile, goals, skills, curriculum, projects, conventions and the chat registry.
- Backfilled from earlier chats (entries below are reconstructed and approximate).
- Confirmation is mid-Feb 2027. Adrian says it isn't a deadline for this project.
- `compare_materials` exercise started but not finished.
- **Next up:** finish `compare_materials` in the tutor chat, then the rest of Phase 1. Capstone calculator to follow (suggested).

## 2026-11-26 · CS50 discussion
- Compared CS50x and CS50P. Concluded that C isn't strictly needed if Python is the only goal, but it shows what Python abstracts away.

## 2026-09 · Python tutor ("Starting with Python")
- Worked through Phase 1 foundations in Colab: variables and types, lists, dictionaries, tuples, operators, conditionals, loops, functions, f-strings, comments and indentation.
- Clarified: passed vs parsed, dictionaries vs libraries, tuple unpacking order, Colab memory, format specifiers, and the aligned-column pattern.
- Created Python_LCA_Notes.docx (Part 1: foundations, Part 2: exercises).
- Agreed terminology: "embodied GHG emissions", never "embodied carbon".

## 2026-08 · Python Learn app ("Idea to explore")
- Built python_learn.html (v1) and python_learn_v2.html (Lesson Mode with Pyodide). Fixed the menu bug and the Pyodide load timing.

## 2026-06 · Coding help
- Converted the ZARUP interview picker from pygame to HTML.
- Proof of concept for the embodied GHG emissions bubble story. Idea: use house icons for housing stock scenarios in the confirmation.

## 2026-05 · Setup
- Agreed the five-phase curriculum. Lesson 1 delivered and the `compare_materials` exercise set.
- Found Halloran's *Fallen* and ABC Story Lab as inspiration. Parked D3.js and Manim.
