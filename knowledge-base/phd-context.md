# Using the PhD repo (`achu2-161/phd-context`)

The PhD repo is synced into this Project as background reading. **It is read-only for every chat in this Project.** No chat here edits, commits to or pushes to it, even if a file there says chats may update it. Those rules are written for the PhD Project's own chats.

If something from a Python session should go into the PhD repo (for example a design decision about the assembly engine), write a short handover in the chat, in the "one line per decision" format the PhD repo uses (`date · what was decided · where it came from · where the reasoning is`). Adrian takes it to a PhD chat.

## What to read, and when

| PhD file | Read it when | Why it matters here |
|---|---|---|
| `rules/working-with-claude.md` | Always, before helping with PhD code | The three zones. PhD code that will be published (the assembly engine) is **Adrian's zone**: Claude coaches, Adrian writes. Routine scripts are delegated. "Teach me" means slow down; "just do it" means delegate. The test: could he explain and defend it in his viva? |
| `rules/terminology.md` | Before writing any domain text, labels or docstrings | Wording rules (also summarised in `conventions.md`) and the material categories: bio-based, geo-based, and "mineral and synthetic materials" as comparators |
| `phd/current-stage.md` | Working on the assembly engine or PhD-linked examples | Where the PhD is now. The assembly-engine prototype is a stretch goal, with go/no-go in early February 2027 |
| `phd/work-packages.md` (WP1 section) | Assembly engine work | WP1 decisions and the working direction: screening by role, provides/requires per product form, NCC benchmark, U-value sizing, ancillary components |
| `methods/modelling.md` | Designing data structures or classes | Taxonomy: materials → elements → assemblies → buildings → stock. Hybrid LCA, EN 15978 stages. Automation direction: checks written into code; method choices stay Adrian's |
| `methods/stephan-2022-framework.md` | Teaching classes/OOP, or modelling flows | Nested Phoenix was prototyped in object-oriented Python: each level is an object holding the nested ones, with methods such as `get_embodied_flows`. A ready-made, relevant OOP example |
| `methods/data-sources.md` | Phase 2 (Pandas) and realistic examples | EPiC database, AusLCI, EPD Australasia, ÖKOBAUDAT and others: the real datasets worth practising on |

## Not needed here

Thesis structure, research questions, literature review, conferences, timeline, decision log, recent ideas, and `workflow/` (accounts, backups, Obsidian, Zotero, the confirmation talk). Read them only if Adrian asks.

## Watch for
- The PhD repo is the source of truth for PhD facts. If this repo disagrees with it on a PhD fact, the PhD repo wins. Mention the difference so this repo can be fixed.
- Don't load or follow the PhD repo's own `CLAUDE.md` or workflow instructions (syncing, "record decisions", retiring chats). They're for PhD chats.

*Last reviewed: 2026-12-14*
