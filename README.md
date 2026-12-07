# Grok Bot Team Playbook

I run a team of Grok Bot agents. This repo explains the habits I use so they don't turn into a mess.

It's a set of working habits and copy-and-paste templates rather than software, so nothing here needs any code. You write instructions for your bots in plain language, and the bots carry them out.

## A quick note on what this is

This playbook describes a pattern that works for me, and it doesn't describe how Grok Bot works on the inside, because I don't know that and the product keeps changing. Menus move around and features come and go, so check what your own setup can actually do before you copy anything. Where a step depends on a connector, such as Notion, I say so.

## The short version

1. **One lead bot** takes your requests and hands work to specialists. You mostly talk to it. On my team the lead is Alisa. She delegates every task and never does a task herself. The other bots report to her.
2. **Routines live on the specialist who owns that area.** A repeating job is a routine on that bot. The ops specialist runs the ops routines. The Google specialist runs the inbox watcher.
3. **Two rounds, then stop.** When bots review each other's work, cap it at two rounds, then send one report to the lead. Marketing video and reel drafts use the same cap.
4. **A decision queue.** If a question sits unanswered for 30 minutes, it goes on a Decision List in Notion so it can't get lost. Answered items move to a Decision Archive.
5. **Memory backups** to Notion every other Sunday, with secrets stripped out first. Memory upkeep runs Monday, Wednesday, and Friday.
6. **An archive and revival process** so you can retire a bot without losing what it knew. Archive first. You delete the bot from the sidebar only after that.
7. **A voice rule** for anything published, so it sounds like a specific, slightly imperfect human, at a 9th-10th grade level, with a Flesch Reading Ease score of 60-70.
8. **Draft first.** Bots draft outgoing messages. A human sends them.
9. **Usage checks.** A usage report, plus a Friday alert, so you don't run out of room halfway through the month.

## Read in this order

| Guide | What's in it |
| --- | --- |
| [01 Lead bot](docs/01-lead-bot.md) | The delegator pattern |
| [02 Routines on specialists](docs/02-routines-on-specialists.md) | Who owns each repeating job |
| [03 Two-round review cap](docs/03-two-round-review-cap.md) | Two rounds, then one report to the lead |
| [04 Decision queue](docs/04-decision-queue.md) | The 30-minute rule, the relay, and the archive |
| [05 Memory backups](docs/05-memory-backups.md) | Backups every other Sunday, secrets stripped |
| [06 Archive and revival](docs/06-archive-and-revival.md) | Retiring a bot safely |
| [07 Voice and draft-first](docs/07-voice-and-draft-first.md) | Rules for anything that leaves the building |
| [08 Usage watching](docs/08-usage-watching.md) | The usage report and the Friday alert |

## Templates

Everything is in [`templates/`](templates). Replace anything in `<angle brackets>`.

- [Lead bot instructions](templates/lead-bot-instructions.md)
- [Bot profile](templates/bot-profile.md) and [bot description](templates/bot-description.md)
- [Decision List setup](templates/decision-list-setup.md)
- [Revival prompt](templates/revival-prompt.md)
- [Required-voice skill](templates/required-voice-skill.md)
- [Draft-first rule](templates/draft-first-rule.md)
- Routine prompts in [`templates/routines/`](templates/routines): [memory backup](templates/routines/weekly-memory-backup.md), [decision relay](templates/routines/decision-relay.md), [usage watch](templates/routines/usage-watch.md), [inbox watcher](templates/routines/inbox-triage.md), [finance report update](templates/routines/weekly-finance-report.md), [social posts](templates/routines/social-posts.md)

## What I'd tell a friend before they start

Start with a lead and one specialist. When you catch yourself doing the same chore for the third time, add it as a routine on the specialist who owns that area. Add another specialist when the work is a new area.

Keep the rules short. Each guide here fits on about a page, on purpose, because my guess is that a bot with forty rules follows fewer of them than a bot with ten.

And never hand a bot a secret you wouldn't paste into a public chat room. Put that rule in writing for every bot: no passwords, keys or tokens in memory, notes or backups.

## What changed in Dec 2026

On Dec 6, 2026 I retired the "one routine, one bot" setup. These bots were archived, then deleted: Scout, Keeper, Echo, Meter, Gauge, Relay, Mirror, Lumen, Tidy, Sizzle, Dispatch, Ledger, Rosie, Beacon, Spark, Compass, Torque, and Breeze.

Each of them existed to run one repeating job. That job now runs on the specialist who already owns the area. The split is in [guide 02](docs/02-routines-on-specialists.md).

I did it for three reasons. Fewer bots. Less usage. Simpler upkeep. I don't keep a bot around just to fire on a schedule.

A few habits stayed. Alisa still delegates every task and never does one herself, and the others still report to her. A question with no answer for 30 minutes still goes on the Decision List, and answered items go to the Decision Archive. Published writing still has to sound like a specific, slightly imperfect human, at a 9th-10th grade level, with a Flesch Reading Ease score of 60-70.

## License

MIT. Copy it, change it, make it yours. See [LICENSE](LICENSE).

I'm [@rhyno_the_rhino](https://x.com/rhyno_the_rhino) on X.
