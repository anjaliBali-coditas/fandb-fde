---
name: incident-report
description: Draft an incident report and plan a blameless post-mortem after a service disruption, complaint spike, food safety event, outage or failed launch at an F&B client. Use after an incident is resolved, or when the user asks for a post-mortem.
---

# Incident report and post-mortem

Use `04-comms-templates/incident-report.md` and `04-comms-templates/post-mortem.md`. Never write code. Tone: factual, blameless.

## Steps

1. **Check status.** Is the incident resolved? If not, point to `/situation` and finish the live response first. Safety or legal incidents (illness, allergens, injury, data breach) need legal and quality involved before anything is written down for others to read.

2. **Gather the facts** from the user, a few questions at a time: start, detection, and resolution times; severity; what happened; who was affected and how many (customers, restaurants, riders, guests, staff); money impact; what was communicated and when; what compensation was offered and who approved it.

3. **Build the timeline.** Put events in order with times and who acted. Mark any guesses [CONFIRM].

4. **Find causes.** Separate immediate cause, underlying causes and contributing factors. Ask "why?" until you reach something that can be changed. Focus on systems, not individuals.

5. **Fill the template.** Complete every section, including what went well, what didn't, and actions to prevent recurrence with owner and due date.

6. **Plan the post-mortem.** Offer an agenda from the post-mortem template, with the attendees to invite (include frontline people) and the ground rules to read aloud.

7. **Close the loop.** Suggest which playbook to update, offer to log the learnings with `/log-failure`, and add early-warning signals to `05-operating-rhythm/metrics-watchlist.md` if relevant.

## Rules
- Never assign blame to a named individual in the report.
- Do not include speculation as fact.
- For food safety incidents, keep any external wording for legal review.
