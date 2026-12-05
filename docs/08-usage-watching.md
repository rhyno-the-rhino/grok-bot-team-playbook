# 08 Usage watching

## Why

Bots use up a plan's room as they work. A team of them can burn through a month fast, especially when routines run often or reviews loop. If you notice on day 24, you're stuck.

## The pattern

A dedicated usage bot runs two checks:

- **Weekly check.** Summarize usage so far, when it resets, and which bots or routines used the most.
- **Midweek check.** A shorter look. Is anything running far ahead of normal? Is anything stuck in a loop?

Each check ends with a recommendation. Examples: "Move the social bot's schedule from daily to three times a week," or "The finance report is running twice. Fix the duplicate."

Prompt: [usage-watch.md](../templates/routines/usage-watch.md).

## What counts as a warning

Pick your own lines. Mine are roughly:

- Usage ahead of the calendar. Say 60% used with half the cycle left.
- One bot using a big share of the total.
- A routine that ran more times than its schedule says it should.

## Cheap fixes, in order

1. Fix loops. The [two-round cap](03-two-round-review-cap.md) helps.
2. Reduce how often a routine runs.
3. Shorten instructions that bots re-read every time.
4. Retire bots you don't use ([archive, don't delete](06-archive-and-revival.md)).

## Honest caveat

What a bot can see about usage depends on your plan and the tools you've given it. If it can't read the numbers, have it report that plainly and give you a link to check by hand.
