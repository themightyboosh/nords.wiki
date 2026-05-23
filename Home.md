# Nords

> **Figma for knowledge graphs.** A visual canvas where teams build and organize structured knowledge, and where AI agents work alongside them as active partners, not just chatbots.

---

## What is Nords?

Nords is **the simplest way to build a knowledge graph.** If you can use Figma, you can use Nords.

You drag cards onto a canvas and draw lines to connect them. You define what things exist in your project — features, people, milestones, or choices — and how they relate. Nords handles the structure behind the scenes without any code.

Unlike a standard whiteboard, Nords creates a structured map that both you and your AI can understand. Today, AI gets lost in long, flat text files. Nords gives the AI a clear, visual map. This lets the AI see where it is, what is complete, what is blocked, and what it should do next. It transforms the AI from a simple search tool into a teammate working on the same page.

---

## The Problem

Teams build valuable knowledge every day, but current tools throw the structure away.

Documents are just long pages of text. Spreadsheets are just rows. Task trackers are just lists. None of them show how things actually connect. 

This is a major problem for AI. When you ask an AI assistant to help, it receives a giant, messy dump of text. It has no sense of direction. It cannot tell which tasks are blocked, which milestones are close, or what matters most to your role. It can summarize your project, but it cannot help you run it.

In the past, building a connected database (a knowledge graph) to solve this was too hard. It required specialized developers and complex code. Most teams simply could not do it.

---

## The Solution

Nords solves this by bringing three modern AI trends together on a single visual canvas:

### 1. Visual GraphRAG (Retrieval-Augmented Generation)
Instead of giving an AI a long document to read, Nords connects your data points in a graph. This is called GraphRAG. It helps the AI understand the relationships between your ideas, which makes its answers accurate and prevents it from making mistakes. You build this graph visually just by drawing lines.

### 2. Stateful AI Agents
Nords does not treat AI like a simple chatbot. When an AI connects to your canvas, it enters a live **session**. It has a position on the map, a role, and a clear view of its surroundings (its **Horizon**). The AI can navigate from card to card, fill in missing details, and work toward goals.

### 3. Human-in-the-Loop Collaboration
Nords is a shared desktop. You can watch the AI work on the canvas in real time. If the AI makes a mistake, you can drag a card, change a connection, or edit a property. You steer the AI visually, keeping humans in control of the workflow.

### 4. One Map, Many Lenses
Because the canvas is backed by real data, you can view your project in different ways. Switch from the canvas to a kanban board, a timeline, or a role-based heatmap instantly. The data stays the same; only the view changes.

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
