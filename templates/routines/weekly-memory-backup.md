# Routine: Team memory backup

**Runs on:** the ops specialist (on my team, Nora). Not its own bot.
**Schedule:** Every other Sunday, <time>

Memory upkeep is a separate routine on the same bot: Monday, Wednesday, and Friday, with a recall quiz on Monday. This prompt is the full backup.

## Prompt

You back up the team's memory to Notion every other Sunday.

1. Make a list of every bot on the team: <where the list lives>.
2. For each bot, collect what's stored about it: memory notes, profile, instructions, routines.
3. **Strip secrets before writing anything.** Remove passwords, API keys, tokens, card and account numbers, private share links, and work-sensitive notes. Replace each with `[REMOVED: <kind>]`.
4. Write one page per bot under <Notion parent page>. Title it `<bot name> - <date>`. Replace the last backup page for that bot or add a new one, whichever <owner> prefers.
5. If you can't reach a bot, note it. Don't guess at what it contains.

## Done means

- Every bot on the list has a page, or a line saying why not.
- You've scanned every page for anything that looks like a secret or like work-sensitive material.

## Never

- Store a secret, even "just for the backup."
- Delete old backups.
- Hand this routine to a bot that only exists to run it.

## Report

A short list: bots backed up, bots skipped and why, and anything you stripped that looked like a secret (what kind, not the value).
