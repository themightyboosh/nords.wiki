# Board View

> Dynamic kanban boards generated from any relationship type — drag cards between columns to advance their status, and switch dimensions to see the same data organized by any relationship.

---

## Overview

Board View transforms any relationship type in your graph into a **kanban-style column layout.** Instead of maintaining a separate board tool with its own data, Nords generates boards dynamically from the stage labels defined on any Connection Type. The result: a familiar, drag-and-drop workflow view that's always in sync with the canvas, the AI session, and every other lens in the system.

The key insight is that boards aren't a separate feature — they're a *perspective* on the same graph. Switching from "Status" to "Priority" doesn't change the data, it reshapes the view.

---

## User Stories

- **As a team lead,** I want to see all tasks organized by status columns (Backlog → In Progress → Done) so I can track workflow at a glance.
- **As a product owner,** I want to switch the board from "Status" to "Priority" to see the same items organized by urgency instead of workflow stage.
- **As an individual contributor,** I want to drag a card from one column to the next to update its progress without opening a detail panel.
- **As a stakeholder,** I want to filter the board to only show features related to my initiative, so I'm not distracted by unrelated work.
- **As a manager,** I want to switch the board to "Ownership" to see which team member is responsible for which items.

---

## Key Capabilities

| Capability | Description |
|------------|-------------|
| **Dynamic column generation** | Columns are auto-generated from the stage labels defined on a Connection Type (e.g., `Backlog → To Do → In Progress → Review → Done`). No manual board setup required. |
| **Drag-to-advance** | Dragging a card between columns updates the underlying relationship value (`distance_x`) in real time — across every view simultaneously. |
| **Switchable dimensions** | A dropdown lets you choose which Connection Type drives the board. See the same nords organized by Status, Priority, Ownership, Sprint, or any custom relationship. |
| **Filtering** | Filter cards by Nord Type, property values, or connected nodes to focus the board on a specific slice of the graph. |
| **Consistent cards** | Cards render the same rich component as the Spatial Canvas — type badge, key properties, and connection indicators. |
| **Real-time sync** | Moving a card in Board View updates the canvas, persona lens, goal status, and any active AI session instantly. |

---

## Key Interactions

### Switching the Board Dimension
1. Open the **dimension selector** dropdown at the top of the board
2. Choose a Connection Type (e.g., "Status," "Priority," "Assigned To")
3. The board re-renders with columns generated from the selected type's stage labels
4. Cards reposition based on their `distance_x` value for that connection

### Advancing a Card
1. Grab a card in any column
2. Drag it to the target column
3. The card's `distance_x` for that Connection Type updates immediately
4. All other views reflect the change in real time

### How Stages Work

Each Connection Type can define **stage labels** mapped to `distance_x` breakpoints:

| Stage | `distance_x` Range |
|-------|-------------------|
| Backlog | 0.0 – 0.19 |
| To Do | 0.2 – 0.39 |
| In Progress | 0.4 – 0.59 |
| Review | 0.6 – 0.79 |
| Done | 0.8 – 1.0 |

Moving a card to "In Progress" sets its `distance_x` to the midpoint of that range (e.g., `0.5`).

---

## Technical Notes

- Stage labels and `distance_x` breakpoints are defined in the Connection Type schema — fully user-configurable.
- Board View shares the same card component as the Spatial Canvas for visual consistency.
- Drag-and-drop uses the same real-time update pipeline as property edits — changes propagate to the database, other views, and active MCP sessions.
- Columns are rendered dynamically; no board-specific data structures are stored.
