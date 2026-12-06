# SmartLead · Smart Assistant prototype

A clickable, mid-fidelity prototype of a goal-based, semi-autonomous **Smart Assistant (SA)** for SmartLead, built for a PM assignment. It comes with a product brief that explains the reasoning behind it.

> **Prototype · mock data.** This is not affiliated with SmartLead. All clients, leads and numbers are fictional, and every SA response is scripted. Nothing calls a real API or an LLM.

## The idea

Today you tell SA each step. In this prototype you **give SA an outcome**. It then:

1. **Builds the plan in front of you** by running SmartLead's agents (Prospecting, Campaign, Deliverability, Alert), with chat on the left and a live plan canvas on the right.
2. **Asks you to approve once**, with credits and send volume shown up front.
3. **Watches the campaign after launch and speaks first.** It finds problems, diagnoses them and brings you a ready fix.
4. **Owns the outcome.** It tracks progress against the goal and suggests changes to close the gap.

SA is semi-autonomous: it drafts and prepares on its own, and **anything that sends email or spends credits needs your approval**.

## What's inside

| Screen | What it shows |
|---|---|
| **Home** | Goal composer ("What do you want to achieve?"), example goals, a "Needs you" list and active goals |
| **Build view** | Goal → plan built live through chat. Agent steps go from *Planning…* to *Ready*, you can edit in chat (e.g. "make the tone more direct"), and a sticky approval bar shows the cost |
| **Action center** | Issues SA found on its own, with a diagnosis and a proposed fix, plus low-risk fixes it made automatically (each with Undo) |
| **Autonomy settings** | What SA may do alone and what needs you, set per action type |
| **Goals** | Progress, funnel and SA's weekly suggestion for each goal |
| **Agents** | The agents SA runs for you |
| **Campaigns / Email accounts** | Supporting views |

Throughout the app:

- **Active SA work counter** (the north star): work SA built that a user approved and that is still running
- **Gate badges** on every action: `Auto`, `Auto with undo` and `Needs approval · send/spend`
- **SA chat panel** on any page (top-bar button or `⌘K` / `Ctrl+K`)

## Product brief

The written brief (problem, findings, strategy, phases and metrics) is a static page at [`public/brief.html`](public/brief.html), served at **`/brief`** when deployed.

[`smart-assistant-prototype-spec-v2.md`](smart-assistant-prototype-spec-v2.md) is the build spec the prototype was made from.

## Run it locally

Requires Node 18+ (Netlify builds with Node 22).

```bash
npm install
npm run dev       # start the dev server at http://localhost:5173
npm run build     # type-check and build static files into dist/
npm run preview   # serve the production build
```

## Demo walkthrough (about 3 minutes)

Press **`D`** (when you're not typing in a field) to open the hidden demo controls at the bottom left:

- **Start goal:** Acme HR webinar
- **Simulate:** mailbox disconnects
- **+1 week:** goal progress and SA's suggestion
- **Toggle autonomy:** low-risk fixes *Auto* ↔ *Ask me*
- **Reset demo**

Suggested script:

1. **Home:** type *"Book 100 webinar registrations for Acme HR"* or click the example chip.
2. **Build view:** answer the one option card and watch the agents build the plan. Type *"Make the tone more direct and shorten email 1"* or *"Only companies over 500 employees"* to see the plan update. Then **Approve & launch**.
3. **Action center:** use *Simulate: mailbox disconnects*. SA raises the issue with a toast and a ready fix. Approve it.
4. **Autonomy settings:** switch low-risk fixes to *Ask me* and see where future issues land.
5. **Goals:** use *+1 week*. SA shows the goal tracking short and proposes how to close the gap.

Other scripted goals: *"30 meetings for Cobalt Fintech this month"* and *"Re-engage cold leads from Q2 for Dune Logistics"*. Free text is matched by keyword; if nothing matches, SA offers suggestion chips.

## Tech stack

- **React 18 + TypeScript + Vite**
- **Tailwind CSS**, with a light/dark theme toggle
- **Zustand** for in-memory state (there is no backend and no login)
- **lucide-react** for icons

## Project structure

```
src/
  App.tsx            app shell, page routing, keyboard shortcuts (⌘K, D)
  shell.tsx          top bar, side nav, SA panel, autonomy modal, demo panel
  ui.tsx             shared UI: cards, gate badges, chips, toasts
  store.ts           Zustand store: all state and scripted SA flows
  sa.ts              keyword matching of free text to scenarios and intents
  plan.ts            derived plan numbers: leads, credits, sends, funnel
  data.ts            mock agency, clients, scenarios, issues and goals
  types.ts           shared types
  pages/             Home, Build, Goals, Campaigns, ActionCenter, Agents
public/brief.html    product brief (served at /brief)
netlify.toml         Netlify build and SPA redirects
```

## Deploy

The repo is set up for **Netlify**: build command `npm run build`, publish directory `dist`. `/brief` maps to the brief and every other route falls back to `index.html`. Any static host (for example Vercel) works too.
