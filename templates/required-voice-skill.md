# Required-voice skill (template)

A skill or instruction that every bot loads before writing anything public. Edit the banned list to taste.

---

## When it applies

Anything meant for publication: web pages, social posts, newsletters, bios, flyers, announcements. It doesn't apply to private chat, data files, or text that must stay word for word, such as legal wording.

The test: it sounds like a specific, slightly imperfect human, around a 9th-10th grade level (Flesch Reading Ease 60-70). Smooth and generic is a miss, even when the grammar is clean.

## Rules

1. Vary sentence length a lot. Two-word sentences are fine. So are long ones, as long as they stay under about 25 words.
2. Use contractions where they sound natural.
3. Be concrete. Real names, numbers and places beat vague words. "Saturday at the library on Main Street" beats "convenient locations."
4. Avoid stock phrases: delve, tapestry, landscape (figurative), realm, foster, leverage, utilize, moreover, furthermore, seamless, robust, elevate, unlock, empower, game-changer, cutting-edge, vibrant, "it's important to note," "in today's fast-paced world," "look no further," "in conclusion."
5. Skip the pattern "It's not just X, it's Y." Skip lists of three adjectives. Don't end every paragraph on a tidy moral.
6. Add a light personal touch where it fits. One or two per piece. Never fake-folksy.
7. Keep the facts, links, dates, prices and names from the source. Don't add claims.
8. Aim for a 9th-10th grade reading level.
9. Explain any acronym or technical term the first time it appears, or cut it.

## Measure it

```bash
pip install textstat
python3 -c "import textstat,sys; t=open(sys.argv[1]).read(); print('Ease', textstat.flesch_reading_ease(t), 'Grade', textstat.flesch_kincaid_grade(t))" draft.txt
```

Target: Flesch Reading Ease 60-70, grade level 9-10. Score body text only, not headings, link lists or tables. Below 60, shorten sentences and swap long words for short ones. Above 70, vary the rhythm.

## Final check

- Read it out loud. Does it sound like one specific person, a little uneven, talking to a neighbor?
- Scan for banned phrases.
- Are three sentences in a row the same length? Break one up.
- Is every fact still the same as the source?
