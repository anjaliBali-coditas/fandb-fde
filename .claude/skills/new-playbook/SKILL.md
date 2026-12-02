---
name: new-playbook
description: Build a new playbook for an F&B client situation that none of the existing playbooks cover (for example a rider strike, a franchisee dispute, a regulatory inspection, a new city launch). Use when the user describes a situation that /situation could not match.
---

# Build a new playbook

Create a new file in `02-playbooks/` from `02-playbooks/_playbook-template.md`. Never write code.

## Steps

1. **Check for an existing fit.** Read `06-reference/situation-finder.md` and the combined-situation guidance. If an existing playbook covers most of it, suggest extending that instead.

2. **Understand the situation.** Ask:
   - What is the situation, and how often does it happen?
   - What are the signals that it is starting?
   - Who is affected (customers, guests, restaurants, riders, staff, franchisees, distributors)?
   - What happened last time, and what did the client do?
   - Who owns it at the client?
   - What are the safety, legal and money risks?

3. **Check the client type.** Read the matching profile in `07-client-types/` for sector context.

4. **Fill in the template** section by section: triggers, goal, who is affected, first 60 minutes, people to involve, questions, data, actions (immediate, short and long term), approvals, communication, what NOT to do, success metrics, after-action. Mark unknowns as [CONFIRM].

5. **Number and name it** to follow the sequence (the next number after the highest existing one, with a clear kebab-case name).

6. **Wire it in.** Add a line to `06-reference/situation-finder.md` and, if relevant, the translation table in `07-client-types/00-client-type-selector.md` and the README coverage list.

7. **Plan the review.** Suggest the client owner review it and that it is updated after the first real event.

## Rules
- Keep the structure of the template so every playbook feels the same.
- Safety and legal escalation lines must be present in every playbook.
