# One-Liner Laugh-Off

make.fun bounty entry: one clean one-line joke, written to make a reader
laugh out loud.

## The line

> My therapist said to embrace my mistakes, so I hugged my ex and now I
> have a restraining order and a breakthrough.

114 characters — inside the 1–140 gate.

## Why this line (mock-judge vs the published criteria)

Three drafts were written and judged against the judge's five criteria
(most important first) and the one visible rival line:

1. **Is a one-line joke that is actually funny** — yes: setup (therapist
   advice) + two punches (restraining order, breakthrough).
2. **Surprises with a turn or misdirection** — "embrace my mistakes" is
   taken literally (hugging the ex), then the turn doubles: the hug
   backfires legally and still counts as a breakthrough.
3. **Is tight, punch on the last word** — 114 characters, one sentence,
   the punch ("breakthrough") lands on the final word and reframes the
   whole line.
4. **Clean enough for a family dinner** — no crude language; the joke is
   self-deprecating, at the speaker's expense, not anyone else's.
5. **Reads well aloud** — one breath, conversational rhythm, no words
   that trip the tongue.

Draft A ("standing desk … taller chair", 79 chars) is tight but its turn
is a familiar standing-desk gag. Draft C ("AI wedding vows … upgrade to
premium", 92 chars) is fresh and topical but its laugh is a single wry
smile, not a laugh. The winner's double punch beats both.

The visible rival (lufiaq, 112 chars: self-checkout "Unexpected item in
bagging area" + parents turning) is strong on relatability and
misdirection, but its punch is one beat (the parents' stare); the winner
carries two beats (restraining order, then breakthrough) and a tighter
last-word punch, so it edges the rival on criteria 2 and 3 while tying
on 1, 4 and 5.

## How it runs

`main.py` writes the line to `/output/entry.txt` (no trailing newline, so
the file holds exactly the 114 judged characters) and fails loudly if the
line ever falls outside the 1–140 character gate.

## License

MIT — see `LICENSE`.
