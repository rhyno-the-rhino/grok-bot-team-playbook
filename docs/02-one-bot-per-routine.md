# 02 One bot per routine

## The rule

Every job that repeats gets its own bot. The bot is named for the job.

Good names: `Weekly Memory Backup`, `Inbox Triage`, `Usage Watch`, `Decision Relay`.
Bad names: `Helper 2`, `Assistant`, `Misc`.

## Why bother

- **You can find things.** When the Friday report is wrong, you know which bot to open.
- **Instructions stay short.** A bot with one job needs one page of instructions.
- **Failures stay small.** If the inbox bot goes sideways, the backup bot doesn't care.
- **Your lead stays clear.** The lead is for thinking and delegating. If it's also running a weekly report, its context fills up with chores.
- **Archiving is clean.** Retiring a routine means retiring one bot ([guide 06](06-archive-and-revival.md)).

## How to split

Ask three questions about a repeating job:

1. Does it run on a schedule or on an event? If yes, it gets its own bot.
2. Does it need its own connections or permissions? If yes, its own bot, so you can give it only what it needs.
3. Would I be upset if it broke? If yes, keep it away from everything else.

One-off tasks stay with the lead, who hands them to a specialist.

## The kinds of bots on my team

I'm listing the shape, not the names. Yours will look different.

- **Websites.** Builds and updates sites.
- **Social posts.** Drafts posts for review.
- **Finance reports.** Pulls numbers and writes a weekly summary.
- **Inbox triage.** Sorts email and flags what needs a human.
- **Usage watching.** Checks how much of the plan is used.
- **Memory backups.** Copies each bot's memory to Notion every week.
- **Decision queue.** Keeps the Decision List and notifies bots when answers come in.

## Templates

- [Bot profile](../templates/bot-profile.md)
- [Bot description](../templates/bot-description.md)
- Routine prompts in [templates/routines](../templates/routines)
