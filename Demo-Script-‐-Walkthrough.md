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

> Nords digitizes **extreme knowledge** — the deep, specialized expertise that lives in people's heads, in dense process documents, in tribal know-how — and makes it accessible to any AI.

> You're looking at a real project. A team building a medical device — a glucose monitor. Every card is something they care about — a requirement, a risk, a test they need to run. Every line connecting them means something too. This isn't a wiki or a spreadsheet. It's a **living knowledge graph** — and any AI can plug into it.

`[Zoom to "Battery thermal runaway" Risk card. Click — property sheet opens.]`

> Here's a risk — "battery thermal runaway." You can see how serious it is, what part of the device it affects, how the team plans to deal with it. All structured, all queryable — and the AI can see every bit of it.

`[Drag the Risk card closer to the Subsystem it mitigates.]`

> Now watch — I just dragged this card closer. The relationship changed. The label updated. **Moving things on the canvas actually changes the data.** The AI reads position, distance, proximity — it all means something.

---

## ACT 2 — THE BOARD ⏱ 0:30 – 1:00

`[Click the Board icon in the dock.]`

> Same project, different view.

`[Default dimension: "Design Control Phase" — FDA waterfall columns visible.]`

> These columns are the stages this device has to go through before it can ship. Nobody configured this board — it **came from the data**. The relationships already encode where everything belongs.

`[Switch dimension to "Blocks".]`

> One click — now we see what's blocking what. Two items stuck. That's your critical path.

`[Switch to "Assigned To".]`

> One more click — now it's by person. Marcus has **seven things on his plate**. You get a new board for every relationship type in your project. Zero setup.

> And here's the thing — all of this knowledge, every card, every relationship, every business process baked into this board — it's all exposed through **MCP**. Any AI that speaks the protocol can read this graph, navigate it, ask questions against it. You're not locked into one model or one vendor. You digitize the knowledge once, and it's accessible to **any AI, forever.**

---

## ACT 3 — EXPERT LENSES ⏱ 1:00 – 1:40

`[Click the Persona lens in the dock. Dr. Priya Sharma loads. Graph reshapes around regulatory concerns.]`

> This is your consultancy in a box. Five experts work on this device — regulatory, engineering, clinical, quality, product. Each one sees the same sixty-four cards, but they care about completely different things.

> This is Priya — regulatory strategist. Watch what happened. Risks, submission blockers, traceability gaps snapped to the center. Engineering decisions faded to the edges. The graph **reshaped around her expertise.**

`[Click the persona avatar in the center of the graph. PersonaLensDrawer opens — weight sliders visible.]`

> And here's how you tune the bias. Every category has a weight — how much this expert cares about it. Watch the graph as I drag this.

`[Drag the "Mitigates" slider from +60 to +100. Graph animates in real time — mitigation relationships pull tighter.]`

> See that? Risk mitigations just pulled closer together. The graph is **physically responding** to how much this expert values that relationship.

`[Drag "Informs" slider down to -30. Graph animates — informational connections push outward.]`

> Drop informational connections — they fade and spread. Priya doesn't care about those. She cares about what mitigates what and what blocks what.

`[Close the drawer. Open the persona flyout in the dock. Click Marcus Cole. Graph completely reshapes.]`

> Now Marcus — the systems engineer. Completely different map. Interfaces, subsystems, architecture decisions front and center. Same cards, totally different expertise.

`[Click Sarah Kim. Graph reshapes again.]`

> Sarah — clinical research. Protocols, patient enrollment, IRB status. Three experts, three completely different maps. **Nobody built a dashboard.** You're looking at what each person actually knows, modeled as weighted relationships.

> And when the AI talks through one of these lenses, it doesn't just see differently — it **thinks** differently. Guardrails, mental models, a voice. It's not a chatbot. It's a **domain expert.**

---

## ACT 4 — THE GOAL DAG ⏱ 1:40 – 2:05

`[Click the Goals lens. GoalCanvas renders — 12 goals in a DAG.]`

> These are the things the team needs to accomplish — but they're not a flat checklist. They're connected. Some things have to happen before other things can start.

`[Point to the DAG — 4 roots flowing right through gate nodes to FDA Submission.]`

> See the flow? Lock down requirements, finish risk analysis, clear biocompatibility, decide the architecture — then and only then can you start verification. Some gates need **everything** done. Some just need **one path** to clear. That's how real work actually flows.

`[Click "Risk Analysis Complete" — GoalDetailDrawer opens.]`

> Click a goal and you see what the AI needs to get done — questions to ask, data to collect, cards to visit. But here's what matters: **the user never sees this.** They just have a conversation. The AI has a destination, but the user picks the road. It's direction without feeling like you're on rails — no "step 1 of 12," no forced order. The AI weaves its questions into wherever the conversation naturally goes.

---

## ACT 5 — TESTS ⏱ 2:05 – 2:30

`[Click the Tests tab in the dock. TestRunner opens with 5 pre-seeded scenarios.]`

> Before you ship, you test. Five fake users — one who cooperates, one who rambles, one who gives one-word answers, one who argues, one who's in a rush.

`[Click "Tangential User". Point to the behavior profile and objective.]`

> This one wanders off-topic and buries answers in stories. The test: can the AI still figure out the regulatory strategy? We pick the models, set a round limit, and tell it when to stop.

`[Click "Run Test" (or point to latest_run results).]`

> Hit run — two AIs have a full conversation. One plays the user, one plays the agent. Did the agent stay on track? Did it get the answers it needed? You ship when all five go green.

---

## ACT 6 — SHARE & CHAT ⏱ 2:30 – 3:00

`[Open the Share panel. Click "Create Share Link".]`

> One click — you get a link.

`[Copy and open in incognito. ShareChat loads with a welcome message.]`

> This is what your end user sees. Clean chat. No graph, no admin panel. Just a conversation with an AI that knows everything about the project. It even opens with a welcome message — like a real person greeting you.

`[Type: "I'm the VP of Regulatory. Walk me through our 510(k) readiness."]`

> Watch. The AI picks up the right persona. It talks about specific test results, specific risks — not generic advice. It asks smart follow-up questions, but **only when they fit naturally.**

> Remember that goal DAG? It's working right now. The AI just collected a variable. A goal just fired. But the user didn't feel a single rail. They think they're having a conversation. They are — the AI just happens to know where it's going.

> **The AI has a destination, but the user picks the road.** That's the difference.

---

## CLOSING

> That's Nords. Take the extreme knowledge trapped in your organization — the processes, the expertise, the stuff only three people understand — digitize it into a graph, give the AI personas and goals, test it, and ship. Any AI that speaks MCP can access it. You build it once.

> Your users get a conversation that feels like **talking to the smartest person in the room.**

> **The graph is the product. The conversation is the interface. The domain is the moat.**

---

## EMERGENCY FALLBACK BEATS

| Beat | Action | Line |
|---|---|---|
| **Data drag** | Drag any card. Distance changes. | "Moving cards changes the data." |
| **Board flip** | Switch dimension dropdown | "New board for every relationship. Zero setup." |
| **Expert lens** | Click persona, open drawer, drag weight slider | "Consultancy in a box — the graph reshapes around their expertise." |
| **Bias slider** | Drag any weight slider in PersonaLensDrawer | "The graph physically responds to how much this expert values that relationship." |
| **Goal DAG** | Show the goal canvas | "Real work isn't a checklist. It's a dependency web." |
| **Test Runner** | Open Tests tab, show 5 scenarios | "Ship when all five go green." |
| **Share link** | Open any share URL | "Expertise in one link." |
