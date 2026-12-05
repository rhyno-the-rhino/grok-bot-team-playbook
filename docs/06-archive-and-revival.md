# 06 Archive and revival

## The problem

You don't need a bot anymore, but you might later. Deleting it throws away everything it learned. Leaving it running costs attention.

## The pattern

**Archive, don't delete.**

1. **Capture** the bot's instructions, profile, notes and routine list.
2. **Have the bot write its own revival prompt.** This is a short brief that would let a new bot pick up the job. Who it works for, what it does, what it learned the hard way, and what's unfinished. Template: [revival-prompt.md](../templates/revival-prompt.md).
3. **Store** all of that in one Notion page, labeled by bot name and date.
4. **Pause its routines** so nothing keeps running in the background.
5. **Delete nothing.** Leave the bot itself in place unless the human says otherwise.

## Reviving

To bring a bot back, make or unpause a bot, paste the revival prompt, and attach the archived notes. Then ask it to restate its job and what it thinks is unfinished. Correct anything it gets wrong, and then turn routines back on.

## Why the bot writes its own prompt

It knows what tripped it up. A prompt written by the bot that did the job includes quirks that nobody wrote down, like "this site's login times out after ten minutes" or "the client hates exclamation points."

Check it, though. A bot can also state something wrong with confidence.

## Keep secrets out

Same rule as backups. Strip passwords, tokens and keys from everything you archive ([guide 05](05-memory-backups.md)).
