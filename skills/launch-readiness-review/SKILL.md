---
name: launch-readiness-review
description: Runs a go/no-go launch readiness review, checking product, payments, signup, support, docs, legal text, tracking, load, outside service limits, backups and rollback against written pass or fail criteria, then records the decision, accepted risks and who owns each fix. Use when someone asks "are we ready to launch", "go no go checklist", "pre-launch checklist", "launch readiness review", "what could go wrong on launch day", "release readiness", or a launch is days away and nobody has checked the basics end to end.
license: MIT
---

# Go/No-Go Launch Readiness Review Checklist

A go/no-go review is a meeting with a checklist and a decision at the end. It exists so the hard question gets asked while there is still time to act on the answer. This skill prepares the checklist, walks through it with the user, and writes up the decision. The decision belongs to the named decision maker, not the agent.

## When to hold it

Hold two reviews for a major launch: one about a week before (time to fix things) and one a day to three days before (final call). Smaller releases need one short review. Book them in the plan from the start.

## Who should be there

The launch owner, the decision maker, and one person each for product or engineering, support, and marketing. If payments or legal text changed, the person who owns them. Keep it small enough to decide.

## Criteria are written first

Before the review, agree what "go" means. A criterion is a statement that is true or false, with evidence. "Checkout works" is weak. "A real card payment, a refund and a failed card were each tested on production on <date> by <name>" is strong.

## The checklist

Mark each line Pass, Fail or Accepted risk, with the evidence and the owner.

**Product**

- Every feature in the launch scope works on production, tested by someone who did not build it.
- Critical paths tested on the main browsers and devices the audience uses.
- Known bugs listed, each with a severity and a workaround if one exists.
- Feature flags set correctly for the launch moment, and someone knows how to flip them.

**Signup and payment**

- New account, password reset and email verification work, and the emails arrive (check the spam folder too).
- A real purchase, a refund, a declined card and a plan change were tested.
- Taxes, currencies and invoices look right for the main countries. Tax rules differ by country and change; the user should confirm setup with their accountant or tax adviser.
- Coupons or launch offers apply correctly and expire when they should.

**Load and reliability**

- Expected traffic estimated from list size and channels, with a margin.
- The landing page and signup path tested under a load the team chose, or the hosting plan confirmed to handle it.
- Monitoring and alerts on the key paths, with a named person receiving them.
- Rollback or kill switch for the new feature, tested once.
- Backups confirmed recent, and restorable because someone actually restored one recently.
- Limits of outside services checked: the email provider's sending limits, API rate limits, SMS or verification quotas, and whether the payment provider should be told about an expected jump in volume so new payments are not held for review. Read each provider's current limits for the user's plan.

**Support and docs**

- Help articles for the top questions are published or ready to publish.
- Saved replies written for expected questions and known bugs.
- Support schedule covers the launch day and the next few days in the audience's time zones.
- A clear path for escalating a serious bug from support to engineering.

**Message and channels**

- All copy approved by the decision maker. Prices, dates and claims match across page, emails and posts.
- Every link checked, including campaign tags.
- Scheduled sends set to the right time zone, still paused until the final go.

**Legal and trust**

- Terms, privacy policy and refund policy updated for anything new and reviewed by whoever owns legal review.
- Any customer quotes or logos have written permission.
- Data handling for any new data collected has been reviewed.

**Measurement**

- Tracking events tested and visible in the dashboard.
- Baseline numbers recorded.

## Making the call

- Any Fail on signup, payment, data safety or security is a no-go unless the decision maker explicitly accepts it in writing with a reason.
- Other Fails can become Accepted risks with an owner and a fix date.
- If the answer is no-go, set the next review date and decide what to tell anyone expecting the launch. A short honest delay notice beats a broken launch.

## Write-up

```text
Launch: <name>        Review date: <date>      Decision: GO / NO-GO / GO WITH RISKS
Decision maker: <name>
Attendees: <names>
Fails and fixes: <item, owner, due>
Accepted risks: <item, why accepted, watch signal>
Next step: <final review date, or launch runbook start time>
```

Share the write-up with everyone on the launch. Nothing scheduled is released until the decision maker has said go, and the agent does not unpause sends or flip flags itself.
