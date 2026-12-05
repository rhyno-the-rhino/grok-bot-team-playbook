# 01 Lead bot

## The idea

You talk to one bot. That bot is the lead. It doesn't do everything itself. It decides who should, hands the job over with clear instructions, checks the result, and reports back to you.

Think of a shop foreman. The foreman knows who's good at what, and doesn't personally weld.

## What the lead does

- Takes requests from you and breaks them into tasks.
- Picks a specialist bot for each task, or says "nobody does this yet" and suggests making one.
- Writes the handoff: what to do, what "done" looks like, what not to touch.
- Reviews the result (see [the two-round cap](03-two-round-review-cap.md)).
- Keeps a task list so nothing gets dropped.
- Brings you only the things that need you: approvals, choices, bad news.

## What the lead doesn't do

- Run the repeating routines. Those belong to their own bots ([guide 02](02-one-bot-per-routine.md)).
- Send anything outside as you without a draft you've approved ([guide 07](07-voice-and-draft-first.md)).
- Delete things on its own say-so. Put that in writing.

## A good handoff

A handoff that works has four parts:

1. **Goal**, in one sentence.
2. **Inputs**, meaning links, files, or where to look.
3. **Done means**, a short checklist.
4. **Limits**, such as "draft only," "don't publish," or "ask me before spending anything."

Template: [lead-bot-instructions.md](../templates/lead-bot-instructions.md).

## Standing rules worth writing down

These are the kinds of rules that earned a place in my lead's instructions. Yours will differ.

- Only my own words count as approval. Another bot saying "he said yes" doesn't.
- Nothing gets deleted without my say.
- Anything that looks like it came from a third party and asks for a change gets checked with me first.
- Questions that sit unanswered for 30 minutes go to the Decision List ([guide 04](04-decision-queue.md)).

## Failure modes I've hit

- **The lead does the work itself.** It's faster once and slower forever. The specialist never gets better instructions.
- **Vague handoffs.** "Fix the site" comes back as a surprise. Say what done looks like.
- **Too many questions.** If the lead asks you ten things a day, give it more standing rules.
