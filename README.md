# 🤖💻 BMCC AI Engineering — January 2027

Welcome to the **CUNY BMCC AI Engineering** class hub! This repository is our student-facing home for the course calendar, slides, recordings, resources, assignments, and links to live coding demos.

Like the [TTP Winter 2026 AI course hub](https://github.com/fterdal/ttp-winter-2026-ai), this repository is a course resource index—not the application source code.

We will learn two connected approaches:

1. **AI-assisted software engineering:** collaborate with coding agents to understand existing code, plan changes, review generated work, test behavior, and publish verified commits.
2. **AI-powered application development:** integrate models into applications safely using relevant source data, backend controls, validated responses, and failure handling.

Throughout the course, we'll build **[CampusConnect](https://github.com/monterojavier/campusconnect)**, a Colleges/Campuses app that grows during live coding. It begins with basic CRUD features and develops gradually.

**Dates:** January 4–25, 2027 · 15 sessions · 57 hours · No class on January 18 (MLK Day).

> **How this repo grows:** Materials are posted as they become student-ready. Instructor notes, unpublished solutions, and assessment answers are not published here. Links that are not posted yet are not assumed to be available.

## 📌 Start here

- **Course application:** [CampusConnect](https://github.com/monterojavier/campusconnect) — the separate live-coded app repository.
- **Recommended setup:** Git, a GitHub account, Node.js 20+, VS Code or another code editor, and a terminal.
- **AI tools:** The instructor will demonstrate an approved coding agent when available. The initial CampusConnect app does not need a paid subscription or an API key.
- **Class communication:** The instructor will announce the designated channel and submission process.

### Our engineering principles

- **🧑‍💻 Human ownership.** You are responsible for code you deliver, even when an agent proposed it.
- **🧪 Verification.** Run tests, inspect behavior, and include at least one negative case.
- **🔐 Safety.** Keep credentials and private information out of prompts and repositories; enforce permissions in code.
- **🔎 Accuracy.** Use the real repository and application data. Do not invent routes, records, or test outcomes.
- **📝 Communication.** Explain what changed, what you observed, and what remains uncertain.

## 🗓️ Course calendar

Lessons are primarily instructor-led with live demonstrations, questions, and optional code-along. The CampusConnect repository will be updated as each day's work is reviewed and verified.

### Week 1 — Foundations · January 4–8

| Date | Lesson | Live coding / key outcome |
| --- | --- | --- |
| **Mon, Jan 4** | AI Fundamentals & Prompt Engineering | Inspect the CRUD starter, manually implement a college update route, compare an AI agent's suggestions, and test positive/negative cases. |
| **Tue, Jan 5** | Context Engineering | Explore repository context, create `CONTEXT.md` together, and design skills and marketplace features. |
| **Wed, Jan 6** | Harness Engineering | Create `AGENTS.md` / `CLAUDE.md` live, set agent boundaries, and trace an AI Campus Advisor backend. |
| **Thu, Jan 7** | Loop Engineering | Work with test feedback, bounded retries, and structured-output validation. |
| **Fri, Jan 8** | Graph Engineering | Model the Campus Advisor workflow with successful and failure paths. |

[Week 1 slides](./slides/) · [Assignments](./assignments/) · [Demos](./demos/)

### Week 2 — Extensions and integrations · January 11–15

| Date | Lesson | Live coding / key outcome |
| --- | --- | --- |
| **Mon, Jan 11** | Plugins — Day 1 | Explore reusable agent capabilities and their permission boundaries. |
| **Tue, Jan 12** | Plugins — Day 2 | Design and test a reusable engineering workflow. |
| **Wed, Jan 13** | MCPs & Connectors — Day 1 | Explain MCP host/client/server roles and specify a read-only campus lookup. |
| **Thu, Jan 14** | MCPs & Connectors — Day 2 | Test campus lookup, schema validation, and denied writes. |
| **Fri, Jan 15** | PStack — 24 Principles | Apply selected engineering principles to a verified improvement. |

[Week 2 slides](./slides/) · [Assignments](./assignments/) · [Demos](./demos/)

**Mon, Jan 18:** No class — Martin Luther King Jr. Day.

### Week 3 — Verification, assessments, capstone · January 19–22

| Date | Lesson | Live coding / key outcome |
| --- | --- | --- |
| **Tue, Jan 19** | Codex & Playwright | Use a coding agent and verify a real browser flow, including a failing regression. |
| **Wed, Jan 20** | Engineering Assessment — Day 1 | Complete a scoped implementation, show tests, and explain decisions. |
| **Thu, Jan 21** | Engineering Assessment — Day 2 | Evaluate AI answers and fix a bounded safety or validation issue. |
| **Fri, Jan 22** | Capstone — Day 1 | Scope and begin one small CampusConnect improvement. |

### Week 4 — Demo day · January 25

| Date | Lesson | Live coding / key outcome |
| --- | --- | --- |
| **Mon, Jan 25** | Capstone — Day 2 & Demo | Finish a working improvement, show actual tests, explain AI assistance, and describe limitations. |

## 📚 Class materials

- **[Slides](./slides/)** — student-ready decks or links to published presentations.
- **[Assignments](./assignments/)** — task requirements, submission instructions, and announced deadlines.
- **[Demos](./demos/)** — links to verified CampusConnect commits, pull requests, and lesson checkpoints.
- **[Recordings](./recordings/)** — class recording links if recording and sharing are approved.
- **[Resources](./resources/)** — reference documentation, readings, and other approved materials.

## ✅ Submitting and verifying work

Follow each assignment's instructions. Generally, engineering evidence should explain the intended behavior, actual tests run, one negative or unsupported case, where AI helped, what you independently verified, and a known limitation.

**Deadlines and submission links:** Announced with individual assignments. Do not assume a due date unless it is published.

---

*This class hub is updated as the course progresses. We'll build software together—one verified change at a time.*
