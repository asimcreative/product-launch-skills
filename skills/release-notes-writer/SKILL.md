---
name: release-notes-writer
description: Turns a list of merged pull requests, tickets or commits into release notes and changelog entries that users understand, grouped by what changed for them, with breaking changes and required actions first, semantic versioning checks, clear dates and links to docs. Use when someone asks "write release notes", "changelog entry", "what's new post", "turn these commits into release notes", "release notes template", "announce this update to users", or the changelog is a list of ticket numbers nobody reads.
license: MIT
---

# Release Notes and Changelog Writer

Release notes are the launch for every change too small for a launch. Users read them to answer one question: what is different for me, and do I need to do anything? This skill writes notes that answer that question from whatever raw input the team has. It drafts text. Publishing to the changelog, the app or an email is up to the user.

## Inputs

- The list of changes: merged pull requests, tickets, commits, or a teammate's notes.
- The version number or release name and the date.
- Who reads these notes: end users, admins, developers using an API, or several of these.
- Any change that removes, renames or breaks something, and any action users must take.
- Links to updated docs.

If the input is commit messages only, ask the user or the engineers what each user-facing change does. Commit messages describe code, not outcomes, and guessing leads to wrong notes.

## Sort before writing

Put each change into one bucket, and drop the rest:

1. **Action required.** Breaking changes, removals, deprecations with dates, required upgrades, security fixes users must apply.
2. **New.** Things users can do that they could not before.
3. **Improved.** Existing things that work better, faster or more clearly.
4. **Fixed.** Bugs users could have noticed.
5. **Internal.** Refactors, test changes, dependency bumps with no user effect. Leave these out of user notes, or list them in a separate developer section if the audience wants it.

## Writing each line

- Start with what the user can now do or what no longer goes wrong. "You can now export invoices as CSV from the Reports page" rather than "Added CSV export endpoint".
- Say where to find it.
- For fixes, describe the symptom the user saw: "Fixed: dates showed in the wrong time zone on shared reports."
- Keep internal names out unless users see them in the interface.
- Credit outside contributors if the project does that and they agree.

## Breaking changes

Each one gets its own short block at the top:

```text
Action required: <what changed>
Who is affected: <plans, versions, setups>
What to do: <steps>
By when: <date, if there is one>
Why: <one sentence>
More: <link to migration guide>
```

If a removal is announced in advance, keep the same block in each release until the date passes.

For a security fix, say what users must do and which versions are affected, but leave out details that would help someone attack users who have not updated yet. Ask the security owner what may be said and when.

## Example

Hypothetical input: "PR 412 csv export", "PR 415 fix tz bug in shared reports", "PR 420 bump deps", "PR 421 remove legacy API v1 (announced in March)".

```text
## 3.0.0, <date>

Action required: API v1 has been removed
Who is affected: integrations still calling /api/v1
What to do: switch to /api/v2 using the migration guide
More: <link>

New
- Export invoices as CSV from Reports > Invoices > Export.

Fixed
- Shared reports showed dates in the viewer's time zone instead of the report's time zone.
```

The dependency bump is left out because users see no change. The version is a major one because removing API v1 breaks existing integrations.

## Versions and dates

- Use the project's version scheme consistently. If it follows semantic versioning, breaking changes belong in a major version, new features in a minor one and fixes in a patch; flag it if the proposed version number does not match the changes. Before 1.0.0, semantic versioning allows anything to change, so many projects bump the minor number for breaking changes; say which rule the project uses.
- Write dates in an unambiguous form, such as 2026-03-14 or 14 March 2026, not 03/04/26.
- Newest release at the top.

## Where notes go

- The changelog page or file: every release, complete.
- An in-app notice: only New and Action required items worth interrupting someone for.
- A periodic email roundup: bundle several releases by theme.
- Developer notes: the API and integration changes, with code examples if useful.

## Check before handing over

Every line is something a user can notice. Action items are at the top with dates. Links work. Nothing is announced that is behind a flag not yet on for users. Then give the draft to the user for review and publishing.
