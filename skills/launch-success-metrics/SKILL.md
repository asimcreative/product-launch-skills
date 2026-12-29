---
name: launch-success-metrics
description: Sets the numbers a launch will be judged by before it happens, with one primary metric, a baseline from the user's own history, a target range, guardrail metrics, exact event definitions, a UTM tagging scheme and a tracking test plan so day one data is real. Use when someone asks "what should we measure for the launch", "launch KPIs", "product launch metrics", "how do we know if the launch worked", "set up launch tracking", "UTM naming for launch", or wants a launch dashboard.
license: MIT
---

# Launch Success Metrics, KPIs and Tracking Plan

If success is defined after a launch, it gets defined as whatever happened. This skill fixes the measures in advance, ties each to an event that can actually be counted, and tests the tracking before day 0. It reads and plans. It does not change analytics settings or production code without the user's OK.

## Start from the goal

Ask what the launch is meant to change. Map the answer to one primary metric:

| Launch goal | Primary metric example | Watch out for |
| --- | --- | --- |
| Get new users | Activated signups (did the key action), not raw signups | Signups that never return |
| Earn revenue | New paid conversions or new recurring revenue in a window | Refunds and chargebacks in the first weeks |
| Grow use of a feature | Share of active accounts that used it at least twice | One-time curiosity clicks |
| Upgrade existing users | Upgrades from a named plan | Downgrades elsewhere |
| Learn | Number of qualified interviews or survey replies | Feedback only from fans |

"Activated" needs a definition the team agrees on, such as "created a first project and invited one teammate within seven days". Write it down.

## The metric sheet

For each metric record:

```text
Name:            Activated signups
Type:            Primary | Secondary | Guardrail
Definition:      Account created AND first project created within 7 days
Event names:     account_created, project_created
Source of truth: product database (not the ad platform)
Window:          Launch day to day +14
Baseline:        Average of the last 4 comparable weeks
Target range:    Low / expected / high, set by the user
Owner:           <name>
```

Baselines must come from the user's own history. If there is no history (first product), say so and set the first launch as the baseline for the next one. Do not borrow "typical" conversion rates from the internet as targets; they vary too much by product, price and channel to mean anything.

## Guardrails

Pick two to four numbers that must not get worse while chasing the goal:

- Error rate or failed payments.
- Support ticket volume and first reply time.
- Unsubscribes and spam complaints on launch emails.
- Churn or downgrades among existing users.
- Page load time on the landing page.

Set a threshold for each that would trigger action on launch day, and write who acts.

## Attribution without fooling yourself

- Tag every launch link with campaign parameters using one naming scheme, for example `utm_source=newsletter&utm_medium=email&utm_campaign=launch-name`. Write the scheme in the plan so every person uses the same spelling, all lowercase. Many analytics tools treat `Email` and `email` as two different sources, which splits one channel into two rows.
- Expect a large share of visits to arrive with no tag (direct, private messages, copied links). Do not read "direct" as "not from the launch".
- Compare the launch window with the baseline window, and note anything else that changed: price, ads, seasonality, an outage.
- Self-reported "how did you hear about us" answers are useful when kept short and optional.

## Test the tracking before launch

Run through this on staging or with a test account, with the user's permission:

1. Click each tagged link and confirm the campaign values arrive.
2. Complete signup, activation and purchase and confirm each event fires once, not twice.
3. Check that test traffic can be filtered out of the real numbers.
4. Confirm consent banners and privacy settings still allow the events the team relies on, and that no event sends personal data it should not. Privacy and cookie rules differ by country; ask where users are and tell the user to check with whoever owns privacy.
5. Build the dashboard and confirm every tile has data from the test.

## Reading the results

- Report ranges and raw counts together. "12% conversion" from 25 visitors means little.
- Look at day 1, day 7 and day 14 separately. Launch spikes fade; the shape after the spike matters more.
- Separate new users from existing users in every chart.
- Write down what the team would do differently if the number came in low, expected or high, before the number arrives.

## Deliverable

A one-page metric sheet with the primary metric, two or three secondary metrics, guardrails with thresholds, the event list, the link tagging scheme, and a dated tracking test checklist. Mark any number the user still needs to supply.
