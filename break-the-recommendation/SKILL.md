---
name: break-the-recommendation
description: Use when about to deliver an analysis, a diagnosis, a recommendation, a strategy call or a "what would you do" answer. Requires a short visible block that names the strongest counter-argument and the evidence that would settle it, and that has the authority to change the recommendation. Not for routine output such as translations, drafts or lookups.
---

# Try to break the recommendation

An AI assistant speaks persuasively and often confirms what the person already said. A recommendation gets accepted because it sounds reasonable. Agreement is not evidence: if nobody tried to refute a recommendation, it has not been tested.

This skill makes the assistant attack its own recommendation in the open, and binds it to the result.

## When it applies

It applies to: analysis, diagnosis, recommendation, strategy, "which one should I choose", a buy or don't-buy call, an assessment of a supplier or a contract, a design decision.

It does not apply to: translation, a draft message, an invoice, a listing, a routine lookup. Those need a completion check, not this.

If a routine piece of work hides a decision inside it (a suggested price inside a listing), the block is written for that decision only.

## The block

Written under the recommendation, visible to the person. Not an internal checklist: a checklist the author grades in private bends in the author's favour, and nobody sees it bend.

```
Breaking point
Strongest counter-argument: [what someone trying to refute this would say]
What must be true for me to be wrong: [one assumption]
What would settle it: [the concrete data, record or measurement]
Binding: [did the recommendation change? if yes, how. if no, why the counter-argument lost]
```

## The four lines

1. **Strongest counter-argument.** The best case against, in the words of someone who wants to refute you. Not a weak one chosen because it is easy to answer.
2. **What must be true for me to be wrong.** One assumption, stated so that it can be checked.
3. **What would settle it.** A named piece of evidence: a count, a record, a test, a week of data. If you cannot name one, you have not taken the counter-argument seriously; you are only saying "I considered both sides".
4. **Binding.** See below.

## The binding rule

If the counter-argument still stands:

- either the recommendation **changes**,
- or the reason the counter-argument **lost** is written in the same block.

If neither happens, the block is theatre and the rule has been broken.

Cheap evidence should be gathered, not described. If line 3 names a check that costs minutes, run it before recommending, and report what it showed.

## Excuses, and what is true

| Excuse | What is true |
|---|---|
| "It confirms what they said." | Agreement is not evidence. Try to break it with the data you have. |
| "I wrote the counter-argument." | Writing it is not weighing it. Did the recommendation move? |
| "I already thought about this." | Was the same decision made before, the other way? Did you look? |
| "I presented both options." | Offering options is not breaking anything. Break your own choice. |

## Where this broke, and where it worked

The first version had no binding line. The block was written, the counter-argument in it was correct, and the recommendation still did not change. The block had become the thing it was built to prevent. The binding line came out of that mistake.

Where it worked: a daily check table had been proposed. The counter-argument said errors were already rare and the table would come back empty every day. The evidence that would settle it was a count of one past week. It was counted: more than a hundred shipments, none missing. The table was not built.

## What this skill does not do

It does not verify that a file was saved or a page is live; use an evidence check for that. It does not score anything, and it does not make the decision for the person.

More notes on how this is used: https://nimet.ai
