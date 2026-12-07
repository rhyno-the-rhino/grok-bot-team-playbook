# Decision List setup (Notion)

Create a Notion database called **Decision List** with these properties.

| Property | Type | Values / notes |
| --- | --- | --- |
| Question | Title | One clear question, written so it can be answered in a sentence |
| Source bot | Select (or text) | The name of the bot that asked. Required. |
| Context | Text | What's blocked, why it matters, links. Required. |
| Options | Text | The choices, with the bot's recommended default marked |
| Status | Select | `Open`, `Answered` |
| Answer | Text | You fill this in |
| Asked | Created time | Automatic |
| Answered | Date | You fill this in when you answer |

Create a second database called **Decision Archive** with the same properties. Answered items move there after the source bot has been told. The open list stays short.

## Views

- **Open**: Status = Open, sorted by Asked (oldest first). This is the one you check.
- **Needs relay**: Status = Answered. The ops specialist reads this, tells the source bot, then moves the entry to the Decision Archive.

## Rules for bots

Paste into each bot's instructions:

> If you ask <owner> a question and get no answer in 30 minutes, add it to the Decision List. Fill in Question, Source bot (your own name), Context and Options. Keep working on anything that isn't blocked. When the ops specialist tells you an entry was answered, read the Answer and continue.

On my team the ops specialist is Nora. She reports to Alisa. The relay is one of Nora's routines, not a separate bot.

## Giving the ops specialist access

Share the Decision List and the Decision Archive with the Notion connection that the ops specialist uses, and share the Decision List with each bot that adds to it. Share only those databases, not your whole workspace.
