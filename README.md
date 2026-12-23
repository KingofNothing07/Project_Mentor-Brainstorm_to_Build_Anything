# Project Mentor — Brainstorm to Build Anything

**The honest design partner that turns messy ideas into an approved, agent-ready knowledge graph — one question at a time.**

Most AI skills jump straight to “here’s a plan” or “here’s the code.” They lose the thread, bury assumptions, and leave you with something you can’t hand to another agent without starting over. Project Mentor does the opposite. It treats your project like a living design document that must stay honest, versioned, and readable by both humans and AIs. Only what you approve becomes binding. Everything else stays provisional until you say yes.

Drop the skill into any AI that accepts custom instructions or skill files. It works for code, systems, businesses, writing, research, trading strategies, 3D models, video, games, hardware, skills themselves — anything you want to design and finish.

---

## What it actually does

Project Mentor runs a structured conversation that builds a **project log** shaped as a knowledge graph:

1. **Capture** — Turn loose notes, half-finished work, or a raw idea into organized modules.
2. **Root** — Lock purpose, success criteria, constraints, and the overall flow.
3. **Map** — Add modules and typed edges (`flows-to`, `depends-on`, `interfaces-with`, …).
4. **Detail** — Fill sections, decisions, acceptance tests, and exact values.
5. **Audit** — Surface contradictions, gaps, and reverse-flowchart blockers as proposed deltas.
6. **Package** — Produce an inheritance document + approved log + manifest + director brief that any other AI or agent can continue from.
7. **Build or hand-off** — Generate working artifacts yourself or hand clean prompts to other agents.

The log is written for an LLM reader first. A director (you, or another AI) can turn it into precise prompts without re-explaining the whole project.

---

## Standout features other skills usually miss

| Feature | Why it matters |
|---------|----------------|
| **Reverse flowchart** | Shows what must exist *before* something else can be built. Most plans only show the forward path; this one reveals the real build order and the blockers. |
| **Knowledge graph with typed edges** | Modules aren’t a flat list. Dependencies, interfaces, and flows are explicit so both you and later agents can see the structure. |
| **One decision question at a time** | Highest-leverage question only. No wall of options. Keeps momentum without decision fatigue. |
| **Approved deltas only** | Nothing changes the binding log unless you explicitly approve it. Working notes stay separate. No silent drift. |
| **Inheritance packages** | A clean hand-off document + approved log + manifest. Another AI (or a different session of the same AI) can pick up exactly where you left off without re-interviewing you. |
| **Work-in-progress intake** | Drop in a half-built project. It diagnoses, condenses, fixes gaps, and finishes instead of forcing you to start over. |
| **Domain modes on demand** | Ready modes for Writing, Research & Science, Trading & Quant, 3D & Mesh, Video & YouTube, Systems Designer, Venture, Hardware, Creative Media, plus a Domain Creator for anything else. |
| **Honest pushback** | It will tell you when something won’t work, contradicts itself, or is risky — and offer a fix. You still decide. |
| **Plain-text, tool-agnostic** | Works in any AI. Tool and product names inside the skill are examples, never dependencies. |

---

## How it compares

Most project or planning skills fall into a few patterns:

- **Single-shot planners** — Give them a prompt, get a big plan back. Hard to revise piece-by-piece, easy for assumptions to hide, and the output usually can’t be handed to another agent cleanly.
- **Chat-memory approaches** — Rely on the conversation history. Context drifts, earlier decisions get lost or contradicted, and resuming later is unreliable.
- **Code-first generators** — Jump to implementation. Great for small scripts, weak at design integrity, scope control, or multi-module work that needs to stay consistent.
- **Generic “brainstorm with me” prompts** — Fun in the moment, but produce no durable, structured artifact you can audit or hand off.

Project Mentor is built for the middle ground that most skills skip: a durable, versioned, agent-readable design log that stays honest under revision and can be continued by any AI. The reverse flowchart, approved-only deltas, and inheritance packages are the pieces that make the difference when a project is larger than one chat or needs to move between tools and agents.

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

## Files

| File | What it is |
|------|------------|
| [`Project_Mentor-Skill-v01.03.18.md`](Project_Mentor-Skill-v01.03.18.md) | Full skill (v01.03.18). Recommended for real projects. |
| [`Project_Mentor-Lite-v01.01.02.md`](Project_Mentor-Lite-v01.01.02.md) | Lite skill (v01.01.02). Same core rules and log format. |
| [`Project_Mentor_MindMap_v01.03.18.html`](Project_Mentor_MindMap_v01.03.18.html) | Interactive mind map of the full skill structure. [View it rendered](https://htmlpreview.github.io/?https://raw.githubusercontent.com/KingofNothing07/Project_Mentor-Brainstorm_to_Build_Anything/main/Project_Mentor_MindMap_v01.03.18.html) or download and open in a browser. |
| [`LICENSE`](LICENSE) | MIT License. |


---

## See the mind map

The skill can build an interactive mind map of a project log (modules, edges, and structure). Here is an example of the full skill structure itself:

**[Open the interactive mind map](https://htmlpreview.github.io/?https://raw.githubusercontent.com/KingofNothing07/Project_Mentor-Brainstorm_to_Build_Anything/main/Project_Mentor_MindMap_v01.03.18.html)**

GitHub shows the HTML source by default. The link above renders it so you can explore the map.

If the preview doesn’t load, download [`Project_Mentor_MindMap_v01.03.18.html`](Project_Mentor_MindMap_v01.03.18.html) and open it in any browser — it’s fully self-contained.

---

## License

MIT — free to use, modify, and share. See [LICENSE](LICENSE).

Improvements that stay true to the stance (honest, one-question-at-a-time, approved-only, agent-ready) are welcome.

---

*One approved step at a time. A design you can hand to any AI.*
