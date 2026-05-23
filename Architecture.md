# Architecture

> An overview of how Nords is structured — the stack, data model, and key subsystems.

---

## Stack

| Layer | Technology | Notes |
|-------|-----------|-------|
| Frontend | React 19, Vite, TypeScript | Strict mode, `noUnusedLocals` |
| Graph Canvas | React Flow v12 | Custom nodes, edge physics, semantic zoom |
| Backend | Node.js, Express, TypeScript | REST API + MCP server |
| Database | PostgreSQL | JSONB for dynamic property schemas |
| Auth | Firebase Authentication | Google sign-in, email verification |
| AI | Gemini (via Firebase AI Logic) | Multi-model: 2.0 Flash, 2.5 Flash, 2.5 Pro |
| Protocol | MCP SDK (`@modelcontextprotocol/sdk`) | stdio transport |
| Hosting | Firebase App Hosting + Cloud Run | CI/CD via GitHub Actions |

---

## Repository Layout

```
nords/
├── client/          # React frontend (Vite)
│   └── src/
│       ├── components/
│       ├── context/     # LensContext, TypeRegistryContext, AuthContext
│       ├── hooks/       # useProjectGraph, useDrawerEntity, useCameraFly …
│       └── utils/
├── server/          # Express API + MCP server
│   └── src/
│       ├── repositories/  # Data access layer (nords, connections, sessions …)
│       ├── routes/        # REST API endpoints
│       ├── lib/           # toolDispatch, goalEvaluator, horizon …
│       └── mcp-server.ts  # MCP stdio adapter
└── docs/
    └── wiki/        # This documentation
```

---

## Data Model

*See the [[API Reference]] page for the full schema. A high-level overview:*

```mermaid
erDiagram
    Project ||--o{ NordType : defines
    Project ||--o{ ConnectionType : defines
    Project ||--o{ Nord : contains
    Project ||--o{ Connection : contains
    Project ||--o{ Persona : has
    Project ||--o{ Goal : has
    NordType ||--o{ Nord : types
    ConnectionType ||--o{ Connection : types
    Nord ||--o{ Connection : "source / target"
    Persona ||--o{ MentalModel : has
    Persona ||--o{ CategoryWeight : has
    CategoryWeight }o--|| ConnectionType : weights
    Goal ||--o{ GoalProperty : binds
    Goal ||--o{ GoalEdge : "requires (DAG)"
```

---

## Key Subsystems

### Spatial Canvas Engine
Built on React Flow v12. Custom node types:
- `NordNode` — standard record card with handles
- `GoalNode` — circle node for goals lens
- `PersonaCenterNode` — avatar at radial centre
- `PersonaZoneNode` — concentric weight rings

Semantic zoom tiers (`micro` / `meso` / `macro`) are applied via `data-zoom-tier` on `<html>` and drive CSS rules for showing/hiding detail.

### Lens System
`LensContext` holds the active lens mode (`canvas | board | persona | goals`) and all related state (active connection type, active persona, hidden types). `GlobalDock` writes to it; canvas components read from it.

### MCP Tool Dispatch
`server/src/lib/toolDispatch.ts` routes all MCP tool calls through a single typed handler. Each tool validates its arguments with Zod and calls the appropriate repository. The `ToolContext` carries `sessionId`, `projectId`, `mcpMutable`, and `mcpCaptureData` flags.

### Goal Evaluator
After every `nords_update_session_nord` call, the goal evaluator checks whether any bound properties have crossed their completion threshold. It emits `goal_events` (achieved, blocked, prerequisite_unblocked, session_terminated, exclusion_triggered).

### Session Horizon
Computed server-side per tool call. Combines:
- Current nord + its completion status
- Connected nords weighted by active persona's `CategoryWeight` map
- Incomplete required properties
- Active goal states

---

*This page is a placeholder — full architecture diagrams and deep-dive subsystem docs coming soon.*
