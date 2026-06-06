# Demo Script — Walkthrough

> **Project:** Pulse Sense CGM — Design Control
> **Duration:** 3 min (live) · 5 min (recorded with pauses)
> **Seed command:** `npx tsx --env-file=.env src/seed-demo.ts user@example.com`

---

## PRE-FLIGHT

- Fresh seed. Browser at `/projects`. Full-screen, dark mode.
- Have a second browser tab ready (incognito) for the Share link.
- Verify the **Tests** tab shows 5 pre-seeded scenarios (happy path, tangential, reluctant, adversarial, rushed).

---

## ACT 1 — THE GRAPH ⏱ 0:00 – 0:30

`[Click into Pulse Sense CGM. Full canvas renders. ~64 cards visible.]`

> Nords is a platform for building AI experiences around **deep domain knowledge** — too specialized for a generic chatbot, too complex for a form.
>
> This is a medical device team heading toward FDA 510(k) clearance. Every card is a typed object — requirements, risks, test cases, architecture decisions. Every line is a typed relationship with its own properties.

`[Zoom to "Battery thermal runaway" Risk card. Click — property sheet opens.]`

> Severity 4, probability 1. Mitigates through the Wireless Transmitter subsystem. Elimination strategy. This is **ISO 14971 risk analysis** modeled as a graph.

`[Drag the Risk card closer to the Subsystem it mitigates.]`

> Distance went from 0.6 to 0.3. Stage label updated. **Distance is data.** The AI reads these exact values.

---

## ACT 2 — THE BOARD ⏱ 0:30 – 1:00

`[Click the Board icon in the dock.]`

> Same project. Board view.

`[Default dimension: "Design Control Phase" — FDA waterfall columns visible.]`

> User Need → Design Input → Design Output → Verification → Validation → Transfer. This **emerged from the data**. The graph already knows.

`[Switch dimension to "Blocks".]`

> NC-001 is blocking the 14-day wear test. NC-005 is blocking applicator force consistency. Critical path, one click.

`[Switch to "Assigned To".]`

> Marcus Cole has **seven items**. Every relationship type is already a board dimension. No configuration. The domain model **is** the product.

---

## ACT 3 — PERSONAS ⏱ 1:00 – 1:30

`[Click the Persona lens in the dock. Dr. Priya Sharma loads. Heatmap activates.]`

> Five people work on this device. Regulatory strategist, systems engineer, clinical researcher, quality manager, product director. Each sees — and talks about — completely different things.
>
> Risks, submission blockers, traceability gaps snap to center. Architecture fades. The graph **reshaped around her expertise.**

`[Click Marcus Cole. Graph reshapes.]`

> Subsystems, interfaces, failure surfaces. Same sixty-four cards, completely different map.

`[Quick-click Sarah Kim.]`

> Protocols, enrollment targets, IRB status. Three maps, **no dashboards.** The personas define what matters — weighted by connection type, weighted by goal — and the graph responds.
>
> When AI adopts a persona, it doesn't just see differently. It **thinks** differently — guardrails, mental models, a voice. The conversation feels like talking to a **domain expert**, not a chatbot.

---

## ACT 4 — THE GOAL DAG ⏱ 1:30 – 1:55

`[Click the Goals lens. GoalCanvas renders — 12 goals in a DAG.]`

> Not standup checkoffs. A **dependency graph** bound to actual data.

`[Point to the DAG — 4 roots flowing right through gate nodes to FDA Submission.]`

> Requirements Locked, Risk Analysis Complete, Biocompatibility Cleared, Architecture Decided — flowing through AND gates and OR gates. You can't verify until requirements are locked AND risk analysis is done. But 510(k) readiness is an OR gate.
>
> This is how regulated workflows actually work. A **dependency web**, not a checklist.

`[Click "Risk Analysis Complete" — GoalDetailDrawer opens.]`

> Variables to collect: risk tolerance, highest-risk subsystem. Relevant nords to visit. The AI navigates the graph organically — collects what it needs along the way. The user never feels railed.

---

## ACT 5 — TESTS ⏱ 1:55 – 2:20

`[Click the Tests tab in the dock. TestRunner opens with 5 pre-seeded scenarios.]`

> Before you ship a conversation, you test it. Five synthetic users — cooperative, tangential, reluctant, adversarial, rushed — each with a clear objective.

`[Click "Tangential User". Point to the behavior profile and objective.]`

> This user buries data in stories, drifts off-topic. The objective: "Determine the regulatory pathway." We set the agent model, the user model, max rounds, and a termination goal — stop when `regulatory_pathway` is collected.

`[Click "Run Test" (or point to latest_run results).]`

> The system runs a full AI-vs-AI conversation. Scores the result. Did the AI stay in persona? Did it collect the variables? Synthetic NPS. You ship when all five pass green.

---

## ACT 6 — SHARE & CHAT ⏱ 2:20 – 2:50

`[Open the Share panel. Click "Create Share Link".]`

> One click — share link generated.

`[Copy and open in incognito. ShareChat loads with a welcome message.]`

> This is what your stakeholder sees. Clean chat. No canvas, no admin UI. The welcome message appears as a natural chat bubble — the AI's opening move, not placeholder text.

`[Type: "I'm the VP of Regulatory. Walk me through our 510(k) readiness."]`

> The AI adopts the regulatory persona. References specific test results, risk mitigations, requirement traceability. Asks about the predicate device, submission quarter — but **only when natural.**
>
> The goals fire in the background. The variables get collected. The workflow completes. A generic chatbot would ask fifteen questions in a list. Nords embeds them in a conversation that **feels like expertise.**

---

## CLOSING

> That's Nords. Any domain — medical devices, legal compliance, financial audits, clinical trials — model the knowledge as a graph, define the personas who live in it, set the goals that matter, test it against five different user personalities, and ship an AI conversation that feels like **talking to a domain expert.**
>
> Not a chatbot. Not a form. A **knowledge experience.**
>
> **The graph is the product. The conversation is the interface. The domain is the moat.**

---

## EMERGENCY FALLBACK BEATS

| Beat | Action | Line |
|---|---|---|
| **Data drag** | Drag any card. Distance changes. | "Distance is data." |
| **Board flip** | Switch dimension dropdown | "Every relationship is already a board." |
| **Persona swap** | Click any persona | "Same project, different map — no dashboards." |
| **Goal DAG** | Show the goal canvas | "A dependency web, not a checklist." |
| **Test Runner** | Open Tests tab, show 5 scenarios | "Ship when all five pass green." |
| **Share link** | Open any share URL | "Domain expertise in one link." |
