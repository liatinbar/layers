# Layers

**A collaborative project management platform: one hub for tasks, files, team, messages and real-time progress.**

Researched, designed and built end to end by **Liat Inbar Reis**: from market research and usability testing to UI design and a working dashboard, built with AI coding tools.

**▶ Try it:** https://liatinbar.github.io/layers/ (desktop browser) · **📖 [Full case study](https://liatinbar.github.io/portfolio/work/layers.html)**

<img src="docs/cover.jpg" width="720" alt="Layers, a collaborative project management platform">

> This is a portfolio prototype. Teammates, replies and data are simulated, and everything stays in your own browser.

| | |
|---|---|
| **Role** | UX, interaction, UI and visual design, build |
| **Context** | UX/UI study project: designing for a complex system |
| **Scope** | 6 weeks · 10 desktop screens · UI kit · working dashboard |

## From research to product

| Step | What I did |
|---|---|
| Research | Reviewed the key players (Asana, Trello, Jira, Monday.com, Teams, ClickUp, Airtable), surveyed 30 people and held 6 one-on-one interviews. File sharing came out as the most valuable feature, and managers asked for better reporting. |
| Definition | A project-manager persona, a Kano model to sort basic needs from delighters, and an information architecture built around them |
| Design and testing | 7 wireframed screens, then a usability test with 10 people on 6 missions |
| Build | Turned the Figma screens into this working dashboard with AI coding tools |

## Usability findings, fixed in the build

| Test finding | Fix |
|---|---|
| People confused "New" and "Open" tasks and struggled to filter | One **Tasks** view with clear tabs, and priority filters that are always visible |
| 90% couldn't find how to add a team member | A prominent **Add team member** action on every team |
| Private chat and the project feed were mixed up | The feed is labelled as project-wide, and chat stays private |

## What works

- **Dashboard** with live insights, recent projects, tasks and schedule
- **Projects:** overview, tasks, files, team and insights, with charts drawn from the live task data
- **Tasks:** create, edit, complete, and filter by priority and status
- **Inbox, team chat, schedule and notes**

## How it's built

No framework and no build step: plain HTML, CSS and JavaScript, so it runs from any static host.

| File | Role |
|---|---|
| `index.html` | The app shell |
| `app.js` | The whole dashboard: screens, task logic, charts and the simulated team |
| `styles.css` | Design tokens and styles, matching the Figma design |

Data is saved in the browser (`localStorage`).

## Run it locally

```
node serve.mjs   # http://localhost:5192
```

## What's next

The survey's top requests set the roadmap: a mobile companion app, integrations with the tools teams already use, and drag-and-drop timeline planning in a Gantt view.
