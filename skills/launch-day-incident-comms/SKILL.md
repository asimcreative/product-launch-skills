---
name: launch-day-incident-comms
description: Handles the communication side when something breaks during a launch, from pausing scheduled announcements and naming an incident lead to status page updates, replies on launch posts, emails to affected users and the follow-up once fixed, with templates for each update. Use when someone says "our launch is broken", "site went down during launch", "payments failing on launch day", "how do I tell users about the outage", "write a status page update", "outage apology email", or needs calm wording fast.
license: MIT
---

# Launch Day Outage and Incident Communication

When a launch breaks, two problems start at once: the technical fault and the story people tell about it. Engineers fix the first. This skill handles the second, so users get clear, honest updates and the team does not make it worse with silence or overpromising. The agent drafts updates; a named person approves and posts each one.

## First ten minutes

1. **Pause the megaphone.** Stop any scheduled emails, ads and posts that have not gone out yet. More visitors to a broken page multiplies the damage. Ask the user to confirm the pause, or do it only if they have already said so.
2. **Name an incident lead** for the technical fix and a **comms owner** for updates. On a small team these may be the same person, but say it out loud.
3. **Find out the facts that matter to users:** what is broken, who is affected, whether data or money is at risk, and whether there is a workaround.
4. **Post a first update** within the time the team set in its runbook. A short honest note now beats a full explanation later.

## Severity shapes the message

| Situation | Who to tell | Where |
| --- | --- | --- |
| Slow pages, some errors | People who hit it | Status page, replies on launch posts |
| Signup or core feature down | Everyone arriving today | Status page, banner on site, launch posts |
| Wrong charges or failed payments | Affected customers directly | Email to each affected account, plus status page |
| Possible data exposure | Affected people and possibly authorities | Follow the security owner and legal advice |

For data exposure, legal notice rules and deadlines apply in many countries and differ between them. The agent should tell the user to involve whoever owns security and legal right away and should not draft public detail until they approve.

## Update templates

First update:

```text
<Time, time zone> We are seeing <problem in plain words> for some people trying to <action>. We are working on it. Next update by <time>.
```

Progress update:

```text
<Time> We found the cause: <one line, non-technical>. A fix is being tested. <Workaround if any.> Next update by <time>.
```

Resolved:

```text
<Time> Fixed. <Action> works again for everyone as of <time>. If you tried between <start> and <end> and <what to do>, <instructions>. Sorry for the trouble on our launch day.
```

Always give the time of the next update, and keep that promise even if the only news is "still working on it".

## Replying on launch posts

- Post one clear comment on each public launch post linking to the status update, and pin it if the site allows.
- Answer individual complaints briefly and link to the update. Do not paste the same reply into every thread; adjust it to what each person said.
- Never blame a vendor, a user or "unexpected traffic" as an excuse. Say what happened and what you are doing.
- Do not delete critical comments unless they break the site's rules or expose private data.

## Money and data

- If people were charged wrongly, list the affected accounts first, then decide refunds or credits with the user. The agent does not issue refunds or move money.
- If anyone got access to something they should not have, treat it as a security incident, not a comms task.

## After the fix

- Unpause announcements only after the incident lead says the fix is stable and the user agrees. Consider whether the launch moment should move to another day instead of resuming tired.
- Email the people who hit the problem: what happened, what was fixed, what they need to do if anything, and a way to reply. If a goodwill gesture is offered, write its exact terms.
- Add the incident to the post-launch review with a timeline. Focus on causes and fixes, not on who to blame.

## What to hand back

The paused-item list, each drafted update with the time it should go out, the reply variants for launch posts, the affected-user email draft, and a timestamped log. Mark every item "waiting for approval" until the user says to post it.
