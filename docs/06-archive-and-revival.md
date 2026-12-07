# 06 Archive and revival

## The problem

You don't need a bot anymore, but you might later. Deleting it first throws away everything it learned. Leaving it running costs attention.

Archive it completely. Then the bot tells you. You delete it from the sidebar only after that.

## The pattern

**Archive first. You delete only after that.**

1. **Capture** the bot onto one Notion page, labeled by bot name and date. Include the documents, profile, rules, memory, routines, open work, and a photo.
2. **Have the bot write its own revival prompt.** This is a short brief that would let a new bot pick up the job. Who it works for, what it does, what it learned the hard way, and what's unfinished. Template: [revival-prompt.md](../templates/revival-prompt.md).
3. **Strip secrets and work-sensitive material** before the page is saved. Passwords, tokens, keys, and work notes that don't belong in a shared page stay out ([guide 05](05-memory-backups.md)).
4. **Nothing is deleted without your OK.** The bot does not delete itself, and another bot doesn't delete it either.
5. **The bot messages you** with the words "I'm archived."
6. **You delete the bot from the sidebar.** That's your step, after the archive page is stored and the message has arrived.

This is the process I used on Dec 6, 2026, when the single-routine bots were archived and then deleted.

## Reviving

To bring a bot back, make a new bot, paste the revival prompt, and attach the archived notes. Then ask it to restate its job and what it thinks is unfinished. Correct anything it gets wrong, and then turn its routines on, on that same bot.

If the job was a single repeating chore, don't revive it as its own bot. Put the routine on the specialist who owns that area ([guide 02](02-routines-on-specialists.md)).

## Why the bot writes its own prompt

It knows what tripped it up. A prompt written by the bot that did the job includes quirks that nobody wrote down, like "this site's login times out after ten minutes" or "the client hates exclamation points."

Check it, though. A bot can also state something wrong with confidence.

## Keep secrets out

Same rule as backups. Strip passwords, tokens, keys, and work-sensitive material from everything you archive ([guide 05](05-memory-backups.md)).
