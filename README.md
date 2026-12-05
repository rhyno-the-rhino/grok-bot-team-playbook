# Grok Bot Team Playbook

I run about 37 Grok Bot agents, and this repo explains the habits I use to keep that many bots from turning into a mess.

It's a set of working habits and copy-and-paste templates rather than software, so nothing here needs any code. You write instructions for your bots in plain language, and the bots carry them out.

## A quick note on what this is

This playbook describes a pattern that works for me, and it doesn't describe how Grok Bot works on the inside, because I don't know that and the product keeps changing. Menus move around and features come and go, so check what your own setup can actually do before you copy anything. Where a step depends on a connector, such as Notion, I say so.

## The short version

1. **One lead bot** takes your requests and hands work to specialists. You mostly talk to it.
2. **One dedicated bot per repeating job**, named for the job. A weekly report gets its own bot. So does inbox triage.
3. **Two rounds, then stop.** When bots review each other's work, cap it at two rounds. After that, the lead decides or asks you.
4. **A decision queue.** If a question sits unanswered for 30 minutes, it goes on a Decision List in Notion so it can't get lost.
5. **Weekly memory backups** to Notion, with secrets stripped out first.
6. **An archive and revival process** so you can retire a bot without losing what it knew.
7. **A voice rule** for anything published, so it reads like a person wrote it.
8. **Draft first.** Bots draft outgoing messages. A human sends them.
9. **Usage checks**, weekly and midweek, so you don't run out of room halfway through the month.

## Read in this order

| Guide | What's in it |
| --- | --- |
| [01 Lead bot](docs/01-lead-bot.md) | The delegator pattern |
| [02 One bot per routine](docs/02-one-bot-per-routine.md) | Naming and splitting jobs |
| [03 Two-round review cap](docs/03-two-round-review-cap.md) | Keeping bot reviews from looping |
| [04 Decision queue](docs/04-decision-queue.md) | The 30-minute rule and the relay bot |
| [05 Memory backups](docs/05-memory-backups.md) | Weekly backups, secrets stripped |
| [06 Archive and revival](docs/06-archive-and-revival.md) | Retiring a bot safely |
| [07 Voice and draft-first](docs/07-voice-and-draft-first.md) | Rules for anything that leaves the building |
| [08 Usage watching](docs/08-usage-watching.md) | Weekly and midweek checks |

## Templates

Everything is in [`templates/`](templates). Replace anything in `<angle brackets>`.

- [Lead bot instructions](templates/lead-bot-instructions.md)
- [Bot profile](templates/bot-profile.md) and [bot description](templates/bot-description.md)
- [Decision List setup](templates/decision-list-setup.md)
- [Revival prompt](templates/revival-prompt.md)
- [Required-voice skill](templates/required-voice-skill.md)
- [Draft-first rule](templates/draft-first-rule.md)
- Routine prompts in [`templates/routines/`](templates/routines): [weekly memory backup](templates/routines/weekly-memory-backup.md), [decision relay](templates/routines/decision-relay.md), [usage watch](templates/routines/usage-watch.md), [inbox triage](templates/routines/inbox-triage.md), [weekly finance report](templates/routines/weekly-finance-report.md), [social posts](templates/routines/social-posts.md)

## What I'd tell a friend before they start

Start with two bots instead of twenty: a lead and one routine. Add the next one when you catch yourself doing the same chore for the third time.

Keep the rules short. Each guide here fits on about a page, on purpose, because my guess is that a bot with forty rules follows fewer of them than a bot with ten.

And never hand a bot a secret you wouldn't paste into a public chat room. Put that rule in writing for every bot: no passwords, keys or tokens in memory, notes or backups.

## License

MIT. Copy it, change it, make it yours. See [LICENSE](LICENSE).

I'm [@rhyno_the_rhino](https://x.com/rhyno_the_rhino) on X.
