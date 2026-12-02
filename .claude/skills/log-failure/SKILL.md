---
name: log-failure
description: Record something that didn't work (or did work) in the failure and learning log, find the root cause, and plan the retry. Use when the user says something failed, went wrong, was rejected, or when they want to record a win and why it worked.
---

# Log a failure or a success

Update `03-requirements-and-learning/failure-and-learning-log.md`. This is the most important file in the kit. Tone: no blame, curious and practical. Never write code.

## Steps

1. **Read the log** for the next ID (F-001, F-002...) and any earlier entries on the same theme.

2. **Collect the story**, one or two questions at a time:
   - What did you try?
   - What did you expect to happen?
   - What actually happened?
   - Who was affected, and is anyone harmed or money at risk **right now**? If yes, stabilise first and point to `/situation`.

3. **Find the cause.** Ask "why?" up to five times, until you reach something that can be changed. Classify it: people (communication), process (no owner), data (didn't have numbers), or assumption (we were wrong).

4. **Capture the learning** in specific terms. Reject vague entries like "communication was bad". Push for specifics.

5. **Plan the retry.** Help the user choose a smaller, safer version of the next attempt, agree the signal that will show success or failure **before** trying, and set a retry date.

6. **Update the playbook.** Name which playbook in `02-playbooks/` should change because of this, and offer to make the edit.

7. **Write the row** and show it. If it was a success, add it to the success log table instead, with why it worked and whether it can be repeated.

8. **Look for patterns.** If the same lesson already appears in the log, say so and suggest turning it into a rule in a playbook.

## Rules
- No blame. Write what happened, not who is guilty.
- Never soften a failure. Specific and honest is the point.
