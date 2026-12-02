# Playbook: Outage or System Failure

## 1. When this applies
- The customer app, restaurant app or rider app is down or very slow
- Payments are failing
- Orders are not reaching restaurants
- Wrong prices, wrong menus or wrong charges are shown
- Data breach suspected (also treat as **legal and security emergency**)

## 2. Goal
Limit harm, **communicate quickly and honestly**, restore service, and prevent repeat.

## 3. First 30 minutes
1. Confirm it is real (more than one report?) and note the start time.
2. Alert tech on-call, sponsor, support lead and ops lead.
3. Open a single "incident channel" or call so everyone is in one place.
4. Name one **incident lead** (the client's person, not you, unless asked). Name one **communications owner**.
5. Establish what is **impacted** (customers, restaurants, riders) and what is **not**.

## 4. Questions to ask
- What exactly is failing? Since when? Which regions?
- Is money affected (double charges, missed refunds, payouts)?
- Are riders stranded with orders? Are restaurants cooking orders that will not be delivered?
- What is the tech team's best estimate for restoration, and how confident are they?
- Is there a workaround?

## 5. Actions
- **Immediate:**
  - Tech restores service (not your job unless asked)
  - Ops: manage orders in flight (contact restaurants and riders by phone or the available channel)
  - Support: switch on an automatic holding message
  - Pause promotions that would add load
  - Consider stopping new orders temporarily rather than accepting ones that will fail
- **Short term:** compensate affected customers, restaurants (for wasted food) and riders (for lost earnings) per pre-agreed approach
- **Long term:** post-mortem, monitoring improvements, practised fallback plans

## 6. Communication cadence
- Internal updates every 30 minutes until restored
- Customer notice early: acknowledge, what is affected, what you are doing, when the next update will come
- Restaurants and riders get their own messages. Their worries differ: lost food and lost income
- After resolution: a clear "all clear" and what compensation applies

## 7. What NOT to do
- Don't speculate publicly about the cause
- Don't promise a restoration time that tech has not confirmed
- Don't forget restaurants and riders when you communicate
- Don't skip compensation to those who lost money
- Don't blame vendors or teams in public

## 8. How we know it worked
- Time to detect, time to communicate, time to restore
- Number of affected orders and compensation resolved
- Complaint volume back to baseline
- Post-mortem completed with owners and dates for the fixes

## 9. After-action
Complete `04-comms-templates/incident-report.md` within 24 hours and `04-comms-templates/post-mortem.md` within a week.
