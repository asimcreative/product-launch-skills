---
name: launch-plan-builder
description: Builds a written product launch plan for a product or feature, with one goal, the audience, date logic, workstreams, single owners, a dated timeline working back from launch day, a cut list and the risks that could move the date. Use when someone says "help me plan a product launch", "launch plan template", "go-to-market plan for a new feature", "launch timeline", "we launch in six weeks, what do we need", "product launch checklist", or has a product nearly ready and no shared plan.
license: MIT
---

# Product Launch Plan Template and Timeline

A launch plan is a short shared document that answers four questions for everyone involved: what is going out, who it is for, what must be true on the day, and who is doing each part. This skill produces that document by working backward from the launch date. It plans and drafts. It does not send, post, schedule or spend anything without the user's OK.

## Questions to settle before drafting

Ask these first. A plan written before they are answered usually has to be thrown away.

1. **What exactly ships?** One sentence a customer would understand. If the team cannot agree on that sentence, the launch is not ready to plan.
2. **Who is it for?** The first group of buyers or users, described by their situation, not their demographics ("solo bookkeepers who chase late invoices every month").
3. **What is the one goal?** Signups, paid conversions, upgrades from existing users, press coverage, or learning. Pick one primary goal. Others are secondary.
4. **Is the date fixed or flexible?** Fixed dates come from events, contracts, seasons or a public promise. Flexible dates should be set from readiness, not hope.
5. **How big is this launch?** A new product, a major feature or a small improvement each need a very different amount of work. If unsure, run the `launch-tier-sizing` skill first.
6. **Who is on the team, and how many hours do they really have?** A plan for five people does not work for one founder with evenings free.
7. **What already exists?** Email list size, waitlist, social accounts, a blog, partner contacts, past launch notes.

## Workstreams

Group the work so each part has one owner. Most launches need some version of these. Drop the ones that do not apply.

| Workstream | Typical output | Done means |
| --- | --- | --- |
| Product readiness | Feature complete, tested, rollback path | Passes the go/no-go review |
| Message | Positioning brief, headline, key claims with proof | Approved by the decision maker |
| Assets | Landing page, screenshots, demo video, docs | Live on staging, links checked |
| Channels | Email, social, community posts, directories, press | Drafts approved, send times set |
| Support | Help articles, saved replies, who answers what | Support can answer the top ten questions |
| Measurement | Tracking events, dashboard, baseline numbers | Test events visible in the dashboard |
| Commercial | Pricing, checkout, coupons, invoices, terms | A real test purchase works end to end |

## Working back from the date

Set the launch date as day 0 and count backward. The spacing below is a starting point for a mid-sized launch. Shrink or stretch it to fit, and tell the user which parts you compressed.

```text
Day -42  Goal, audience, tier and owners agreed
Day -35  Positioning brief approved
Day -28  Waitlist or teaser live (if using one)
Day -21  Landing page and docs drafted; tracking plan written
Day -14  All copy drafted; press and partner outreach starts
Day -10  Feature freeze; support trained
Day -7   Go/no-go review #1; assets final
Day -3   Go/no-go review #2; send times scheduled (with user OK)
Day -1   Dry run of the day's runbook; on-call list confirmed
Day 0    Launch (see launch-day-runbook)
Day +1 to +7   Feedback triage, fixes, follow-up posts
Day +14  Post-launch review
```

Put real calendar dates next to each line. Check the date against public holidays and big events in the audience's countries, and against the team's own leave. Ask the user which regions matter; do not assume one country.

## Traps that sink launch plans

- **No single owner.** "Marketing" is not an owner. Every row needs one person's name.
- **The date drives the scope with no cut list.** Agree in advance what gets cut if the build runs late, so the decision is quick.
- **Everything lands on launch day.** Spread channel work across the week before and after. One big day leaves no room to fix what breaks.
- **Measurement added after launch.** If tracking is not live and tested before day 0, the first and busiest days are lost.
- **Support learns about the launch from customers.** Train them before the freeze, not after.
- **Approvals at the last minute.** Name the person who signs off copy, pricing and legal text, and book their time.
- **Pricing or terms changed in the final week.** Every asset then needs a re-check. Freeze them with the feature.

## Risk list

Add a short risk table to the plan. For each risk: what could happen, how likely the team thinks it is (low, medium, high), what it would cost, the early warning sign, and the response. Common ones are a late build, a payment or signup failure, a key person being unavailable, a competitor announcement in the same week, and a hosting limit under load.

## The plan document

Keep it to one or two pages so people actually read it. Use this outline:

```text
Launch: <name>               Date: <date, fixed or target>
Owner: <name>                Decision maker: <name>
What ships: <one sentence>
For whom: <first audience>
Primary goal: <metric and target>   Secondary: <list>
Tier: <1, 2 or 3>
Workstreams and owners: <table>
Timeline: <dated list>
Cut list if late: <items>
Risks: <table>
Go/no-go reviews: <dates and who attends>
Links: brief, assets folder, dashboard, runbook
```

## Checking the plan

Before handing it over, check that every task has an owner and a date, that no owner has more work in one week than their stated hours allow, that the goal has a number and a source of truth for it, and that every send, post or paid placement is marked "needs user OK". Then ask the user to read it with the team and correct anything that does not match reality.
