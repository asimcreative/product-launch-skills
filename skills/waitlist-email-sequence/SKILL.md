---
name: waitlist-email-sequence
description: Writes the emails a waitlist gets between signup and launch, keeping people warm without spamming them, with a welcome, a why-we-build email, progress and a survey ask, a launch warning and the launch email, plus timing, segments, consent checks and list hygiene. Use when someone asks "what do I send my waitlist", "waitlist nurture emails", "pre-launch email sequence", "waitlist welcome email", "keep the waitlist engaged", "launch warning email", or their list has gone quiet for months.
license: MIT
---

# Waitlist Email Sequence Before Launch

People on a waitlist forget why they joined. A list that hears nothing for three months reacts to the launch email like a stranger's, or marks it as spam. This skill plans a small set of emails that remind, inform and ask, so the list is still warm on launch day. It drafts emails and a schedule. It never sends, schedules or imports contacts without the user's OK.

## Check before writing

- How many people are on the list, and how they joined (form, event, import). Only email people who agreed to hear from the user. Imported or bought lists are a legal and deliverability risk; tell the user plainly.
- What consent they gave: launch notice only, or updates too. Stay inside it.
- How long until launch, and whether the date is firm.
- What the team can honestly share: progress, screenshots, a beta, a price.
- Which sending tool the user has, and whether the sending domain has authentication records (SPF, DKIM, DMARC) set up. Ask the user to check with their email provider's setup guide.

## The core sequence

Five emails cover most launches. Space them to fit the time available; three to four weeks apart is a reasonable rhythm for a long wait, tighter close to launch.

**1. Welcome (right after confirmation).** Thank them, say what happens next, ask one question. Short.

**2. Why we are building this.** The problem, in plain words, and who is behind it. One image or screenshot at most. Ends with a reply question.

**3. Progress and a request.** What is done, what is next, and one way to help: a three-question survey, a call slot, or beta testing. Offer a choice so busy people can still say yes to something small.

**4. Launch warning (three to seven days before).** The date, what they get, any early price and when it ends. This gives people time to plan, and lets the team spot a deliverability problem before the big send.

**5. Launch email (day 0).** See below.

Add a short "we slipped" email if the date moves. Silence after a missed date costs more trust than the delay.

## Writing rules for these emails

- One idea per email and one main link.
- Plain text or a very light layout. A personal-looking email fits a waitlist better than a newsletter design and is easier to read on a phone.
- Subject lines say what is inside. "Early access opens Tuesday" beats a clever pun.
- Sign with a real person's name and accept replies. Read them.
- Every email carries an unsubscribe link and the sender's postal address where the law requires it. Rules differ by country, so ask where the user and the list are and have them check.

## Example: launch warning

```text
Subject: <Product> opens on <weekday, date>

Hi <first name or "there">,

You joined the <product> list in <month>. We open the doors on <date> at <time and time zone>.

What you get as an early subscriber:
- Access on day one, before we post anywhere else
- <founding offer, with its exact terms and end date>

If you no longer want this, unsubscribe below and you will not hear from us again.

<name>
```

## The launch email

- Send to the waitlist before public channels, so they feel the early access was real.
- Lead with the one action: "Create your account" or "Start your trial".
- Repeat the promised offer with its end date.
- Include a reply line for questions and make sure someone is watching that inbox.

## Segments worth using

- People who answered the survey or replied: thank them by name for what they said if appropriate.
- People with no recorded opens: send them only the warning and launch emails. Opens are unreliable in both directions, so do not delete anyone on open data alone. After launch, send people with no clicks or replies for a long stretch one short "do you still want these emails?" message and remove those who do not confirm.
- Beta testers: a different launch email that thanks them and asks for a public review only if they want to give one.

## Measuring and cleaning

Track opens with caution, since many mail apps load images automatically and inflate them. Clicks, replies and signups are more trustworthy. Watch unsubscribe and complaint counts on each send and pause the sequence if complaints jump. Before launch, remove hard bounces and obvious fake addresses.

## Deliverable

A table of emails with send date, segment, subject, goal and link, plus the full draft of each. Ask the user to approve each email and the send schedule before anything is loaded into a sending tool.
