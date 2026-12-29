---
name: post-launch-review
description: Runs the review after a launch, comparing results with the targets written beforehand, building a timeline, finding what worked and what did not by channel and workstream without blame, and turning it into a short list of owned changes and an updated launch checklist. Use when someone asks for a "launch retrospective", "post-launch review", "launch post-mortem", "how did the launch go", "what did we learn from the launch", "retro template for a product launch", or two weeks have passed and nobody has looked back.
license: MIT
---

# Post-Launch Review and Launch Retrospective

The review is where one launch makes the next one better. Without it, the team remembers the drama and forgets the data. This skill prepares the review from the plan, the metric sheet and the logs, runs it with the user, and writes the outcome. It reads data the user gives access to and does not change any system.

## Timing

Hold it once the launch spike has settled and early retention is visible, often about two weeks after day 0. Hold a quick hot-wash on day 1 or 2 as well, just to capture what people remember before it fades. Keep both short.

## Gather before the meeting

- The launch plan, with the goal and targets as they were written before launch. Do not let anyone edit them now.
- The metric sheet and the actual numbers for each metric, with the same definitions and windows.
- Channel numbers from tagged links: visits, signups, activations, purchases per channel.
- The day-of log, the incident timeline if any, and the feedback triage summary.
- Costs: money spent on paid placements or tools, and rough team hours.
- A short pre-review question to each participant: one thing that worked, one that did not, one to change.

## Results against targets

```text
Metric            Target range    Actual    Window       Note
Primary: <name>   <low-high>      <value>   day 0-14     <context>
Secondary: ...
Guardrail: ...    <threshold>     <value>                <breached? when?>
```

Then look underneath the top number:

- **By channel.** Which sources brought people who activated and paid, not only visitors.
- **By segment.** New users against existing customers; target customers against others.
- **Over time.** Day 1, day 7 and day 14. Did people come back?
- **Against the baseline.** What would have happened anyway? Note anything else that changed in the period.

Say plainly when numbers are too small to draw a firm conclusion.

## Timeline

Build a dated timeline from the plan and logs: decisions, slips, sends, the go call, incidents, notable spikes. Mark where the plan and reality split. Most lessons sit at those points.

## Running the discussion

Ground rules: focus on how the system and the process behaved, not on whose fault anything was. People share mistakes only when it is safe to.

Work through workstreams in turn (product readiness, message, assets, channels, support, measurement, commercial), and for each ask:

1. What did we plan, and what happened?
2. Why was there a gap? Keep asking why until you reach something the team can change: a process, a tool, a deadline, a missing role.
3. What should we keep doing?

Watch for hindsight. A decision that turned out badly may still have been reasonable with what the team knew. Judge it by the information available at the time.

## From lessons to changes

Limit the output to the few changes the team will really make, usually three to five. Each one:

```text
Change:   Train support before feature freeze, not after
Why:      40% of day-0 tickets were questions covered in docs support had not seen
Owner:    <name>
When:     Before the next Tier 1 or Tier 2 launch
Check:    Support signs off the readiness checklist line
```

The 40% above is only an example of how to write the evidence; use the team's real numbers.

Update the team's launch checklist and templates with these changes so they survive staff changes.

## The write-up

One to two pages: summary in three sentences (goal, result, the main lesson), results table, channel table, timeline, what worked, what did not, the change list, and links to raw data. Share it with everyone who worked on the launch. If the review touches individual performance, take that conversation elsewhere, privately.

## Before closing

Check that targets were not quietly rewritten, that every change has an owner and a date, and that the checklist update is done or scheduled. Ask the user who should receive the write-up before sharing it.
