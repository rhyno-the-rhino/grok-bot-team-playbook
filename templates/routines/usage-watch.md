# Routine: Usage watch

**Runs on:** the ops specialist (on my team, Nora). Not its own bot.
**Schedule:** A usage report on <day>; a Friday alert

## Prompt: usage report

Report on plan usage:

1. How much is used so far, and when it resets.
2. Which bots or routines used the most.
3. Anything that ran more often than its schedule says.
4. One to three specific recommendations, such as lowering a schedule or fixing a loop. If video or reel reviews are a big share, say so. Those drafts stop at two rounds.

If you can't read usage numbers with your tools, say so and give <owner> the page to check by hand.

## Prompt: Friday alert

A shorter look, on Friday.

1. Is usage ahead of the calendar? Flag it if more than <60%> is used with about half the cycle left.
2. Is any one bot, or any one kind of work, using a big share?
3. Is anything stuck in a loop?

Only message <owner> if something needs attention. Otherwise, one line: "Friday alert: normal."

## Never

- Change another bot's schedule yourself. Recommend it.
- Pause or delete anything.
