# Chat registry

Each Claude chat has one job. They share this repo as their memory.

| Chat | Where | Role | Owns |
|---|---|---|---|
| **Project manager** | "Python 🐍" project | Plans, tracks progress, sets priorities and deadlines, keeps this knowledge base tidy | `goals.md`, `curriculum.md`, `chats.md` |
| **Python tutor** ("Starting with Python") | "Python 🐍" project | Teaches the curriculum lesson by lesson, sets exercises, maintains Python_LCA_Notes.docx, adds Daily Python questions when topics open up (see `apps/daily-python/README.md`) | `skills.md`, lesson entries in `progress-log.md`, `apps/daily-python/questions.js` |
| **Assembly engine coach** | "Python 🐍" project | Coaches Adrian as he writes the WP1 assembly-generation engine himself (publishable code: explain, critique, review; don't write it for him). Reads the PhD files in `phd-context.md`. Decisions go to Adrian as a handover for a PhD chat, never into the PhD repo | Assembly engine entry in `projects.md` (when the code lands here) |
| **Book companion** | "Python 🐍" project | Answers Adrian's questions as he reads *Python Programming and Numerical Methods* (Kong, Siauw & Bayen, 2020), chapter by chapter, following `book-part1.md`. Explains with the book's example, then a building-science version; flags anything outdated since Python 3.7; no long quotes from the book | Status column in `book-part1.md` |
| **Python Learn app** ("Idea to explore") | "Python 🐍" project | Builds and fixes the Python Learn HTML app | Python Learn entry in `projects.md` |
| **PhD research / visualisation** | PhD project | Literature review, research visualisation (bubble story, house icons), confirmation | Research-viz entries in `projects.md` |
| **Coding help, no learning focus** | — | One-off practical builds (e.g. ZARUP picker) where the goal is the tool, not learning | Teaching tool entries in `projects.md` |

## Starting a new chat
Paste this:
> Read `CLAUDE.md` and `knowledge-base/` in github.com/achu2-161/coding. Your role in this chat is **[role]**. Update the progress log when we finish.
