# Nords

> **Figma for knowledge graphs.** A visual workspace where teams build, manage, and navigate structured knowledge — and where AI agents become true collaborators, not just chatbots.

---

## What is Nords?

Nords is **the simplest way to build and work with a knowledge graph.** If you can use Figma, you can use Nords.

Drag cards onto a canvas. Draw connections between them. Define what types of things exist in your world — features, people, milestones, decisions — and what relationships matter. That's it. You've just built a knowledge graph, and you didn't write a single line of code.

But here's what makes Nords different from a whiteboard: **everything you create is structured, queryable, and AI-ready.** Your visual canvas is backed by a real typed graph with schemas, relationships, and rules. Switch views and the same knowledge instantly rearranges — a kanban board, a dependency map, a heatmap filtered by role. Every view is a different lens on the same living data.

**Why this matters:** The next leap in AI isn't a better model — it's giving AI better knowledge to work with. Today's AI reads flat documents and guesses at context. Nords gives AI a *structured world* it can navigate — with a sense of where it is, what's complete, what's blocked, and what to do next. The result isn't just smarter answers — it's an AI that can genuinely *collaborate* with you inside the same workspace.

Nords is where **humans and AI meet on the same canvas** — seeing the same knowledge, working the same problems, building understanding together.

---

## The Problem

Knowledge is the most valuable thing a team produces — and every tool they use throws the structure away.

Spreadsheets capture rows but erase the relationships between them. Notion captures prose but not typed schemas. Jira captures tickets but not the topology that connects them. **The result: knowledge that's technically stored but practically inaccessible** — trapped in formats that neither humans nor AI can truly navigate.

And the AI gap is even wider. When today's AI assistants interact with your project data, they receive a static text dump. No sense of position. No concept of what's complete versus incomplete, what's blocked versus ready, or what matters most to the person asking. They can summarize, but they can't *orient.* They can answer questions, but they can't *collaborate.*

Meanwhile, knowledge graphs — the data structure that *could* solve this — remain locked behind technical barriers. Building one requires a developer. Querying one requires a query language. Working with one day-to-day? Not realistic for most teams.

**Nords exists to break that barrier.** It makes the power of a structured knowledge graph as simple as dragging a card across a canvas — and opens that same graph to AI agents as a navigable, session-aware world they can reason about and act within.

---

## The Solution

Nords solves this with four core ideas — each one simple on its own, transformative together.

### 1. Visual-First Graph Building

You don't learn a query language. You don't configure a database. You **drag cards onto a canvas and draw lines between them.** Define your own vocabulary — what types of things exist (Features, People, Bugs, Milestones) and what kinds of relationships connect them (Blocks, Owns, Depends On). Nords handles the schema, the structure, and the rules behind the scenes.

**The experience feels like a design tool. The output is a production-grade knowledge graph.**

### 2. One Graph, Many Views

Every relationship in Nords carries meaning — not just "A connects to B" but *how far along* that relationship is. A feature's status, a task's priority, a milestone's progress — all encoded as a simple value that drives every view automatically.

- **Canvas View** — freeform spatial layout, like a whiteboard with superpowers
- **Board View** — kanban columns, generated from any relationship type
- **Persona Lens** — a role-filtered heatmap that shows what matters most to *you*
- **Goal Map** — a dependency graph of objectives and the work that feeds them

Switch views instantly. No data duplication. No re-entry. The same knowledge, reshaped for the question you're asking right now.

### 3. Role-Based Perspectives

Different roles care about different things. An engineering lead needs blockers and status. A product owner needs business value and dependencies. A designer needs user flows and edge cases.

Nords lets you define **Personas** — named viewpoints with weighted priorities. Activate a persona and the entire graph reweights: what matters surfaces, what doesn't recedes. One workspace serves every stakeholder without anyone stepping on each other's view.

### 4. AI That Navigates, Not Just Responds

When an AI agent connects to Nords, it doesn't receive a data dump — it enters a **session.** It has a position in the graph, a role, and a real-time view of what's around it, what's complete, and what's blocked. At every step, Nords computes a **Horizon** — the answer to *"What should I do next?"*

The AI moves through your knowledge the way a team member would: visiting nodes, filling in gaps, evaluating goals, switching perspectives. It's not generating text about your project — it's **working inside it.**

```mermaid
graph TD
    A["AI connects to your project"] --> B["Nords computes the Horizon"]
    B --> C{"AI decides what to do"}
    C -->|explore| D["Navigate to a related node"]
    C -->|fill gaps| E["Update missing information"]
    C -->|shift perspective| F["Switch to a different role"]
    D --> B
    E --> B
    F --> B
```

---

## Product Features

For a detailed breakdown of every major capability — including user stories, key interactions, and technical details — see the **[[Product Features]]** page.

---

## Documentation

| Page | Description |
|------|-------------|
| [[Product Features]] | PRD-style breakdown of every major capability — Canvas, Board, Personas, Goals, MCP, Chat, Tokens |
| [[MCP Integration]] | Setup, tool reference, session lifecycle, Horizon and Goal Events |
| [[Roadmap]] | Planned features and priorities |
| [[Architecture]] | Stack, data model, canvas engine, subsystem deep-dives |
| [[Development Guide]] | Setup, build, test, contribution workflow |
| [[API Reference]] | REST endpoints and schema |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 19, Vite, React Flow v12, TypeScript |
| Backend | Node.js, Express, TypeScript |
| Database | PostgreSQL (JSONB for dynamic properties) |
| Auth | Firebase Authentication |
| AI | Gemini via Firebase AI Logic |
| Protocol | Model Context Protocol (MCP) SDK |
| Hosting | Firebase App Hosting + Cloud Run |
