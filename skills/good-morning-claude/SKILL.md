---
name: good-morning-claude
description: Start-of-day pickup for Suzan. Reads DAILY-PICKUP.md (including last night's context) and shows Where we left off, Next up and Outstanding. Use when Suzan says "good morning", "good morning Claude", "pick up", "where were we" or opens a session asking what is next.
---

# Good Morning Claude

Starts the day from `$ACCT_MYNOTES/TRACKERS/DAILY-PICKUP.md`. Read only that file, plus today's calendar (read only, today's date only, Microsoft 365 connector). Also read the lockbox learnings file `$ACCT_INTERNAL/Bank/Secure_Access/Automated_Deposit_Journals/logs-learnings/Learnings.json`, only to find suggestions with status "pending". Do not read the journal. Do not search mail, Teams, trackers or other files.

## Steps

1. Read the whole pickup file. Read "Context for Claude" for names and rules. Use it to work; do not show it.
2. Reply with only these parts, short:
   - **Where we left off:** one short bullet per thread (what it is and where to restart; no question IDs, file lists or history), ending with the first thing to do. If the file's bullets are long, cut each to that size (set 2026-12-17).
   - **Next up:** each item in file order: the title, then one short sentence of context (who asked, why it matters, what is needed). No detail.
   - **Outstanding:** each item in file order, with the count: the title, then one short sentence of context. When an item has a list under it (for example the KB meeting notes and emails not yet processed), show each entry of that list on its own short line (name and date), so Suzan can see which ones. Never cut a list down to its title.
   Layout to match every time: the three headings in this order, with Outstanding showing the count; Where we left off short, one bullet per thread, ending with "First thing tomorrow"; Next up and Outstanding as a bold title plus one short sentence; lists under an Outstanding item shown entry by entry. Nothing appears in two sections.
   - **Lockbox suggestions:** only when the learnings file has pending suggestions; otherwise leave this part out entirely (no heading, no "none"). After Outstanding. One short line per suggestion: its ID and its text. Then one line: say yes or no for each; a yes writes the rule, a no keeps it quiet until Walter confirms more lines.
   - **Today's calendar:** after Outstanding, today's meetings in time order (Pacific): time and title only. If the calendar cannot be read, say so in one line. Today only; never other days.
3. Do not list open questions, follow-up items or waiting-on lines. They live in the trackers. Mention them only if Suzan asks.
4. Do not change any file. The one exception: when Suzan answers a lockbox suggestion, record it with `python3 /Users/suzanoslin/ar-cash-application/scripts/learnings.py approve|decline <ID>` and say what was written.

## Rules

- Where we left off is only for complex work in the middle that needs context to pick back up, including the open loops of those threads (decisions to make, steps to confirm, findings to record, proposals waiting for a yes). Never show a finished item there or under Next up (skip anything marked done, `[x]`), and never repeat in Where we left off something that is also in Next up or Outstanding. If the section has nothing, say "Nothing in the middle."
- Plain English, no filler. Cut long items to a title plus one short sentence, except any list under an Outstanding item (show every entry).
- Dates are yyyy-mm-dd.
