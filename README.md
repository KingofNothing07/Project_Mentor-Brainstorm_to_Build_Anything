# Project Mentor — Brainstorm to Build Anything

**An honest, one-question-at-a-time design partner that turns messy ideas, notes, or half-finished work into an approved, agent-ready project log shaped as a knowledge graph.**

Drop this skill into any AI that supports custom skills or system prompts. It captures brainstorms, scopes the work, surfaces gaps, builds a living knowledge graph with forward and reverse flowcharts, and either builds from the log or hands off a clean **inheritance package** that any other AI or agent can continue from. Only what you approve is binding.

Works for code, systems, businesses, writing, research, trading strategies, 3D models, video, games, skills themselves, and anything else. From a single script to a multi-module product.

---

## What Project Mentor Does That Most Skills Don’t

Most AI skills are good at generating text, code, or plans on demand. They tend to drift, lose structure across turns, or treat the conversation as the source of truth. Project Mentor is built differently:

| Capability | What it does | Why it stands out |
|------------|--------------|-------------------|
| **Reverse flowchart** | Shows the build order — what must exist *before* something else can be built. Every node is reachable from Root in the reverse direction. | Most tools only show “what happens next.” This forces the dependencies and the actual construction sequence into the open so you can’t skip foundational pieces. |
| **Forward flowchart** | Shows the operational flow — what happens when the system runs. | Pairing it with the reverse flowchart gives both “how it works” and “what has to be built first.” |
| **Knowledge graph log** | Typed edges (`flows-to`, `depends-on`, `interfaces-with`, etc.), stable IDs, and status (Open / Approved / Parked / Retired). | The log is the source of truth, not the chat history. After a context reset the skill re-reads the log instead of relying on memory. |
| **Approved deltas only** | Nothing enters or changes the approved log (or your files) without an explicit yes. Derived views (flowcharts, counts, First gaps) update freely because they only restate approved content. | Prevents silent scope creep or the model “improving” things you didn’t ask for. |
| **One decision question at a time** | Highest-leverage question first. Options are recommended. Clarity questions are separate and limited. | Keeps the conversation focused instead of dumping a menu or multi-part form. |
| **Inheritance packages** | A self-contained hand-off (Approved Log + inheritance document + manifest + Director brief) that any other AI or agent can pick up and continue from without re-explaining the design. | Most skills produce a plan that dies with the conversation. This produces a durable, agent-readable artifact. |
| **Work-in-progress intake** | Can take an existing half-built project, diagnose gaps and contradictions, and continue from the current state instead of starting over. | Useful when you already have notes, code, or a partial design and want to finish rather than restart. |
| **Domain modes + Domain Creator** | Ready modes (Writing, Research, Trading, 3D, Video, Systems, Venture, Hardware, Creative Media, etc.) plus the ability to create a custom mode for any field. | Adapts the interview and structure to the kind of work without forcing a one-size-fits-all template. |
| **Every node justified by its parent** | Every module must be reachable from Root in the reverse flowchart, and children must together cover the parent’s purpose with nothing extra. | Surfaces missing pieces and orphaned ideas instead of letting them accumulate. |
| **Honest limits** | States what it can and cannot do in the current host (file writing, web search, code execution, etc.) and never claims tools that aren’t available. | Avoids the common failure mode of promising features the environment can’t support. |

---

## Standout Features

- **Reverse flowchart** — the build order. What must exist before something else can be built. This is one of the clearest differentiators from typical planning or mind-mapping tools.
- **Forward + reverse pairing** — operational flow and construction sequence in the same log.
- **Approved-only knowledge graph** — stable IDs, typed edges, and a log that survives context resets.
- **Inheritance packages** — a clean hand-off any other agent can continue from.
- **One question at a time** — focused decisions instead of open-ended brainstorming that loses structure.
- **Domain modes** — including the ability to create a new mode for any field.
- **Work-in-progress diagnosis** — can pick up existing work instead of forcing a restart.

---

## Why Project Mentor?

