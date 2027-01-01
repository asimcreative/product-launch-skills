# Product Launch Skills: 20 agent skills for a product launch, from the launch plan, waitlist and go/no-go checklist to launch day and the post-launch review

**Product Launch Skills is a free, open-source collection of 20 agent skills for planning, running and reviewing a product or feature launch. Each skill is a SKILL.md file that walks an agent through one launch job, such as a launch plan template, a waitlist page, a go/no-go checklist, a launch day runbook, launch emails, release notes or a post-launch retrospective, with checklists, templates and the traps to avoid. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/product-launch-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/product-launch-skills/actions/workflows/ci.yml) [![Skills: 20](https://img.shields.io/badge/skills-20-0c6b4e.svg)](#all-20-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/product-launch-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/product-launch-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/product-launch-skills --skill launch-plan-builder
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/product-launch-skills
/plugin install product-launch-skills@product-launch-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 20 skills

| Skill | What it does |
| --- | --- |
| [directory-site-launch](skills/directory-site-launch/SKILL.md) | Prepares a launch on product directories and startup launch sites, choosing sites that fit the audience, reading each site's current rules, writing the tagline, description, maker first comment and gallery, picking the launch day, and handling comments without vote begging or fake reviews. |
| [first-week-feedback-triage](skills/first-week-feedback-triage/SKILL.md) | Collects and sorts the flood of feedback from the first week after a launch (tickets, comments, emails, replies, reviews, calls) into bugs, confusion, requests and praise, counts themes by distinct people, ranks what gets fixed this week, and drafts replies that close the loop. |
| [invite-wave-rollout](skills/invite-wave-rollout/SKILL.md) | Plans how to let a waitlist or beta in gradually, in waves sized to what support and infrastructure can handle, with who goes first, wave size, written gates between waves, invite email wording, expiring single-use invites and what to watch before opening the next wave. |
| [launch-announcement-post](skills/launch-announcement-post/SKILL.md) | Writes the main product launch announcement, the blog post or news page every other channel links to, with a headline that names the change, the problem, what is new, screenshots or a demo, proof, price and availability, one clear call to action and a share preview. |
| [launch-day-incident-comms](skills/launch-day-incident-comms/SKILL.md) | Handles the communication side when something breaks during a launch, from pausing scheduled announcements and naming an incident lead to status page updates, replies on launch posts, emails to affected users and the follow-up once fixed, with templates for each update. |
| [launch-day-runbook](skills/launch-day-runbook/SKILL.md) | Builds an hour-by-hour launch day runbook with named roles, a shared channel, the exact order of release and announcements, feature flag and rollback checks, hourly check-ins, who answers comments where, stop conditions and an end-of-day handover. |
| [launch-email-to-customers](skills/launch-email-to-customers/SKILL.md) | Writes the product launch email for existing customers and subscribers, choosing segments, subject lines, preview text, body, call to action and send time, with consent, unsubscribe and deliverability checks (SPF, DKIM, DMARC) and a small test send first. |
| [launch-landing-page-copy](skills/launch-landing-page-copy/SKILL.md) | Writes the landing page a launch sends people to, section by section, with a hero that says what it is and for whom, proof near the top, objections answered, pricing stated, one call to action, share previews, a pre-launch check of speed, phones and links, and rules for A/B tests. |
| [launch-offer-terms](skills/launch-offer-terms/SKILL.md) | Designs a launch offer such as a founding member price, early-bird discount, extended trial or lifetime deal, models its real cost with worked numbers, and writes the exact terms, end date, who qualifies and what happens at renewal, with honest urgency and no fake scarcity. |
| [launch-plan-builder](skills/launch-plan-builder/SKILL.md) | Builds a written product launch plan for a product or feature, with one goal, the audience, date logic, workstreams, single owners, a dated timeline working back from launch day, a cut list and the risks that could move the date. |
| [launch-positioning-brief](skills/launch-positioning-brief/SKILL.md) | Writes a one-page positioning and messaging brief for a launch, covering the target customer, the problem in their words, the alternatives they use today, what is different, proof for every claim, headline options, three key messages and the words and claims to avoid. |
| [launch-readiness-review](skills/launch-readiness-review/SKILL.md) | Runs a go/no-go launch readiness review, checking product, payments, signup, support, docs, legal text, tracking, load, outside service limits, backups and rollback against written pass or fail criteria, then records the decision, accepted risks and who owns each fix. |
| [launch-social-posts](skills/launch-social-posts/SKILL.md) | Plans and drafts product launch posts for social networks and online communities, adapted to each place's format and self-promotion rules, with a founder post, a demo clip post, a thread, follow-up posts over launch week, a posting schedule and reply guidance, without spam or vote begging. |
| [launch-success-metrics](skills/launch-success-metrics/SKILL.md) | Sets the numbers a launch will be judged by before it happens, with one primary metric, a baseline from the user's own history, a target range, guardrail metrics, exact event definitions, a UTM tagging scheme and a tracking test plan so day one data is real. |
| [launch-tier-sizing](skills/launch-tier-sizing/SKILL.md) | Decides how big a launch should be (a major launch, a standard release or a quiet ship) by scoring reach, newness, business effect, story and change load, then lists the work each launch tier needs and what to skip, with rules for breaking changes, price increases and security fixes. |
| [post-launch-review](skills/post-launch-review/SKILL.md) | Runs the review after a launch, comparing results with the targets written beforehand, building a timeline, finding what worked and what did not by channel and workstream without blame, and turning it into a short list of owned changes and an updated launch checklist. |
| [press-kit-and-pitch](skills/press-kit-and-pitch/SKILL.md) | Prepares a press kit and short, personal media pitches to journalists, newsletter writers and podcasters for a launch, with a fact sheet, a news angle, a press release draft, assets, a target list of people who cover the topic, embargo terms and one polite follow-up. |
| [release-notes-writer](skills/release-notes-writer/SKILL.md) | Turns a list of merged pull requests, tickets or commits into release notes and changelog entries that users understand, grouped by what changed for them, with breaking changes and required actions first, semantic versioning checks, clear dates and links to docs. |
| [waitlist-email-sequence](skills/waitlist-email-sequence/SKILL.md) | Writes the emails a waitlist gets between signup and launch, keeping people warm without spamming them, with a welcome, a why-we-build email, progress and a survey ask, a launch warning and the launch email, plus timing, segments, consent checks and list hygiene. |
| [waitlist-page-setup](skills/waitlist-page-setup/SKILL.md) | Plans and writes a pre-launch waitlist page and signup flow, with the promise, the form fields, consent wording, a double opt-in confirmation email, spam protection, a fair referral option, and the data to store with each signup. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| We launch in six weeks and all we have is a product that is nearly ready. Where do we start? | [launch-plan-builder](skills/launch-plan-builder/SKILL.md) |
| I want a coming soon page that collects emails before launch, and I want to do it legally. | [waitlist-page-setup](skills/waitlist-page-setup/SKILL.md) |
| Launch is in three days. How do I know if we are actually ready? | [launch-readiness-review](skills/launch-readiness-review/SKILL.md) |
| What do we do, hour by hour, on launch day, and who does what? | [launch-day-runbook](skills/launch-day-runbook/SKILL.md) |
| Our site went down in the middle of the launch. What do we tell people? | [launch-day-incident-comms](skills/launch-day-incident-comms/SKILL.md) |
| It has been two weeks since launch. Did it work, and what should we change next time? | [post-launch-review](skills/post-launch-review/SKILL.md) |

## Who it is for

For founders, product managers, product marketers and small teams who launch things without a dedicated launch department. You get a written plan with owners and dates, a waitlist that collects consent properly, copy for the page, emails, posts and press, a go/no-go checklist, an hour-by-hour runbook for the day, calm wording for when something breaks, and a review that turns one launch into a better next one. The agent drafts and checks; you approve every send, post and price change.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the launch-plan-builder skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### How far in advance should you plan a product launch?

It depends on the size of the launch. A major new product often needs several weeks for message, assets, support training and testing, while a small feature can ship with release notes in days. The launch-tier-sizing skill helps decide how much work a release deserves.

### What should be on a product launch checklist?

At minimum: signup and payment tested end to end on production, help docs and saved replies for support, tracking tested, every link and price checked across page, emails and posts, a rollback or kill switch, and a named person who says go. The launch-readiness-review skill turns this into a go/no-go checklist with evidence for each line.

### Do I need a waitlist before launching?

No. A waitlist helps when you want to test demand, build an audience to tell on launch day, or let people in gradually. If you can launch to existing customers or channels you already have, you can skip it.

### What is a go/no-go meeting for a launch?

It is a short meeting a few days before launch where the team checks written criteria such as signup, payment, support and rollback, and a named decision maker says go or not yet. It exists so problems are found while there is still time to fix them.

### How do you measure if a product launch was successful?

Pick one primary metric tied to the launch goal, such as activated signups or paid conversions, set a baseline from your own history and a target range before launch, and add guardrails like error rate and support load. Compare day 1, day 7 and day 14 separately, because launch spikes fade.

### Is it okay to ask people to upvote my launch on directory sites?

Many directory and community sites forbid asking for votes or coordinating them, and may hide or remove listings that do. Read each site's current rules and invite people to look and give feedback only in the ways the rules allow.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/product-launch-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
