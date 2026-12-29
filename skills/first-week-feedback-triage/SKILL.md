---
name: first-week-feedback-triage
description: Collects and sorts the flood of feedback from the first week after a launch (tickets, comments, emails, replies, reviews, calls) into bugs, confusion, requests and praise, counts themes by distinct people, ranks what gets fixed this week, and drafts replies that close the loop. Use when someone says "we got tons of feedback after launch", "how do we sort user feedback", "triage post-launch issues", "what do we fix first after launch", "feature requests are piling up", or needs a feedback log template.
license: MIT
---

# Post-Launch Feedback Triage for the First Week

The week after a launch brings more feedback than any other week, from more kinds of people, through more channels. Most teams react to the loudest message. This skill turns the pile into a short ranked list so the team fixes what hurts the most people first and tells them when it is done. The agent reads, sorts and drafts. It does not reply publicly, close tickets or change the product without the user's OK.

## Where feedback hides

Ask the user to give access to, or export, each source:

- Support tickets and chat.
- Replies to launch emails.
- Comments on the announcement post, social posts, communities and directory listings.
- App store or marketplace reviews, if any.
- In-product feedback forms and survey answers.
- Notes from sales or onboarding calls.
- Error logs and failed payment reports. Users often hit problems they never report.

Strip personal details the team does not need before pasting feedback into shared documents.

Take two kinds of report out of the normal queue at once: anything that looks like a security problem or someone seeing another account's data goes privately to the security owner, and any wrong charge goes to whoever owns billing. Do not discuss either in public threads.

## Sort each item

Give every item one type:

- **Bug.** Something does not work as designed.
- **Confusion.** It works, but people could not find it, misread it, or expected something else. Usually a copy, onboarding or docs fix.
- **Request.** Something it does not do. Record the problem behind the request, not only the suggested feature.
- **Fit.** "This is not for me" with a reason. Useful for positioning.
- **Praise.** What people liked, in their words. Useful for copy, with permission.

Add the segment (new user, existing customer, trial, plan), the source, and the date.

## Theme and count

Group items that describe the same underlying issue, even if worded differently. For each theme note:

```text
Theme:      Cannot find the export button
Type:       Confusion
Count:      14 mentions (9 tickets, 3 comments, 2 calls)
Segments:   mostly new users on the free plan
Impact:     blocks the main task for those users
Quotes:     2 or 3 short ones
Owner:      <name>
Decision:   Fix this week / Next cycle / Not planned / Need more info
```

Counts mean mentions from distinct people, not messages. One angry person sending five emails is one mention.

## Ranking

Use a simple order and explain it to the user:

1. Data loss, wrong charges, security and anything that blocks signup or payment. Fix now.
2. Bugs or confusion that block the main task for many people.
3. Confusion fixable with a small copy, docs or onboarding change. These are often cheap and help many.
4. Requests that many target customers share and that fit the plan.
5. Everything else, logged.

Be careful with requests from people outside the target audience. Many votes from the wrong users can pull the product away from the right ones.

## Close the loop

Telling people their report led to a fix is cheap and it shows the next report is worth sending. Draft short replies:

- **Bug fixed:** "Thanks for reporting <issue>. It is fixed as of today. If you still see it, reply here."
- **Confusion fixed:** "You were right that <thing> was hard to find. We moved it to <place> and updated the help page."
- **Request logged:** "We are not building <thing> right now, but I have noted the problem you described: <problem>. I will write back if that changes." Only promise to write back if someone will.

Keep a list of who to tell when each theme is resolved. Ask the user to approve the replies and who sends them.

## Daily rhythm in launch week

A fifteen-minute meeting each day: new themes, count changes, decisions, owners. Update the help docs and saved replies the same day for any confusion theme. Post a short "fixed this week" note in public at the end of the week if there were visible fixes.

## Output

A feedback log (item, type, theme, segment, source, date), a theme table ranked with decisions and owners, reply drafts, and a short summary for the post-launch review: top five themes, what was fixed, what was deferred and why.