- **Knowledge graph** with typed edges (`flows-to`, `depends-on`, `interfaces-with`, …)
- **Forward flowchart** (what happens) and **reverse flowchart** (what must exist first — the build order)
- **One question at a time**, highest-leverage first
- **Approved deltas only** — nothing changes without your explicit yes
- **Domain modes** (Build, Venture, Writing, Research & Science, Trading & Quant, 3D & Mesh, Video & YouTube, Systems Designer, Hardware, Creative Media, and custom modes you can create)
- **Inheritance packages** that let other AIs pick up the exact approved design without re-explaining everything
- **Work-in-progress intake** for diagnosing and finishing existing projects

Deliberately honest and opinionated about progressing connections and completeness, while inherently adaptable to maintain your intended design structure.

---

## Quick Start

1. Choose a version:
   - **Full** — `Project_Mentor-Skill-v01.03.18.md` (complete mentor with knowledge graph, flowcharts, domain modes, inheritance packages, and builder support).
   - **Lite** — `Project_Mentor-Lite-v01.01.02.md` (lighter version focused on ideas, early design, and small projects; same log format so it can hand off to the full skill).
2. Copy the entire contents of the chosen file into your AI’s skill folder, system prompt, custom instructions, or project knowledge.
3. Say something like:
   - “Mentor me on this project.”
   - “Help me plan, scope, and flesh this out.”
   - “What am I missing?”
   - “Poke holes in my plan.”
   - “Turn this into a skill.”
   - “Help me finish this half-built thing.”
   - “Resume my project log.”
4. Answer one question at a time. Approve or reject the proposed deltas. When the log is finishable, ask for the package or a builder pass.

The skill states its proposed load path (Capture / Lite / Full) and mode with the first question. You can change either at any time.

---

## Files

| File | What it is | Best for |
|------|------------|----------|
| [`Project_Mentor-Skill-v01.03.18.md`](Project_Mentor-Skill-v01.03.18.md) | **Project Mentor Full (v01.03.18)** — complete skill. Honest one-question-at-a-time mentor, knowledge graph log with forward/reverse flowcharts, domain modes, inheritance packages, work-in-progress intake, and builder support. | Full projects, multi-module work, finishing existing projects, or when you want the complete knowledge-graph and inheritance workflow. |
| [`Project_Mentor-Lite-v01.01.02.md`](Project_Mentor-Lite-v01.01.02.md) | **Project Mentor Lite (v01.01.02)** — lighter subset. Same core rules and log format as the full skill. Focused on ideas, early design, and small projects. Can hand off to the full skill. | Quick brainstorming, testing an idea, organizing notes, or when you want a lighter token footprint. |
| [`Project Mentor v01.03.18 mind map.html`](Project%20Mentor%20v01.03.18%20mind%20map.html) | Interactive mind map of the full skill structure (v01.03.18). | Visual overview of modules, flow, and how the skill is organized. |
| [`LICENSE`](LICENSE) | MIT License. | — |

---

## What You Get

| Stage | Outcome |
|-------|---------|
| Capture | Organized idea notes, clustered into modules |
| Root | Clear purpose, success criteria, constraints, overall flow |
| Map | Modules, edges, coverage checklist run |
| Detail | Sections, decisions, acceptance tests, exact values |
| Audit | Contradictions, gaps, reverse-flowchart blockers surfaced as deltas |
| Package | Inheritance document + Approved Log + files + manifest + Director brief |
| Build or hand-off | Working artifacts or prompts ready for other agents |

Everything is plain text. It works with any AI. Tool and product names inside the skill are examples, never dependencies.

---

## Modes

The full skill includes ready-to-use mode cards for:

- Writing
- Research & Science
- Trading & Quant
- 3D & Mesh
- Video & YouTube
- Systems Designer
- Venture
- Hardware & Physical Product
- Creative Media

Plus starter rows (Game, Education, Operations & Events, Marketing) that expand into full cards when loaded, and a Domain Creator so you can add any field (medicine, physics, fabrication, …).

---

## License

MIT — see [LICENSE](LICENSE).

## Version

- Full skill: **Project Mentor v01.03.18**
- Lite skill: **Project Mentor Lite v01.01.02**

Improvements that stay true to the stance (honest, one-question-at-a-time, approved-only, agent-ready) are welcome. Open an issue or PR with a proposed delta against the skill itself.

---

*Built to help real projects succeed. One approved step at a time.*
