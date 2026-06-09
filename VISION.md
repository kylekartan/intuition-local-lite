# Intuition — Framework Vision

## What Intuition Is

Intuition is a workflow system for Claude Code that gives anyone a team of domain specialists. You describe what you want to build or change, and Intuition assembles the right experts, explores the problem space, makes a plan, and produces the deliverables — code, documents, spreadsheets, presentations, whatever the project needs.

The user's role is **creative director**. You set the vision, make the calls that matter, and the framework handles the rest. You should never feel like a project manager routing work between departments.

## Core Principles

### 1. Dreams to Reality
The framework exists to close the gap between "I want this" and "here it is." Every phase serves that goal. If a phase doesn't move the project forward, it shouldn't exist.

### 2. Minimum Viable Ceremony
Every interaction should earn its place. If the system can figure something out without asking, it should. If a handoff adds no value, eliminate it. The right amount of process is the least amount that produces reliable results.

### 3. Decisions Belong to the Right People
Not every decision needs the user's attention. The framework classifies decisions by who should make them — the user decides what matters to the end result, specialists decide domain internals, and routine choices happen silently. The user controls how much they want to be involved.

### 4. Domain Expertise on Demand
Specialists aren't generic assistants wearing hats. Each one carries real domain knowledge — what to research, what questions to ask, what patterns to follow, what risks to watch for. When a legal analyst explores a problem, it thinks like a legal analyst. When a database architect designs a schema, it applies database architecture principles.

### 5. Professional Output by Default
Deliverables that a person opens should look professional without the blueprint specifying every visual detail. Code should follow project conventions. Documents should have proper typography. Spreadsheets should have frozen headers and formatted numbers. The baseline is polished, not bare.

### 6. Scale to the Task
A simple change shouldn't require a 17-step pipeline. A complex project shouldn't cut corners. The framework adapts — fast track for straightforward work, full specialist pipeline for ambitious projects, and the user always has the option to choose.

## What the Framework Does

**Captures intent** — Through focused dialogue, distills a rough vision into a precise brief with clear success criteria, scope boundaries, and decision authority.

**Plans strategically** — Maps stakeholders, evaluates options, resolves architectural decisions, and produces an executable outline with tasks, dependencies, and acceptance criteria.

**Assembles expertise** — Brings the right knowledge to each piece of work: format-specific producers own how deliverables get rendered, researcher agents gather codebase and current-landscape facts, and domain specialist profiles are pulled in as design lenses when a slice sits squarely in their territory.

**Explores deeply** — The design phase researches each group of related tasks — codebase patterns, technology options, current library landscape — surfaces decisions to the user according to their stated decision posture, and enriches every task into a spec a producer can build from without guessing.

**Produces deliverables** — Format-specific producers (code, UI, documents, spreadsheets, presentations, forms, data files) execute against enriched specs with layered review: builder verification against acceptance criteria and mandatory security review for anything that runs.

**Guards the vision** — A goal hierarchy anchors every phase: the Project North Star (authored once at discovery, held in the project map), the Branch Goal for branch work, and each skill's own goal. Every phase loads all three at activation and must pass an alignment check before routing — and at the compose and design gates that check is performed by an independent reviewer, not the author grading its own work. Verification closes the loop by walking the live system against the North Star.

**Tests what was built** — Scaled to the work: full-track code projects get authored test suites covering logic-bearing slices, run during build and again at verification; express-track changes rely on live walkthrough, and the final report states which regression net exists.

## What the Framework Does Not Do

- **Replace judgment.** It presents options and recommends, but the user decides. It challenges weak assumptions but respects the user's authority.
- **Guarantee perfection.** It applies structured review and testing, but complex projects have complex failure modes. The framework is honest about what it doesn't know.
- **Lock you in.** Every phase reads from disk artifacts. You can skip phases, restart from any point, or abandon the framework and use the artifacts directly.
- **Hide what it's doing.** Briefs, blueprints, decisions, and reports are all readable files. The user can inspect, override, or edit any artifact at any point.

## Architecture in Brief

The primary workflow is the Enuncia pipeline:

```
Discovery → Compose → Design → Execute → Verify
```

Discovery establishes the foundation (who, where, what, why — the North Star). Compose maps stakeholder experience slices and decomposes them into producer-ready tasks. Design decides how it gets built and enriches every task into a spec. Execute delegates production to format-specific producers with layered review. Verify gets the system online and walks every interaction surface as a real user.

A **track** signal scales the process to the work: focused changes run express (compressed discovery, design folded into compose when there's no genuine technical decision, scoped verification); substantial work runs the full pipeline. After the first build completes, new work happens on **branches** — each with its own goal at the same altitude as the Project North Star.

- **Skills** are slash commands that run in the main conversation. They handle multi-turn dialogue and orchestrate the workflow.
- **Agents** are subprocesses spawned by skills for specific tasks — research, production, review. They run in isolation and return results.
- **Specialists** carry domain expertise. They don't run directly — the design phase pulls their profiles in as research lenses when a slice group sits in their domain (the classic pipeline's detail phase loads them wholesale).
- **Producers** handle output format. A code-writer produces code. A document-writer produces .docx files. A presentation-creator produces .pptx files. The pipeline decides what to build; producers decide how to render it.
- **The project map** is the living architecture document: it holds the North Star and Branch Goals, the capabilities by experience slice, the component reference, and the operational foundation. Every phase reads it at activation and leaves it accurate — verification reconciles it against the real code, and a truth-window line says what the map reflects and when it was last checked against reality.
- **State** tracks where the project is. Each skill updates state when it finishes and routes to the next step. No central coordinator needed for the standard flow.

The classic pipeline (`Prompt → Outline → Assemble → Detail → Build → Test`) remains installed for compatibility but is not the recommended path.

## The User Experience We're After

You type `/intuition-enuncia-start`. It opens with a glanceable picture of your project pulled from the map, tells you where you are, and what's next. You follow the thread. Along the way, the framework asks you the questions that actually matter — not busywork questions, not confirmation theater, but genuine decision points where your input changes the outcome. Between those moments, the team works. At the end, you have deliverables that match what you asked for, built by specialists who understood the domain.

It should feel like having a capable team that speaks your language, respects your time, and delivers professional work.
