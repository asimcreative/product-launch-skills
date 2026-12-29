---
name: waitlist-page-setup
description: Plans and writes a pre-launch waitlist page and signup flow, with the promise, the form fields, consent wording, a double opt-in confirmation email, spam protection, a fair referral option, and the data to store with each signup. Use when someone says "build a waitlist", "coming soon page", "early access signup", "pre-launch landing page", "how do I collect emails before launch", "waitlist form", or wants to test demand before building.
license: MIT
---

# Waitlist Page and Pre-Launch Signup Setup

A waitlist does two jobs: it collects people who want the product, and it tells the team who they are and why they care. A page that only collects addresses wastes the second job. This skill drafts the page copy, the form, the consent text and the confirmation flow. It does not publish the page, connect live email tools or send anything without the user's OK.

## Decide what the waitlist is for

Ask the user which of these matters most, because it changes the page:

- **Demand test.** Is there interest at all? Keep the form short and measure the signup rate from a known traffic source.
- **Early access queue.** People will be let in in waves. Ask a question or two that helps pick who goes first.
- **Launch list.** Everyone hears on launch day. Focus on the promise and the date.

## What the page needs

1. **Headline** from the positioning brief, if one exists. If not, one sentence that says who it is for and what changes for them.
2. **Two or three lines of detail.** What it does, not how it is built.
3. **What joining gets them.** Early access, a launch-day notice, a founding price. Promise only what the team will deliver. If a founding price is offered, write down its terms now.
4. **When.** A month, a season, or "we will email you first". Do not give a date the team may miss.
5. **The form.**
6. **Who is behind it.** A name, a face or a company with contact details builds trust and is required on commercial pages in some countries.
7. **Privacy link** to a policy that says what is collected and why.

## The form

Fewer fields mean more signups; useful fields mean better data. A good default:

- Email (required).
- One qualifying question with fixed choices, for example "What best describes you?" or "What do you use today?". Optional.
- One open question, "What would you want this to do for you?". Optional, and often the most valuable data on the list.

Add a hidden field for the traffic source (campaign tag or referrer) so signups can be traced to channels.

## Consent and anti-spam

- Say plainly what they will receive: "We will email you when early access opens, and a few updates before then. Unsubscribe any time."
- If marketing beyond the launch notice is planned, ask for that consent separately with an unticked box. Pre-ticked boxes are not valid consent under some laws.
- Use double opt-in (a confirmation link) where possible. It keeps typos and fake addresses off the list and gives a record of consent.
- Store the consent text, time and source with each signup.
- Rules differ by country (for example, laws in the EU, UK, Canada and the US treat consent and unsubscribe requirements differently). Ask where the audience is and tell the user to check the current rules or ask a lawyer. Do not quote legal limits from memory.

## Spam protection

Bots fill open forms. Use a hidden honeypot field, rate limiting per address and per IP, and a privacy-friendly challenge only if abuse appears. Double opt-in also filters most fake entries.

## Confirmation email

```text
Subject: Confirm your spot on the <product> list

Hi,

Click to confirm you want to hear from us about <product>:
<confirm link>

What happens next: <one sentence, for example "we open early access in waves and will email you when your turn comes">.

One question, if you have a minute: what made you sign up? Just reply to this email.

<name>, <company and postal address if required where you send from>
If this was not you, ignore this email and you will not hear from us.
```

The reply question turns the confirmation into a research tool. Ask the user who will read the replies.

## Referral queues

"Move up the list by inviting friends" can grow a list fast but can also fill it with people who wanted a prize, not the product. If the user wants one:

- Reward with earlier access, not cash or prizes that attract fake signups.
- Count only confirmed referrals.
- Explain the rules on the page and stick to them.
- Check local rules on promotions and contests if any prize is involved.

## Before going live

Test the whole flow with the user's permission: submit the form, confirm, check the data lands with source and consent stored, check the unsubscribe link works, and view the page on a phone. Then ask the user for the OK to publish.
