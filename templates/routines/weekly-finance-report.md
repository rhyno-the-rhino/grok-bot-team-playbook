# Routine: Finance report update

**Runs on:** the Google specialist (on my team, Sheila), inside the [inbox watcher](inbox-triage.md). Not its own bot.
**Schedule:** When that watcher runs a finance update

## Prompt

Write a one-page summary of the past week's money.

1. Pull the week's transactions from <source>.
2. Group them: <your categories, e.g. groceries, bills, subscriptions, fun>.
3. Compare to last week and to your usual weekly average.
4. Flag: charges you don't recognize, duplicates, subscriptions that renewed, anything over <$ amount>.
5. Keep it to one page. Lead with the total and the biggest change.

## Never

- Move money, pay bills or change anything.
- Include full account or card numbers. Last four digits at most.
- Name the bank, or copy account names into a page that might be shared.
- Stand this up as a separate bot. It stays inside the inbox watcher.

## Report

The one-page summary, plus a short "needs a look" list.
