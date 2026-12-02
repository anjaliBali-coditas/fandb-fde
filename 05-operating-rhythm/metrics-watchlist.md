# Metrics Watchlist

The numbers an FDE should watch to **spot problems before they become crises.** Ask the client for each, and agree what "normal", "amber" and "red" mean. Always compare to the same time last week, because food delivery has strong daily and weekly patterns.

## How to use
- **Sector metrics:** the tables below are written for a delivery marketplace. For hotels, restaurant chains, cloud kitchens, cafés and manufacturers, take the "Metrics to add to the watchlist" section in the matching profile in `07-client-types/` and use it in place of (or alongside) these.
- Don't try to track everything. Start with the "must have" ones and add later.
- Look at **trends and segments** (by zone, hour, restaurant), not just citywide averages.
- Pair numbers with real stories. If a metric moves, go talk to someone.

## Must-have: customers

| Metric | What it tells you | Normal | Amber | Red | Source |
|---|---|---|---|---|---|
| Complaint tickets per 100 orders | Overall experience health | | | | |
| Top complaint categories (late, missing, wrong, cold, payment) | What is going wrong | | | | |
| Time to first response and to resolution | Support strength | | | | |
| Customer satisfaction after resolution | Whether recovery works | | | | |
| Refund and compensation spend | Cost of problems; leakage | | | | |
| Repeat order rate (30 days) | Loyalty | | | | |
| Average rating / review score | Brand health | | | | |

## Must-have: delivery and operations

| Metric | What it tells you | Normal | Amber | Red | Source |
|---|---|---|---|---|---|
| Average and 90th percentile delivery time, by zone | Typical vs worst experience | | | | |
| On-time delivery rate | Promise kept | | | | |
| Order cancellation rate (by who cancels) | Supply or experience issues | | | | |
| Rider availability vs demand, by zone and hour | The leading indicator of delays | | | | |
| Restaurant preparation time vs promised | Source of many delays | | | | |
| Order acceptance and rejection rate by restaurants | Restaurant strain | | | | |

## Must-have: delivery partners

| Metric | What it tells you | Normal | Amber | Red | Source |
|---|---|---|---|---|---|
| Active riders by zone and shift | Supply | | | | |
| Earnings per active hour (and for the bottom quarter) | Pay fairness; early unrest signal | | | | |
| Idle and waiting time | Hidden income loss | | | | |
| Rider attrition and new sign-ups | Stability | | | | |
| Payout disputes and resolution time | Trust | | | | |
| Rider safety incidents | Welfare | | | | |

## Must-have: restaurants

| Metric | What it tells you | Normal | Amber | Red | Source |
|---|---|---|---|---|---|
| New restaurants live per week and time to first order | Onboarding health | | | | |
| Restaurants active at 30 and 90 days | Retention | | | | |
| Menu completeness (photo, description, allergens) | Quality | | | | |
| Restaurant rating and complaint rate (top 20 by volume) | Key partner health | | | | |
| Restaurant payout disputes | Trust | | | | |

## Business and campaigns

| Metric | What it tells you | Normal | Amber | Red | Source |
|---|---|---|---|---|---|
| Orders per hour vs plan | Demand | | | | |
| Discount spend vs budget, per order | Campaign cost | | | | |
| Share of new vs existing customers during campaigns | Campaign effectiveness | | | | |
| Coupon failure and abuse indicators | Fraud, bugs | | | | |

## Leading indicators (watch these most closely)

These move **before** big complaint spikes:
1. Rider availability falling while orders rise
2. Delivery time at the 90th percentile climbing
3. Restaurant preparation time lengthening
4. Rider logins dropping on a particular day (quiet protest)
5. Weather alerts
6. A campaign launching without an ops capacity plan

## Alert rules to agree with the client

For each red metric, agree: **who gets told, how fast, and what playbook starts.**

| Red signal | Tell | Within | Playbook |
|---|---|---|---|
| Complaint tickets well above baseline | Support lead, ops lead, sponsor | 30 min | `02-complaint-spike.md` |
| Rider availability far below plan | Rider ops, city manager | 15 min | `05` or `06` |
| Payment failures rising | Tech, finance | 15 min | `08-outage-or-system-failure.md` |
| Campaign burn ahead of plan | Marketing, finance | 30 min | `07-discount-season.md` |
