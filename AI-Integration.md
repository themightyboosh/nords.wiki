# AI Integration (MCP Server)

> A session-based Model Context Protocol server that gives AI agents a sense of place, progress, and purpose — transforming them from text generators into graph-navigating collaborators.

---

## Overview

Nords exposes its entire knowledge graph to AI agents through a native **Model Context Protocol (MCP) server.** This isn't a read-only API or a data dump — it's a session-based protocol that gives the AI a *sense of place.*

When an AI agent connects, it enters a **session.** It has a position in the graph, an active persona, and a live **Horizon** — a real-time view of what's nearby, what's incomplete, what's blocked, and what goals are within reach. The agent navigates the graph the way a team member would: moving between nodes, filling in gaps, switching perspectives, and working toward objectives.

The result is an AI that doesn't just answer questions about your project — it **works inside it.**

---

## User Stories

- **As a product team,** I want to connect an AI assistant to our project graph so it can help fill in missing specs, identify blocked goals, and suggest next steps — without us having to manually brief it every time.
- **As a developer,** I want to connect my IDE's AI agent to Nords so it understands the project structure, priorities, and what I should work on next.
- **As a knowledge manager,** I want an AI to autonomously walk through our knowledge base, identify gaps, and surface incomplete nodes for human review.
- **As a project admin,** I want to control whether AI agents can only read the graph or also create and modify data, so I can manage risk.
- **As an integration builder,** I want any MCP-compatible client (Claude, Cursor, custom agents) to connect to Nords using a standard protocol and per-project tokens.

---

## Key Capabilities

| Capability | Description |
|------------|-------------|
| **20+ MCP tools** | Three tiers: **read-only** (graph queries, dictionary, goals), **session** (traverse, visit, update, switch persona), and **mutable** (create/update/delete nords and connections). |
| **Tiered access control** | Mutable tools are gated by a project-level flag. Project admins decide whether AI agents can modify the graph or only navigate it. |
| **Session-based navigation** | The AI operates in a stateful session with a current position, active persona, and visited-node history — not a stateless query interface. |
| **Horizon computation** | At every step, the server computes what's around the agent, what's incomplete, and what goals are actionable — the AI's real-time situational awareness. |
| **Goal-driven workflows** | AI sessions can be scoped to specific goals. The session ends when the goal is achieved, enabling focused, objective-driven automation. |
| **Persona inheritance** | When the AI switches persona, it inherits the persona's weights, voice, and motivation — reshaping both its priorities and communication style. |
| **External client support** | Any MCP-compatible client can connect using per-project access tokens. See [[Access Tokens]]. |

---

## Key Interactions

### AI Session Lifecycle

```mermaid
graph TD
    A["Agent connects via MCP"] --> B["Server initializes session"]
    B --> C["Agent receives briefing + initial Horizon"]
    C --> D{"Agent decides next action"}
    D -->|explore| E["Traverse to a connected node"]
    D -->|fill gaps| F["Update missing properties"]
    D -->|shift view| G["Switch to a different persona"]
    D -->|check progress| H["Evaluate goal status"]
    E --> I["Horizon recomputes"]
    F --> I
    G --> I
    H --> I
    I --> D
    D -->|goal achieved| J["Session terminates"]
```

### The Horizon Object

Every time the AI acts, the server returns an updated **Horizon** containing:

| Field | Description |
|-------|-------------|
| **Current position** | The nord the agent is currently visiting |
| **Persona** | The active persona and its category weights |
| **Neighbors** | Connected nords, weighted by the active persona's priorities |
| **Incomplete properties** | Required fields on the current nord that have no value |
| **Goal status** | Which goals are blocked, achievable, or achieved — and what's needed to advance them |
| **Visited history** | Which nodes the agent has already visited in this session |

### Tool Tiers

| Tier | Tools | Access |
|------|-------|--------|
| **Read-only** | `nords_get_graph`, `nords_get_dictionary`, `nords_get_goals`, `nords_get_horizon`, `nords_query_nords`, `nords_get_connections` | Always available |
| **Session** | `nords_traverse_connection`, `nords_visit_nord`, `nords_update_session_nord`, `nords_switch_persona`, `nords_reset_session` | Available in active sessions |
| **Mutable** | `nords_create_nord`, `nords_update_nord`, `nords_delete_nord`, `nords_create_connection`, `nords_update_connection`, `nords_delete_connection` | Gated by project flag |

---

## Technical Notes

- Server implementation: `server/src/mcp-server.ts`
- Full tool reference and detailed schema: see [[MCP Integration]]
- Session state is maintained server-side; clients are stateless.
- Horizon computation runs on every tool call that changes position, properties, or persona.
- Mutable tool access is controlled via a per-project boolean flag in project settings.
- Access token authentication is checked before any tool execution. See [[Access Tokens]] for token management.
