# 05 Weekly memory backups

## Why

Bots remember things: your preferences, project notes, how you like things done. If a bot is deleted or reset, that goes with it. A weekly copy in Notion means you can restore it or just read what a bot thinks it knows.

## The pattern

A dedicated backup bot ([guide 02](02-one-bot-per-routine.md)) runs once a week. For each bot it:

1. Gathers what's stored: memory notes, profile, instructions, routine list.
2. **Strips secrets** before writing anything down.
3. Writes one Notion page per bot, with the backup date on it.
4. Reports which bots it backed up and which it couldn't reach.

Prompt: [weekly-memory-backup.md](../templates/routines/weekly-memory-backup.md).

## Stripping secrets

This is the important part. A backup page in Notion is easy to share by accident.

Tell the backup bot to remove or replace:

- Passwords, API keys, access tokens, and anything that looks like one.
- Card numbers and account numbers.
- Phone numbers, emails and home addresses, unless you decided they belong in the backup.
- Private links, such as shared docs with open access.

Replace each with a label like `[REMOVED: api key]` so the page still makes sense.

Better still, don't let bots store secrets in memory at all. Write that rule into every bot's instructions. The backup strip is a second net, not the first.

## What I'd check every month

- Open one backup page and read it cold. Would you be fine if a stranger saw it?
- Compare the list of bots in the backup with the list you actually have.
- Try one restore on a spare bot, to make sure the backup holds enough to rebuild from.
