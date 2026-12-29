---
name: invite-wave-rollout
description: Plans how to let a waitlist or beta in gradually, in waves sized to what support and infrastructure can handle, with who goes first, wave size, written gates between waves, invite email wording, expiring single-use invites and what to watch before opening the next wave. Use when someone asks "how do we invite the waitlist", "early access rollout plan", "beta invites in batches", "staged rollout", "how many users to let in at once", "invite-only launch", or fears a launch will overload the team.
license: MIT
---

# Beta and Early Access Invite Rollout in Waves

Letting everyone in at once is a bet that nothing will break and that support can answer everybody. Waves make that bet smaller. Each wave teaches the team something before the next, larger group arrives. This skill plans the waves and the checks between them. Inviting people sends messages and grants access, so the agent prepares lists and drafts and waits for the user's OK on each wave.

## Questions first

- How many people are waiting, and what data exists on each (signup date, role, answers, source)?
- What limits the pace: support hours, onboarding calls, server cost, a manual setup step, licence seats?
- How many new users per day can the team handle well? Ask the user to estimate from real support hours, not optimism. If unknown, the first wave is how you find out.
- Is there a public launch date that the waves must finish before?
- Was anything promised to signups, such as "first come, first served"? Keep that promise.

## Choosing who goes first

Pick the first wave for learning, not for size. Good early picks:

- People whose answers match the target customer closely.
- People who wrote a detailed reply about their problem.
- A spread across the main segments, so the team sees different setups.
- A few friendly existing customers or contacts who will report problems honestly.

If the page promised signup order, sort by signup date and pick within that order. Explain the method on the waitlist page or in the emails so nobody feels skipped unfairly.

## Sizing the waves

A simple pattern is to grow each wave by a factor the team chooses, for example two or three times the last, only after the gate passes. Hypothetical example with a capacity estimate of 100 new users a day:

```text
Wave 1   25 people     hand-picked, watch closely for 3 to 5 days
Wave 2   75 people     gate passed, mixed segments
Wave 3   200 people    over two days
Wave 4   500 people    over five days
Then     open signup   if every gate held
```

That is 800 people across four waves, and waves 3 and 4 are spread so no day goes over the 100 estimate. Adjust to the real list size and capacity. A list of 300 might need only three waves.

## Gates between waves

Write the gate before the wave goes out. Typical checks:

- No open critical bugs. Known minor bugs have a note in the help docs.
- Onboarding works without a human for most people. Track how many get stuck at each step.
- Support backlog is under the agreed level, and first reply time is within target.
- Error rate and infrastructure use are within limits, with room to spare for the next wave.
- Feedback from the last wave has been read and sorted (see `first-week-feedback-triage`).

If a gate fails, hold the next wave and tell waiting people when to expect news. Holding is normal; it is what waves are for.

## The invite email

```text
Subject: Your <product> early access is ready

Hi <first name or "there">,

Your spot came up. Here is your invite:
<invite link>

The link works until <date>. After that we pass the spot to the next person, but you can ask for a new one by replying.

Getting started takes about <time, measured in testing>. If anything is confusing, reply to this email. A person reads every reply.

<name>
```

Expiring invites keep the waves moving, but only if the team really reissues them on request.

## Traps

- **Invite links that can be shared or reused without limit.** Use single-use links or tie them to the invited address.
- **Waves sent at the end of the week** when nobody is around to help. Send at the start of the team's working days.
- **Time zones.** A morning send for the team may land at night for half the wave.
- **Forgetting the people still waiting.** Send them a short update after each wave so they know the line is moving.
- **Counting invites as users.** Track accepted invites and activated users per wave separately.

## Output

A wave table (wave, size, selection rule, send date, gate checks, owner), the invite and reminder drafts, and the waiting-list update draft. For each wave, list the exact people to invite and ask the user to approve the list before anything goes out.
