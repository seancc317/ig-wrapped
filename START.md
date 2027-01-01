# Start here (for the AI doing the work)

You are making a person's Instagram Wrapped: a short set of story cards about their own year.

Read `_shared/RULES.md` first. Then do the steps in order. Each step is a folder, and its instructions are in the `STEP.md` inside it, like `01-count/STEP.md`. Read only the step you are on.

Every path in these files starts from this main folder, unless it says otherwise.

| Step | Job | Needs | Leaves in `my-wrapped/` | Move on when |
|---|---|---|---|---|
| `01-count` | count the year | their Instagram, open to you with their permission | `numbers.json`, `count-notes.md` | every number has a source or is null |
| `02-write` | write the cards | the two files above | `cards.json` | every number on a card matches `numbers.json` |
| `03-pictures` | one picture per card | `cards.json`, and what image tools they have | `pictures/` | you looked at every picture (ready-made looks may stay in their own folder) |
| `04-page` | put it in the page | cards and pictures | `wrapped.html` | it opens and every card turns, or you said you could not check |
| `05-check` | check it like a stranger | everything | `check.md` | nothing on the list fails, and anything not checked is named |

Can't do a step? Say which one and why, then hand over what you have. Can't see their Instagram? Stop at step 1, give them `ONE-PASTE.txt` for an AI that can, and carry on when they bring back the answer. Can't make pictures? Step 3 has 10 ready-made looks. Always ask its question first.

**Keep track in `my-wrapped/progress.md`.** When a step is done, add one line: the step, `done`, and anything you couldn't check. If you come back later, read that file first and start at the first step without a `done` line.
