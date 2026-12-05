# Decision List setup (Notion)

Create a Notion database called **Decision List** with these properties.

| Property | Type | Values / notes |
| --- | --- | --- |
| Question | Title | One clear question, written so it can be answered in a sentence |
| Source bot | Select (or text) | The name of the bot that asked. Required. |
| Context | Text | What's blocked, why it matters, links. Required. |
| Options | Text | The choices, with the bot's recommended default marked |
| Status | Select | `Open`, `Answered`, `Relayed` |
| Answer | Text | You fill this in |
| Asked | Created time | Automatic |
| Answered | Date | You fill this in, or the relay bot does |

## Views

- **Open**: Status = Open, sorted by Asked (oldest first). This is the one you check.
- **Needs relay**: Status = Answered. The relay bot reads this.
- **History**: everything, newest first.

## Rules for bots

Paste into each bot's instructions:

> If you ask <owner> a question and get no answer in 30 minutes, add it to the Decision List. Fill in Question, Source bot (your own name), Context and Options. Keep working on anything that isn't blocked. When the relay bot tells you an entry was answered, read the Answer and continue.

## Giving the relay bot access

Share the Decision List with the Notion connection that the relay bot uses, and with each bot that adds to it. Share only that database, not your whole workspace.
