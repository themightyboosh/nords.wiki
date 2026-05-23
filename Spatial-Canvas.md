# Spatial Canvas

> The primary workspace — an infinite, freeform graph canvas where every card is a live data object and every line is a typed, directional relationship.

---

## Overview

The Spatial Canvas is where users build and explore their knowledge graph visually. Think of it as an infinite whiteboard where every sticky note is a structured, schema-backed data object and every line drawn between them is a typed, directional relationship with real meaning.

This is the default view when opening a project, and the surface where most graph-building happens. Users drag cards onto the canvas, draw connections between them, and spatially organize their domain — no code, no query language, no configuration files.

---

## User Stories

- **As a project manager,** I want to lay out features, dependencies, and team members on a visual canvas so I can see the full picture of my project at a glance.
- **As a new team member,** I want to zoom out and see the high-level structure of a project, then zoom into a specific area to understand the details.
- **As a knowledge architect,** I want to drag cards and draw connections between them without writing any code, so I can model complex domains visually.
- **As a designer,** I want to spatially group related concepts together so the layout itself communicates structure and meaning.
- **As an executive,** I want to zoom out to the macro level and see the overall topology of a project without being overwhelmed by detail.

---

## Key Capabilities

| Capability | Description |
|------------|-------------|
| **Card-based nodes** | Every node renders as a rich card showing its type, name, and key properties. Cards are the primary unit of interaction — click to inspect, double-click to edit. |
| **Typed edges** | Connections are styled by type — solid, dashed, or dotted lines with directional arrows — making relationship semantics visible at a glance. |
| **Semantic zoom** | Three zoom tiers (`macro` → `meso` → `micro`) progressively reveal detail. Zoomed out, you see clusters and topology. Zoomed in, you see full property sheets and inline editing. |
| **Drag-to-connect** | Draw new connections by dragging from one card's handle to another. The connection type is selected from a contextual menu. |
| **Spatial persistence** | Card positions are saved. Your layout is your organization — it carries meaning and is preserved across sessions. |
| **Multi-select & bulk actions** | Select multiple cards to move, delete, or batch-edit properties. |
| **Keyboard shortcuts** | Power-user shortcuts for common actions: create, connect, delete, search, zoom. |

---

## Key Interactions

### Creating a Nord
1. Click the **+** button in the toolbar, or right-click the canvas and select "New Nord"
2. Choose a Nord Type from the type picker (e.g., Feature, Bug, Person)
3. A new card appears at the cursor position, ready for naming and property entry

### Drawing a Connection
1. Hover over a card to reveal connection handles
2. Drag from a handle to another card
3. A contextual menu appears — select the Connection Type (e.g., "Blocks," "Assigned To," "Depends On")
4. The typed edge renders with the appropriate visual style

### Navigating with Semantic Zoom
| Zoom Tier | What You See |
|-----------|-------------|
| **Macro** | Card labels and cluster shapes only — the bird's-eye topology |
| **Meso** | Card names, types, and key properties — the working level |
| **Micro** | Full property sheets, inline editing, connection metadata — deep detail |

---

## Technical Notes

- Built on **React Flow v12** with custom node and edge renderers.
- Layout positions are stored per-node in the database; no automatic layout algorithm is imposed — spatial arrangement is intentional and user-controlled.
- Zoom tier thresholds are configurable per project.
- Card components are shared across all views (Board, Persona Lens, Goal Map) for visual consistency.
- Pan, zoom, and selection use React Flow's built-in interaction model with custom gesture overrides.
