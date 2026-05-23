# Nords

> A spatial graph engine that makes structured knowledge navigable — by humans through multiple visual lenses, and by AI agents through the Model Context Protocol.

---

## What is Nords?

Nords is a workspace where domain knowledge lives as a **typed graph**. You define the kinds of things in your domain (Nord Types — like Feature, Bug, Person, Milestone), the kinds of relationships between them (Connection Types — like Blocks, Assigned To, Status), and the properties each carries. The result is a structured, schema-aware knowledge graph that can be viewed, filtered, and navigated from multiple angles simultaneously.

Every project is its own ontology. The same underlying graph can be rendered as a freeform spatial canvas, a kanban board, a persona-weighted heatmap, or a goal dependency map — each lens answers a different question without duplicating or flattening the data.

---

## The Problem

Teams build rich, structured knowledge every day — then store it in tools that throw the structure away.

A spreadsheet captures rows but loses the relationships between them. Notion captures prose but not typed schemas. Jira captures tickets but not graph topology. None of them offer a way for an AI assistant to *navigate* the knowledge — to understand where it is in the structure, what's connected, what's complete, and where to go next.

Today, when an AI interacts with your project data, it receives a static text dump. It has no concept of position, direction, or progress. It can't tell which nodes are incomplete, which relationships are weighted more heavily for a given role, or which goals are blocked by missing prerequisites.

**Nords exists to close that gap.** It gives structured knowledge a shape that both humans and AI agents can traverse — with typed schemas that define completeness, a spectrum system that encodes progression, persona lenses that encode perspective, and a session-based protocol that gives AI a sense of place.

---

## How It Solves It

Nords introduces four mechanisms that make a knowledge graph AI-navigable:

### 1. Typed Schemas with Completeness

Every Nord has a type, and every type defines a **property schema** — the fields that matter, their data types, and which are required. A nord is **complete** when all its required properties have values. This gives both humans and AI a concrete, computable definition of "done" at the node level.

```
NordType "Bug" → required: [Priority, Severity, Steps to Reproduce]
Nord "Login crash" → properties: { Priority: "High", Severity: null }
→ Status: INCOMPLETE (Severity is missing)
```

### 2. The Spectrum System

Connections carry a `distance_x` value (0.0–1.0) that maps to **stage labels** defined on the Connection Type. A "Status" connection type might define stages like `Backlog → To Do → In Progress → Review → Done`. Setting `distance_x: 0.5` places the connected nord in "In Progress."

This single value drives multiple views:
- **Board View** renders it as a **column** (kanban)
- **Spectrum View** renders it as a **slider position** (continuous)
- **Graph View** ignores it (spatial layout is manual)

The result: relationships encode *progression*, not just existence.

### 3. Persona-Weighted Navigation

A Persona is a viewpoint configuration — a role like "Engineering Lead" or "Product Owner" — with a background, motivation, voice, and per-connection-type **category weights** (−100 to +100). When a persona is active, the graph is reweighted: high-weight connection types surface their connected nords more prominently, low-weight types recede.

This means the same graph serves an engineering lead (who cares about blockers and status) and a product owner (who cares about business value and dependencies) without either needing a separate workspace.

### 4. The Session Horizon

When an AI agent connects via MCP, it operates in a **session** — a stateful walk through the graph. At every step, the server computes a **Horizon**: the agent's current position, the persona-weighted neighbors, which required properties are unfilled, and which goals are blocked or achievable.

The Horizon is the answer to *"What should I do next?"* — and it updates after every traversal or property update.

```mermaid
graph TD
    A["Agent calls nords_get_briefing"] --> B["Server returns Horizon"]
    B --> C{"Agent acts"}
    C -->|traverse| D["nords_traverse_connection → new position, new Horizon"]
    C -->|collect data| E["nords_update_session_nord → goal evaluation, updated Horizon"]
    C -->|switch role| F["nords_switch_persona → reweighted Horizon"]
    D --> C
    E --> C
    F --> C
```

---

## What's in the Box

### Spatial Canvas
Freeform graph layout built on React Flow v12. Nodes are cards with typed properties; edges are styled by connection type (solid, dashed, dotted) with directional arrows. Semantic zoom tiers (`micro` / `meso` / `macro`) show or hide detail as you zoom in and out.

### Board View
Kanban columns generated from a connection type's stage labels. Drag a card between columns to update its `distance_x`. Switch which connection type drives the board to see the same nords organized by Status, Priority, Ownership, or any other relationship.

### Persona Lens
A radial heatmap centered on the active persona's avatar. Nords orbit at distances determined by category weights — heavily weighted connection types pull their nords closer to the center. A quick way to see what matters most to a given role.

### Goals
First-class entities with their own DAG canvas (circles = goals, rectangles = nords). Goals bind to nord properties — when the bound values are filled, the goal is achieved. Goals support:
- **Prerequisites** — directed edges forming a dependency chain
- **Exclusion groups** — achieving one goal cancels its siblings
- **Session termination** — a goal can end the MCP session when achieved

### MCP Server
A native Model Context Protocol server (`server/src/mcp-server.ts`) exposing 20+ tools across three tiers: read-only (graph, dictionary, goals), session (traverse, update, visit, switch persona), and mutable (create/update/delete nords and connections — gated by a project flag). See **[[MCP Integration]]** for the full tool reference.

### Preview Chat
Built-in AI chat wired to the project's MCP tools. Supports session management (save, load, reset), model switching (Gemini 2.0 Flash, 2.5 Flash, 2.5 Pro), and a **Dev Mode** inspector showing the assembled system prompt, tool call timeline, session state, and token metrics.

### Access Tokens
Per-project tokens for external MCP clients. SHA-256 hashed, shown once on creation, revocable from Project Settings.

---

## Documentation

| Page | Description |
|------|-------------|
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
