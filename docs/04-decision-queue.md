# 04 Decision queue

## The problem

A bot asks you a question. You're busy. The question scrolls away, and the work sits there for days, with nobody noticing.

## The pattern

1. Any bot that asks the human a question starts a 30-minute clock.
2. If the question is still unanswered after 30 minutes, the bot adds it to the **Decision List**, a database in Notion.
3. Each entry records which bot asked, in a **Source bot** field.
4. You answer when you get to it, in Notion or in chat.
5. A **relay bot** watches the list. When an entry gets an answer, it notifies the source bot, so the work picks back up.

Bots keep working on other things while the question waits. They don't block.

## The Decision List

Create a Notion database with these properties. The full setup is in [decision-list-setup.md](../templates/decision-list-setup.md).

| Property | Type | Notes |
| --- | --- | --- |
| Question | Title | One clear question |
| Source bot | Select or text | Which bot asked |
| Context | Text | What the bot needs to know, with links |
| Options | Text | Choices the bot sees, with its pick |
| Status | Select | Open, Answered, Relayed |
| Answer | Text | Filled in by the human |
| Asked | Date | When it was added |

## The relay bot

The relay bot's whole job is to check for entries with Status = Answered, tell the source bot, and flip the status to Relayed. Prompt: [decision-relay.md](../templates/routines/decision-relay.md).

How the relay bot reaches the source bot depends on your setup. Messaging between bots may work differently for you. Check what your bots can do, and write the instruction to match.

## Good question etiquette

- Ask one question per entry.
- Give a recommended default. "I'll do X unless you say otherwise" is easier to answer than an open question.
- Say what's blocked and what isn't.

## Things that go wrong

- **Empty context.** If the entry doesn't say what the bot needs, you'll waste a day asking. Make "Context" required in the bot's instructions.
- **Forgotten answers.** If nobody relays, answers go stale. That's what the relay bot is for.
- **A list with 40 open items.** Too many questions means bots need more standing rules. See [guide 01](01-lead-bot.md).
