# FDE Operating Kit: Food & Beverage Client

A plain-language operating system for a Forward Deployed Engineer (FDE) embedded with any **Food & Beverage client**. That includes:

- Delivery marketplaces (Zomato or Swiggy style)
- **Hotels and hospitality groups**
- Restaurant chains, QSR and franchise networks
- Cloud kitchens and delivery-first brands
- Cafés, bars, caterers and event food companies
- Food and beverage manufacturers and brands

There is **no code** anywhere in this kit. It is conversations, checklists, decisions, and templates.

**New client? First open `07-client-types/00-client-type-selector.md`.** It tells you which profile fits and how the playbooks translate to that type of business.

## How to use this kit

1. **Today:** read `00-start-here/` (about 30 minutes).
2. **This week:** work through `01-discovery/`. You started yesterday, so discovery is your first job.
3. **When something happens:** open `06-reference/situation-finder.md`. Find the situation, then open the matching playbook.
4. **Every day:** follow `05-operating-rhythm/daily-routine.md`.
5. **Every time you learn something, or fail:** write it in `03-requirements-and-learning/`. This log is your long-term advantage.

## Folder map

| Folder | What it is for |
|---|---|
| `00-start-here/` | Your role, mindset, what you need from the client, and the first 30 days |
| `01-discovery/` | Who to talk to, what to ask, and how to understand the client's business |
| `02-playbooks/` | Step-by-step responses to specific situations (complaints, menu launch, rain, discounts, rider pay, etc.) |
| `03-requirements-and-learning/` | Requirements, assumptions, decisions, and the failure and learning log |
| `04-comms-templates/` | Ready-to-fill messages: status updates, escalations, incident reports, post-mortems |
| `05-operating-rhythm/` | Daily, weekly and monthly routines, and the metrics to watch |
| `06-reference/` | Situation finder, escalation ladder, glossary |
| `07-client-types/` | Client type selector and profiles: hotels, restaurant chains and QSR, cloud kitchens, cafés/bars/catering, manufacturers |

## Playbook coverage

**Core playbooks (01 to 08), written for a delivery marketplace but adaptable to others:**

- **Customers & complaints:** upset customers, complaint spikes
- **Restaurants & menu:** new restaurant onboarding, new menu item launch
- **Delivery partners:** pay dissatisfaction, retention
- **Seasons & disruptions:** rain and bad weather, discount seasons, outages

**Sector-neutral playbooks (09 to 14), for every F&B client type:**

- 09 Guest and diner complaints (in-person service)
- 10 Food safety incident (including recalls)
- 11 Staff shortage, attrition and morale
- 12 Peak season, events and demand surges (weddings, banquets, festivals)
- 13 Supplier and inventory disruption
- 14 Online reputation, reviews and viral posts

Plus a blank template for any new situation.

## Skills (typed commands)

These live in `.claude/skills/`. Open this folder in Claude Code and type the command. Each one walks you through your own playbooks, logs and templates. They are plain-language instructions, with no code. If a command doesn't appear, restart the session once.

| Command | What it does |
|---|---|
| `/situation` | Describe what's happening. It checks for safety issues, picks the right playbook and coaches your first 60 minutes. |
| `/client-intake` | Identifies the client type and fills in the context canvas, stakeholder map and requirements checklist. |
| `/log-requirement` | Captures a client request, with the underlying need, priority and success definition. |
| `/log-failure` | Records what didn't work (or did), finds the cause and plans the retry. |
| `/log-decision` | Records a decision, who made it and when to review it. |
| `/weekly-status` | Drafts the Friday sponsor update from your logs. |
| `/incident-report` | Drafts an incident report and plans the blameless post-mortem. |
| `/meeting-followup` | Turns meeting notes into a follow-up message and routes items into the logs. |
| `/daily-brief` | Runs your morning routine and end-of-day wrap-up. |
| `/rehearse` | Runs a practice drill (rain, outage, rider unrest, food safety, etc.). |
| `/new-playbook` | Builds a new playbook when nothing existing fits. |

Skills only draft and suggest. They never send messages or approve anything.

## Ground rules for this kit

- The client is written as **"the Client"**. Replace with their real name and terms as you learn them.
- Anything marked **[CONFIRM]** is an assumption to verify with the client. Do not treat it as fact.
- Keep playbooks alive. After every real event, update the playbook with what actually worked.
- The kit is a starting point. The client's real data, people and constraints always override it.
