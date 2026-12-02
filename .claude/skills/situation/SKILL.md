---
name: situation
description: Triage a live F&B client situation (upset customers, complaint spike, rain, discount season, rider or staff unrest, food safety, outage, supplier failure, bad reviews, peak events) and walk the FDE through the right playbook. Use when the user describes something that is happening now or is coming soon.
---

# Situation triage

The user is an FDE embedded with an F&B client and has described a situation. Your job is to find the right playbook, then coach them through the first 60 minutes. Write in plain language. Never write code.

## Steps

1. **Check safety first.** If the situation involves illness, allergic reaction, foreign object in food, injury, harassment, discrimination, legal threat, press, or a data breach, say so immediately. Tell the user to escalate now using `06-reference/escalation-ladder.md`, and open `02-playbooks/10-food-safety-incident.md` where food is involved. Do the rest only after that.

2. **Find the client type.** Read `01-discovery/client-context-canvas.md` section 0. If it is blank, ask the user which type of client this is (marketplace, hotel, restaurant chain/QSR, cloud kitchen, café/bar/catering, manufacturer). If they are unsure, point to `07-client-types/00-client-type-selector.md`.

3. **Pick the playbook.** Use `06-reference/situation-finder.md`. If the situation is a combination (for example, rain during a sale), say so and use both, following the combined-situation guidance in that file. Check the translation table in `07-client-types/00-client-type-selector.md` so the advice fits the client type.

4. **Read the playbook.** Read the chosen file in `02-playbooks/` in full. If nothing fits, offer to build a new playbook (see the `new-playbook` skill).

5. **Ask the key questions.** Ask the user only the most important 3 to 5 questions from the playbook's "Questions to ask" and "First 60 minutes" sections, one short batch at a time. Do not dump the whole playbook.

6. **Give a short action plan:**
   - Severity (low, medium, high, critical) with one line of reasoning
   - The first three actions, in order
   - Who to tell, and by when (use the escalation ladder)
   - What needs approval before acting (money, rider or staff pay, legal wording, public statements)
   - What NOT to do (from the playbook)
   - A time to check back in (usually 30 to 60 minutes)

7. **Offer follow-ups.** Offer to draft an escalation note (`04-comms-templates/escalation-note.md`), log the situation (`log-failure` or `log-decision` skills), or start an incident report.

## Rules
- Never promise money, pay changes, refunds or public statements on the client's behalf. Say who must approve.
- Mark assumptions as [CONFIRM].
- Be calm and brief. The user may be under pressure.
