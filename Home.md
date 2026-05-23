# Nords

> A spatial graph engine for structured thinking — with an MCP interface so AI agents can navigate your knowledge the same way humans do.

---

## What is Nords?

Nords is a **graph-based workspace** where everything is a node (**Nord**) connected by typed relationships (**Connections**). Unlike flat lists or kanban boards, Nords keeps the *structure* of your domain — who owns what, what blocks what, what stage things are in — visible and navigable at all times.

Every project in Nords is a living **ontology**: you define the types of things that exist in your domain, the kinds of relationships between them, and the properties that matter. The result is a graph you can view as a spatial canvas, a board, a spectrum, or a goal map — depending on what question you're trying to answer.

```mermaid
graph LR
    A[Nord Types] -->|define schema for| B[Nords]
    C[Connection Types] -->|define schema for| D[Connections]
    B -->|linked by| D
    E[Personas] -->|weight & filter| D
    F[Goals] -->|evaluate completeness of| B
    G[MCP Agent] -->|reads & navigates| B
    G -->|traverses| D
```

---

## The Problem

Modern teams produce enormous amounts of structured information — but store it in places that treat structure as an afterthought.

| Tool | What it loses |
|------|---------------|
| Spreadsheets | Relationships between rows |
| Docs / Notion | Machine-readability and typed schemas |
| Jira / Linear | Graph topology — how things *connect* |
| Wikis | Dynamic, session-aware context |

The deeper problem: **AI assistants have no way to navigate your knowledge**. They get a flat text dump — a static snapshot — with no sense of where they are in the structure, where they should go next, or what counts as "done."

Nords solves this by making your knowledge graph **AI-navigable**:

- Nodes have **typed schemas** with required fields — so agents know what's complete
- Connections carry **direction and spectrum position** — so agents know relationships, not just links
- **Personas** weight the graph differently per role — so the same graph serves multiple viewpoints
- The **MCP server** exposes all of this as tools — so any compatible AI can navigate it as a session

---

## Core Features

### 🗂️ Typed Graph Model
Define your own **Nord Types** (e.g. Feature, Bug, Person, Milestone) and **Connection Types** (e.g. Blocks, Assigned To, Status). Each type carries a property schema, visual style, and — for connections — a spectrum of named stages.

### 📐 Four Spatial Lenses
Switch between views without changing the underlying graph:
- **Canvas** — freeform spatial layout with edge lines
- **Board** — Kanban columns driven by `distance_x` on connections
- **Persona** — radial heatmap weighted by the active persona's category priorities
- **Goals** — DAG canvas showing goal chains, prerequisites, and exclusion groups

### 🎭 Personas
Personas are AI lens configurations. Each persona has a background, motivation, voice, temperature setting, and per-connection-type **category weights** (−100 to +100). Switching persona changes which edges are emphasised and how the MCP horizon is calculated.

### 🎯 Goals
Goals are first-class entities in Nords — not just labels. Each goal can:
- Require prerequisite goals to be met first (DAG edges)
- Bind to Nord property values that signal completion
- Terminate a session when achieved
- Belong to an exclusion group (completing one cancels the others)

Goals are managed in a spatial canvas (circles = goals, rectangles = nords) and configured via a side-panel drawer.

### 🤖 MCP Integration
Nords ships a native **Model Context Protocol (MCP) server** that exposes the full project graph as AI tools. Any MCP-compatible client (Claude Desktop, Cursor, Antigravity, etc.) can connect to a Nords project and:
- Navigate the graph via `nords_traverse_connection`
- Collect and persist structured data via `nords_update_session_nord`
- Evaluate goal completion in real time
- See a persona-weighted **Horizon** — what's nearby, what's incomplete, what to do next

See the **[[MCP Integration]]** page for full setup and tool reference.

### 💬 Preview Chat
Built-in AI chat interface connected to the current project's MCP graph. Includes:
- Session management (save, reset, load)
- Model switching (Gemini 2.0 Flash, 2.5 Flash, 2.5 Pro)
- **Dev Mode** — side-by-side view of the assembled system prompt, tool call timeline, session state, and token usage

### 🔑 Access Tokens
Per-project access tokens for external MCP clients. Tokens are SHA-256 hashed, shown once on creation, and can be revoked at any time from Project Settings.

### 📊 Analytics
Session-level analytics: traversal counts, top-visited nords, session durations, and completion rates — available via both the UI and the `nords_get_analytics` MCP tool.

---

## Documentation

| Page | Description |
|------|-------------|
| [[MCP Integration]] | Connecting external AI clients, tool reference, session lifecycle |
| [[Roadmap]] | Planned features and priorities |
| [[Architecture]] | Stack, data model, canvas engine |
| [[Development Guide]] | Setup, build, test, and contribution workflow |
| [[API Reference]] | REST endpoints and schema |

---

## Tech Stack (Quick Reference)

| Layer | Technology |
|-------|-----------|
| Frontend | React 19, Vite, React Flow v12, TypeScript |
| Backend | Node.js, Express, TypeScript |
| Database | PostgreSQL (JSONB for dynamic properties) |
| Auth | Firebase Authentication |
| AI | Gemini via Firebase AI Logic |
| Protocol | Model Context Protocol (MCP) SDK |
| Hosting | Firebase App Hosting + Cloud Run |
