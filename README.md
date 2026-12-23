# Project Mentor — Brainstorm to Build Anything

**The honest design partner that turns messy ideas into an approved, agent-ready knowledge graph — one question at a time.**

Most AI skills jump straight to a finished plan or code. They bury assumptions, lose earlier decisions, and produce something you can’t cleanly hand to another agent. Project Mentor does the opposite. It builds a living design document that stays honest, versioned, and readable by both humans and AIs. Only what you approve becomes binding. Everything else stays provisional until you say yes.

It works for code, systems, businesses, writing, research, trading strategies, 3D models, video, games, hardware, skills themselves — anything you want to design and finish. Drop it into any AI that accepts custom instructions or skill files.

---

## What it does

Project Mentor runs a structured conversation that builds a **project log** shaped as a knowledge graph:

1. **Capture** — Turn loose notes, half-finished work, or a raw idea into organized modules.
2. **Root** — Lock purpose, success criteria, constraints, and the overall flow.
3. **Map** — Add modules and typed edges (`flows-to`, `depends-on`, `interfaces-with`, …). Builds both a forward flowchart (what happens) and a reverse flowchart (what must exist first).
4. **Detail** — Fill sections, decisions, acceptance tests, and exact values.
5. **Audit** — Surface contradictions, gaps, and reverse-flowchart blockers as proposed deltas.
6. **Package** — Produce an inheritance document + approved log + manifest + director brief that any other AI or agent can continue from.
7. **Build or hand-off** — Generate working artifacts yourself or hand clean prompts to other agents.

The log is written for an LLM reader first. You (or another AI acting as director) can turn it into precise prompts without re-explaining the whole project.

---

## Standout features

| Feature | Why it matters |
|---------|----------------|
| **Forward flowchart** | Shows what happens, in order. The readable path through the design. |
| **Reverse flowchart** | Shows what must exist *before* something else can be built. Reveals the real build order and the blockers. Most plans only show the forward path. |
| **Knowledge graph with typed edges** | Modules aren’t a flat list. Dependencies, interfaces, and flows are explicit so both you and later agents can see the structure. |
| **One decision question at a time** | Highest-leverage question only. No wall of options. Keeps momentum without decision fatigue. |
| **Approved deltas only** | Nothing changes the binding log unless you explicitly approve it. Working notes stay separate. No silent drift. |
| **Inheritance packages** | A clean hand-off document + approved log + manifest. Another AI (or a later session) can pick up exactly where you left off without re-interviewing you. |
| **Work-in-progress intake** | Drop in a half-built project. It diagnoses, condenses, fixes gaps, and finishes instead of forcing you to start over. |
| **Mode cards** | Ready domain modes (Writing, Research & Science, Trading & Quant, 3D & Mesh, Video & YouTube, Systems Designer, Venture, Hardware & Physical Product, Creative Media) that shape questions, checklists, and defaults for that field. |
| **Domain Creator** | Build a custom mode on the fly for any field that doesn’t have a ready card. |
| **Honest pushback** | It tells you when something won’t work, contradicts itself, or is risky — and offers a fix. You still decide. |
| **Mind map output** | Can generate an interactive mind map of the project log (modules, edges, structure). See the example in this repo. |
| **Plain-text, tool-agnostic** | Works in any AI. Tool and product names inside the skill are examples, never dependencies. |

---

## How it compares

Most project or planning skills fall into a few patterns:

- **Single-shot planners** give you a big plan in one go. Hard to revise piece-by-piece, easy for assumptions to hide, and the output usually can’t be handed to another agent cleanly.
- **Chat-memory approaches** rely on conversation history. Context drifts, earlier decisions get lost or contradicted, and resuming later is unreliable.
- **Code-first generators** jump to implementation. Strong for small scripts, weak at design integrity, scope control, or multi-module consistency.
- **Generic brainstorm prompts** are fun in the moment but produce no durable, structured artifact you can audit or hand off.

Project Mentor is built for the middle ground most skills skip: a durable, versioned, agent-readable design log that stays honest under revision and can be continued by any AI. The reverse flowchart, approved-only deltas, and inheritance packages are what make the difference when a project is larger than one chat or needs to move between tools and agents.

---

## Who it’s for

- You have an idea and want to stress-test it before building.
- You have half-finished work and want it diagnosed, condensed, and finished.
- You want a design that another AI or agent can continue without you re-explaining everything.
- You’re building something multi-module (app, system, content pipeline, business, game, hardware, skill) and need the structure to stay consistent.
- You want honest pushback instead of cheerful agreement.

It is deliberately *not* for one-off questions, plain summaries, stock picks, single bug fixes, or daily to-do lists.

---

## Quick Start

1. Pick a version:
   - **Full** — [`Project_Mentor-Skill-v01.03.18.md`](Project_Mentor-Skill-v01.03.18.md)  
     Complete mentor: knowledge graph, forward + reverse flowcharts, domain modes, inheritance packages, work-in-progress intake, and builder support.
   - **Lite** — [`Project_Mentor-Lite-v01.01.02.md`](Project_Mentor-Lite-v01.01.02.md)  
     Lighter version for ideas and early design. Same log format, so it can hand off to the full skill later.
2. Copy the entire contents of the file into your AI’s skill folder, system prompt, custom instructions, or project knowledge.
3. Start with something like:
   - “Mentor me on this project.”
   - “Help me plan, scope, and flesh this out.”
   - “What am I missing?”
   - “Poke holes in my plan.”
   - “Help me finish this half-built thing.”
   - “Turn this into a skill.”
   - “Resume my project log.”
4. Answer one question at a time. Approve or reject the proposed deltas. When the log is ready, ask for the inheritance package or a builder pass.

The skill states its proposed load path (Capture / Lite / Full) and mode with the first question. You can change either at any time.

---

## See the mind map

The skill can build an interactive mind map of a project log (modules, edges, and structure). Here is an example of the full skill structure itself:

**[Download the mind map](Project_Mentor_MindMap_v01.03.18.html)** and open the file in any browser. It’s fully self-contained and the 3D map will render.

(GitHub shows the HTML source when you view the file on the site. Downloading and opening it locally is the reliable way to see the interactive map. A preview link is available but often fails to load the 3D graph.)

---

## Files

| File | What it is |
|------|------------|
| [`Project_Mentor-Skill-v01.03.18.md`](Project_Mentor-Skill-v01.03.18.md) | Full skill (v01.03.18). Recommended for real projects. |
| [`Project_Mentor-Lite-v01.01.02.md`](Project_Mentor-Lite-v01.01.02.md) | Lite skill (v01.01.02). Same core rules and log format. |
| [`Project_Mentor_MindMap_v01.03.18.html`](Project_Mentor_MindMap_v01.03.18.html) | Interactive mind map of the full skill structure. Download and open in a browser to view. |
| [`LICENSE`](LICENSE) | MIT License. |

---

## License

MIT — free to use, modify, and share. See [LICENSE](LICENSE).

Improvements that stay true to the stance (honest, one-question-at-a-time, approved-only, agent-ready) are welcome.

---

*One approved step at a time. A design you can hand to any AI.*
