---
name: launch-day-runbook
description: Builds an hour-by-hour launch day runbook with named roles, a shared channel, the exact order of release and announcements, feature flag and rollback checks, hourly check-ins, who answers comments where, stop conditions and an end-of-day handover. Use when someone asks "launch day checklist", "what do we do on launch day", "launch day schedule", "run of show for our launch", "who does what on launch day", "go-live plan", or wants a calm, planned day instead of improvising.
license: MIT
---

# Launch Day Runbook and Hour-by-Hour Checklist

On launch day people are tired, excited and checking numbers every two minutes. A runbook decides the order of events in advance so nobody has to think about sequence under pressure. This skill writes that runbook. On the day itself the agent can track progress and draft replies, but each release, send and post still needs the user's go.

## Inputs

- The go decision from the readiness review, and any accepted risks to watch.
- Launch time and the time zones of the team and the main audience.
- The list of channels and what goes out on each, with the approved copy.
- Who is available, for which hours.
- The metric sheet and guardrail thresholds.

## Choosing the hour

Pick a start time when the team is fresh and engineering can respond for at least several hours after. Some directory and community sites reset their daily lists at a fixed time; if one matters, read the site's current rules for the timing rather than going by memory. Avoid launching just before a weekend or holiday unless someone is on call through it.

## Roles

Every role has one name. One person can hold two small roles on a small team, but write it down.

- **Lead.** Runs the timeline, makes calls, says go for each step.
- **Engineer on call.** Watches errors and performance, owns the rollback.
- **Support.** Answers tickets and chat, spots repeated issues and reports them.
- **Channels.** Publishes approved posts, answers comments on public channels.
- **Scribe.** Keeps a timestamped log of what happened and what was decided. Often skipped, always missed later.

## Sequence

Order matters: product first, then the people closest to you, then the public. Times are relative to launch (T).

```text
T-120 min  Team check-in: roles, channel, known risks, stop conditions
T-90       Final smoke test on production (signup, payment, core feature)
T-60       Feature flags checked by name; status page and help docs ready to publish
T-30       Lead confirms GO in the shared channel
T-0        Release: flip flags or deploy; publish help docs and landing page
T+10       Engineer confirms healthy; lead says go for announcements
T+12       Announcement post and changelog published, so every later link works
T+15       Email to waitlist and customers (scheduled send unpaused by owner)
T+30       In-product notice for existing users
T+45       Social posts and community posts, one at a time
T+60       Directory listing and partner notices, if planned
T+60 to +480  Check-ins every hour: errors, support queue, metrics, comments
End of day  Handover note to the next shift or to tomorrow morning
```

Before T-0, the engineer on call confirms the exact flag names, who has permission to change them, and that turning a flag off takes effect without a new deploy. Test the off switch once on production with a test account.

Space public posts so each one can be watched and answered. Posting everywhere at the same minute leaves comments unanswered.

## Hourly check-in

Five minutes, the same questions each time:

1. Errors or slow pages? Any guardrail near its threshold?
2. Support: queue size, the top repeated question, anything that needs a doc or saved reply now?
3. Channels: comments waiting for an answer, anything negative that needs the lead?
4. Numbers: primary metric so far versus the expected range. Note it, do not react to one hour of data.
5. Any decision needed?

The scribe logs the answers.

## Stop conditions

Write these before the day. If one is hit, the lead pauses further announcements:

- Signup or payment failure rate above the threshold set in the metric sheet.
- Data exposure, a security issue, or wrong charges.
- Site down or unusable for more than the agreed number of minutes.

Pausing announcements stops more people arriving to a broken product. Then follow `launch-day-incident-comms`.

## Answering in public

- Reply to every genuine question on the launch posts within the first hours. Short and specific.
- Thank critics for concrete feedback and say what happens next. Do not argue.
- Never ask friends, staff or users to post fake reviews, or to vote or comment as a group if the site forbids it. Many communities and directory sites ban vote requests and coordinated activity. Read the rules and follow them.
- Do not promise features or dates on the spot. "Noted, we will look at it" is fine.

## End of day

Write a short handover: what launched, numbers so far, open bugs with owners, top feedback themes, anything promised to someone, and who is on call overnight. Thank the team. Schedule the follow-up items for day +1.
