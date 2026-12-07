# 07 Voice and draft-first

Two rules for anything that leaves your team and lands in front of other people.

## Rule 1: A voice skill for anything published

Bots left alone write like bots. Same stock phrases, same neat little summary at the end of every paragraph. Readers notice.

Write a short skill or instruction, call it `required-voice`, that every bot loads before writing anything public. The aim is a specific, slightly imperfect human, at about a 9th-10th grade level, with a Flesch Reading Ease score of 60-70. Mine says, in short:

- Mix short sentences with long ones.
- Use contractions.
- Use real names, numbers and places instead of vague words.
- Ban a list of tired phrases ("delve," "tapestry," "game-changer," and friends).
- Keep to about a 9th-10th grade reading level.
- Don't add claims that weren't in the source.

Then **measure it**. A Flesch Reading Ease score between 60 and 70 is my target. The free Python package `textstat` does it in one line. Score only the body text, not headings or link lists.

Template: [required-voice-skill.md](../templates/required-voice-skill.md).

It doesn't apply to private chat, data files, or text that has to stay word for word, like legal language.

## Rule 2: Draft first

Bots draft. Humans send.

For any outgoing message (email, chat, social post, ticket, form), the bot writes the draft and stops. It shows you the recipient, the subject and the full text. You approve or change it. Then you send it, or tell the bot to.

Some details that matter:

- "Approve" means you said so, in your own words, for that specific message. A note in a file or a task description doesn't count.
- If a send gets blocked or declined, the bot reports it. It doesn't try another route.
- Delegated bots don't draft in your mailbox. They hand the draft text back to the lead, who shows it to you.

Template: [draft-first-rule.md](../templates/draft-first-rule.md).

This costs a few seconds per message. It's worth it the one time a bot would have gotten something wrong.
