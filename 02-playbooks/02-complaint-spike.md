# Playbook: Complaint Spike (Too Many Complaints at Once)

## 1. When this applies
- Ticket volume jumps well above normal (agree the numeric threshold with the client, e.g. a set percentage above the same hour last week) **[CONFIRM threshold]**
- Queue wait times exceed target
- A single category surges (late delivery, missing items, payment failure, refunds)
- A trending social media thread or review bomb

## 2. Goal
**Stabilise the queue, protect customers, find the cause, and stop it recurring.** In that order.

## 3. Triage questions (first 30 minutes)

1. **What kind of complaints?** Group by category. Is one dominating?
2. **Where?** One city, one zone, one restaurant, one rider group, or everywhere?
3. **When did it start?** Match to events: a deployment, a campaign launch, weather, a restaurant going offline, a rider strike.
4. **Who is affected?** All customers or a segment (new, loyal, a certain payment method)?
5. **Is it still growing?** If yes, the cause is active. Look for it now. If no, the cause has been removed and you are clearing the backlog.

## 4. Decision tree

| Pattern | Likely cause | First move |
|---|---|---|
| Spike in late deliveries, one or a few zones | Rain, traffic, rider shortage, event | Go to `06-rainy-season-disruption.md`; ops adds incentives; update ETAs |
| Spike in missing or wrong items, one restaurant | Restaurant under pressure or a new staff process | Contact the restaurant; consider a temporary pause |
| Spike across all cities, all categories | System issue or an outage | Go to `08-outage-or-system-failure.md` |
| Spike right after a promotion | Demand exceeded capacity | Go to `07-discount-season.md`; consider throttling |
| Spike in payment or refund complaints | Payment partner issue or refund delay | Involve finance and tech immediately |
| Spike in rider-related complaints | Rider unrest or reduced supply | Go to `05-delivery-partner-pay-dissatisfaction.md` |
| Social media spike | Viral post or influencer | Involve brand and comms; fix the cause, not just the post |

## 5. First 60 minutes: actions

1. **Alert** the support lead, ops lead and sponsor with a short factual note (use `04-comms-templates/escalation-note.md`).
2. **Protect the queue:**
   - Move agents to the busiest queue and bring in backup or overtime
   - Turn on a proactive in-app or auto message ("We know deliveries in [area] are delayed...") so fewer customers need to contact support **[CONFIRM client can do this]**
   - Prioritise safety and high-value cases
3. **Pre-approve a compensation approach** with finance for the affected group (for example automatic credits for deliveries later than a set time) so agents do not have to negotiate each case.
4. **Assign owners:** one person per cause hypothesis.
5. **Set a check-in rhythm:** update every 30 to 60 minutes until stable.

## 6. People to involve
- Support lead (queue), ops lead (cause on the ground), tech (system), finance (compensation), brand and comms (public), sponsor (awareness)

## 7. Data to look at
- Ticket volume by category, by zone and by hour (against last week's same hour)
- Delivery time and cancellation rate in the same period
- Rider supply and restaurant status
- Deployments, config changes or campaigns launched in the last 24 hours

## 8. Actions
- **Immediate:** stabilise the queue and communicate to customers
- **Short term (24 to 72 hours):** root cause, fix, and compensation consistency, then a short incident report
- **Long term:** early warning thresholds, a surge staffing plan, proactive customer messaging

## 9. Communication
- **Internal:** a short update every 30 to 60 minutes while active
- **Customers:** honest, plain language. Say what happened, what you are doing, and what they can expect
- **Sponsor:** no surprises. Tell them early

## 10. What NOT to do
- Don't hide the volume. Say the number plainly.
- Don't change compensation rules mid-spike without finance agreement
- Don't send agents contradictory scripts
- Don't treat the spike as a support problem only. It is almost always an operations or product problem upstream.

## 11. How we know it worked
- Queue wait time back to target
- Ticket volume back to baseline
- Repeat complaints from the same customers low
- Customer ratings recovering

## 12. After-action
Write an incident report (`04-comms-templates/incident-report.md`) and run a post-mortem (`04-comms-templates/post-mortem.md`) for any spike beyond a set size. Add an early-warning signal to `05-operating-rhythm/metrics-watchlist.md`.
