---
name: launch-email-to-customers
description: Writes the product launch email for existing customers and subscribers, choosing segments, subject lines, preview text, body, call to action and send time, with consent, unsubscribe and deliverability checks (SPF, DKIM, DMARC) and a small test send first. Use when someone asks "write our launch email", "announce a new feature by email", "product launch email template", "product update newsletter", "email our customers about the new plan", "subject line for launch email", or needs to tell the list without annoying it.
license: MIT
---

# Product Launch Email to Customers

Existing customers are often the people most likely to try a launch, and the most likely to be annoyed by a careless email. This skill writes the launch email for them, picks who gets which version, and sets up a safe send. The agent writes and prepares. It does not import contacts, schedule or send without the user's OK.

## Who gets what

Split the list by what the launch means to each group. Common segments:

- **Customers who will use it right away.** The feature fits their plan or their known use. Lead with how it helps their current work.
- **Customers on a plan that does not include it.** Say plainly what they would need to change, without pressure.
- **Free users and trial users.** Lead with the problem it solves and the next step.
- **Subscribers who are not customers.** Only if they agreed to product news.
- **People affected by a change**, such as a removed feature or a price change. They need a separate, clear email, not a sentence buried in a launch message.

Exclude people who unsubscribed, bounced or complained, and anyone whose consent does not cover this kind of email. Consent and unsubscribe rules differ by country; ask where the list is based and tell the user to check the rules that apply.

## Subject and preview text

The subject says what the reader gets; the preview text, the line most inboxes show after it, adds the second reason to open.

Write several options per segment from different angles, for example:

```text
Subject: New in <product>: <outcome>
Preview: <one detail that makes it concrete>

Subject: <Feature> is live for your <plan> account
Preview: Here is how to turn it on in under a minute

Subject: You asked for <thing>. It is here.
Preview: Use only if customers actually asked, and say how many if known
```

Avoid all caps, false urgency, and "Re:" or "Fwd:" tricks. They hurt trust and can break consumer protection or anti-spam rules.

## The body

```text
Hi <first name or "there">,

<One sentence: what launched and the outcome for this reader.>

<Two or three sentences or short bullets: what it does, with one screenshot or GIF.>

<What it costs them, or that it is included in their plan.>

<One button: the action.>

<One line for questions: "Reply to this email" if someone reads replies.>

<Name, role>
<Unsubscribe link and postal address where required>
```

For existing customers, link straight into the product where the feature lives, not to the marketing page, so they can try it in one click.

## Send time and test

- Send after the product is live and the announcement post is published, so links work.
- Pick a send time for the readers' time zones. If the list spans many, consider sending by region.
- For large lists, send first to a small random slice and watch bounces, complaints and replies for a short while before the rest. Ask the user what slice size they are comfortable with.
- Send a test to several inboxes on different mail providers and phones. Check images off, dark mode and every link.
- Confirm the sending domain authentication (SPF, DKIM and DMARC) is set up with the email provider. Ask the user; do not guess.
- Large mailbox providers publish requirements for bulk senders, such as authentication, an easy one-click unsubscribe and a low complaint rate. They change over time, so have the user read each provider's current sender guidelines before a big send.
- A list that has not been emailed for months is the riskiest send of all. Start with the people who opened or clicked recently, then widen.

## Checking the result

Clicks and actions in the product matter more than opens, because mail apps often load images on their own and inflate open counts. Watch unsubscribes and spam complaints per segment. A spike in complaints from one segment means the email did not fit what they signed up for; note it for the post-launch review.

## What not to do

- One email that tries to serve all segments with paragraphs of "if you are on plan X".
- A launch email that is also a survey, a sale and a hiring notice.
- Sending again to non-openers with the same email and a new subject, unless the user decides to and the list rules allow it.

## Output

Per segment: who is included and excluded, two or three subject and preview pairs, the body, the link target and the proposed send time. Plus a send checklist. Wait for the user to approve each segment's email before it goes into the sending tool.
