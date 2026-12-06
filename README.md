# SmartLead Smart Assistant

**Give Smart Assistant a goal, not steps. It builds the plan, you approve once, and it flags problems before your client does.**

**[Live demo](https://smartleadmockup.netlify.app)** · [Product brief](https://smartleadmockup.netlify.app/brief) · [Build spec](smart-assistant-prototype-spec-v2.md)

![Smart Assistant home screen](docs/screenshots/home.png)

> An independent concept prototype for a SmartLead PM assignment. It is not affiliated with or endorsed by SmartLead. All clients, leads and numbers are fictional, and every response is scripted.

## The idea

| Today | Proposed |
|---|---|
| You tell SA each step | You give SA an outcome |
| SA asks you to confirm each step | You approve one plan, with cost shown up front |
| You find out when something breaks | SA finds it, explains why and has a fix ready |

SA is semi-autonomous: it drafts and prepares on its own, and anything that sends email or spends credits waits for your approval.

## What the prototype does

1. **Set a goal:** type an outcome, e.g. *"Book 100 webinar registrations for Acme HR"*.
2. **Watch the plan build:** SA's agents (Prospecting, Campaign, Deliverability, Alert) fill in the plan live next to the chat.
3. **Edit in chat:** e.g. *"make the tone more direct"*, and the plan updates.
4. **Approve once:** one approval covers the whole plan, with credits and sends shown first.
5. **Let SA watch:** the Action center lists issues SA found itself, each with a fix to approve, plus the low-risk fixes it made automatically.

| Plan built live via chat | Action center |
|---|---|
| ![Build view with the plan canvas](docs/screenshots/build.png) | ![Action center with proposed fixes](docs/screenshots/action-center.png) |

Press **`D`** to open the demo controls: simulate a mailbox disconnecting, skip ahead a week, toggle autonomy, or reset.

## How it's built

React 18, TypeScript, Vite, Tailwind CSS and Zustand. It runs entirely in the browser on mock data, with no backend and no API keys.

| File | What it does |
|---|---|
| `src/store.ts` | App state and the scripted SA flows |
| `src/sa.ts` | Matches free text to scripted goals and edits |
| `src/data.ts` | Mock clients, plans, issues and goals |
| `src/pages/` | Home, Build, Goals, Campaigns, Action center, Agents |
| `public/brief.html` | The product brief |

## Run it locally

```bash
npm install
npm run dev
```

Then open [http://localhost:5173](http://localhost:5173).

## Author

Pratik Prakash
