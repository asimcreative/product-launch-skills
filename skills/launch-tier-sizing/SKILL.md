---
name: launch-tier-sizing
description: Decides how big a launch should be (a major launch, a standard release or a quiet ship) by scoring reach, newness, business effect, story and change load, then lists the work each launch tier needs and what to skip, with rules for breaking changes, price increases and security fixes. Use when someone asks "is this worth a big launch", "how big should this release be", "launch tiers", "tier 1 vs tier 2 launch", "should we announce this feature or just ship it", or the team treats every change like a major event.
license: MIT
---

# Launch Tiers: How Big Should This Release Be

Not every release deserves a launch. Treating small changes as big events tires the audience and the team, and big changes shipped quietly waste the moment. This skill sorts a release into one of three tiers and tells the user what effort each tier earns. It gives a recommendation with the reasons; the user makes the call.

## Facts to gather

- What changes for the customer, in one or two sentences.
- Who it affects: all users, one plan, one segment, new prospects only.
- Whether it is new to the market, new to this product, or an improvement to something that exists.
- Expected effect on revenue, retention or acquisition, as the user sees it. Do not invent a number; if they have none, score it as unknown.
- Risk: data migration, pricing change, removed features, security or compliance effects.
- Team capacity in the next four to six weeks.
- What else is launching nearby, from this team and from others in the company.

## Scoring

Score each factor 1 (low) to 3 (high). Ask the user to score with you; their knowledge of the market beats any outside guess.

| Factor | 1 | 2 | 3 |
| --- | --- | --- | --- |
| Reach | One segment or plan | Most current users | Current users and new prospects |
| Newness | Fix or small polish | Clear new ability | New product or new category for the company |
| Business effect | Little or unknown | Supports a known goal | Central to this quarter's numbers |
| Story | Hard to explain why it matters | Useful to know | People would tell a friend |
| Change load | Nothing to relearn | Some new steps | Users must change how they work |

Total of 5 to 7 suggests Tier 3, 8 to 11 suggests Tier 2, 12 to 15 suggests Tier 1. Treat the total as a prompt for discussion, not a verdict. One factor can override the rest: a forced change to how people work (change load 3) needs careful communication even if nothing else scores high.

## What each tier earns

**Tier 1, major launch.** New product, new pricing, or a big change that affects most users or opens a new market.

- Full launch plan with owners and a dated timeline (`launch-plan-builder`).
- Positioning brief, landing page, demo video, docs.
- Waitlist or early access if there is time to build interest.
- Email to the full list, social posts, community and directory posts, press outreach.
- Support training, go/no-go reviews, a launch day runbook, a post-launch review.

**Tier 2, standard release.** A clear new ability for existing users.

- Short brief: what, who, why it matters, one proof point.
- Release notes, a help article, an in-product notice, an email to the affected segment.
- A blog or social post if the story is good.
- A quick readiness check and a short review two weeks later.

**Tier 3, quiet ship.** Fixes, polish and small improvements.

- Changelog entry and updated docs.
- A saved reply for support if anyone might ask.
- No separate email. Bundle Tier 3 items into a periodic "what's new" roundup.

## Edge cases

- **Breaking changes or removals.** Whatever the score, give users advance notice, a date, a migration path and a way to ask questions. Check any contract or terms that promise notice periods; ask the user to confirm the required notice with whoever owns contracts.
- **Price increases.** Treat as at least Tier 2 for communication, even though it is not a feature. Notice rules for price changes can differ by country and by contract, so tell the user to check them.
- **Security fixes.** Coordinate disclosure timing with the security owner. Do not announce detail that helps an attacker before users have the fix.
- **Bundling.** Several Tier 3 changes that together solve one problem can make a Tier 2 story. Look for the shared theme.
- **Too many Tier 1s.** If the calendar shows more than one major launch in the same few weeks, they compete for the same audience attention. Suggest spacing them out.

## Output

Return a short note:

```text
Release: <name>
Scores: reach X, newness X, business X, story X, change load X = total
Suggested tier: <1, 2 or 3>, because <two reasons>
Overrides considered: <any>
Work for this tier: <list>
Skip: <list of things not worth doing for this one>
Open questions for the user: <list>
```

Ask the user to confirm the tier before any plan is built around it.
