<h1>Paul-Antoine Morelli-Rohr</h1>

<p><strong>Specialized in integrated enterprise tools powered by Grok Bot as the core engine.</strong><br>
<strong>Founder & hands-on developer</strong> at Maisons Morelli, based in Corsica, France.<br>
I build the software my company runs on — and the multi-agent system that operates it.</p>

Previously at **Qwant**, the European search engine. Double Master's degree in Management and Economics, Bachelor's degree in Web Development.

**Live showcase:** [Builder OS](https://builder-os-0c52.apps.grok.bot) · **Open-source blueprint:** [autonomous-smb-grok-os](https://github.com/pauluanto/autonomous-smb-grok-os)  
**Live production websites (with Ghjulia AI concierge):** [maisonsmorelli.com](https://maisonsmorelli.com) · [hotelpalombaggia.fr](https://hotelpalombaggia.fr) · [hotelmarengo.fr](https://hotelmarengo.fr)

---

### Company OS — 11 agents, Morelli Hub at the center

I coordinate **11 specialized Grok Bot agents** through a single Chief of Staff. At the heart of the architecture sits **Morelli Hub**, a bespoke central operations and MCP server hub that unifies live hotel PMS / reservation telemetry, multi-entity cash and accounting data, and operational KPIs so every agent works from live, dated, read-only ground truth.

Each business area has one owner: finance, operations, front desk, construction projects, brand, engineering, strategy, and systems governance. A partner-facing agent shares only what that partner should see.

Coding happens in **T3 Code**, with one master thread per project, isolated Git worktrees, and type checks, builds, and automated tests before anything is proposed for release. **21 active routines** keep the loop running: incoming email triage, morning and evening briefings, follow-ups, and monitoring. *(Inventory as of 30 December 2026.)*

The rule that ties it together: **agents prepare, I decide.** Nothing is sent, paid, signed, deleted, or deployed to production without my written approval.

### What I've built

| Project | What it does | Stack |
|---|---|---|
| **Morelli Hub** *(core engine)* | Central bespoke operations and MCP server hub unifying live hotel PMS/reservations, multi-entity cash & accounting telemetry, and operational KPIs for all 11 Grok Bot agents — every metric carries its source, scope, and freshness. | Python, FastAPI, MCP |
| **Ghjulia** *(live in production)* | Custom AI hospitality concierge deployed live on the Maisons Morelli websites, grounded in a curated knowledge base with human confirmation for bookings and white-label architecture for independent hotels. | TypeScript, React, Node.js, tRPC, Docker |
| **Maisons Morelli websites** *(live)* | Custom Next.js production websites for the group and both Corsican properties: [maisonsmorelli.com](https://maisonsmorelli.com), [hotelpalombaggia.fr](https://hotelpalombaggia.fr), and [hotelmarengo.fr](https://hotelmarengo.fr). | Next.js, TypeScript, React, Sanity, Prisma |
| **Copilote Xeilos** | Real-time Level 2 order-book copilot for futures trading, with risk guardrails, session replay, and a persistent paper-trading journal. **3,925 passing tests** on 30 December 2026. | TypeScript, React, Node.js, Python, Vitest |
| **App Mails** | Multi-inbox triage and workflow app for iPhone, Mac, and web. Agents read mailboxes in read-only mode, group messages into topics, and draft replies. **430 tests run with 0 failures** on 28 November 2026. | Swift / SwiftUI, Python, PWA |
| **Atelier Marengo** | Private 3D and web workspace for managing a renovation project, with separate views for internal and external collaborators. | HTML, JavaScript, Vercel Functions |
| **Vivaldi Morelli** | Custom browser workspace that organizes daily work into synchronized spaces on desktop and mobile. | Vivaldi, custom extensions |

Internal business applications run on private company data, so their repositories stay private. The public websites above are live and testable right now, and [autonomous-smb-grok-os](https://github.com/pauluanto/autonomous-smb-grok-os) shares the reusable architecture, governance rules, and open-source TypeScript building blocks.

### How I work

- **Read before write.** Start agents with read-only access and grant write permissions only where they are needed.
- **Evidence over fluency.** Every number carries a source, a scope, and a date.
- **Review in proportion to risk.** Pure interface changes take a fast path. Changes to core logic, risk, execution, persistence, or security get an independent second review.
- **Stay quiet unless it matters.** A routine with nothing new to report sends nothing.

### Where I'm headed

Building durable, profitable companies that AI agents can operate end to end, with people stepping in only for high-stakes decisions.
