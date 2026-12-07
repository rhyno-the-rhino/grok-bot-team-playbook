# 08 Usage watching

## Why

Bots use up a plan's room as they work. A team of them can burn through a month fast, especially when routines run often or reviews loop. If you notice on day 24, you're stuck.

## The pattern

The ops specialist runs the checks. On my team that's Nora ([guide 02](02-routines-on-specialists.md)). She does two things:

- **A usage report.** Summarize usage so far, when it resets, and which bots or routines used the most.
- **A Friday alert.** A shorter look. Is anything running far ahead of normal? Is anything stuck in a loop? If the week looks normal, one line is enough.

When something's off, the note ends with a recommendation. Examples: "Move that routine from daily to three times a week," or "The finance update is running twice. Fix the duplicate."

Prompt: [usage-watch.md](../templates/routines/usage-watch.md).

## What counts as a warning

Pick your own lines. Mine are roughly:

- Usage ahead of the calendar. Say 60% used with half the cycle left.
- One bot, or one kind of work, using a big share of the total. Video and reel drafts were about 31% of usage here, which is why those reviews stop at two rounds ([guide 03](03-two-round-review-cap.md)).
- A routine that ran more times than its schedule says it should.

## Cheap fixes, in order

1. Fix loops. The [two-round cap](03-two-round-review-cap.md) helps, including on video and reels.
2. Put a routine on the specialist who already owns the area, so you aren't keeping a bot that only exists to run a schedule ([guide 02](02-routines-on-specialists.md)).
3. Reduce how often a routine runs.
4. Shorten instructions that bots re-read every time.
5. Retire bots you don't use. [Archive first](06-archive-and-revival.md), then you delete the bot from the sidebar.

## Honest caveat

What a bot can see about usage depends on your plan and the tools you've given it. If it can't read the numbers, have it report that plainly and give you a link to check by hand.
