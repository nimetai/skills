---
name: evidence-before-done
description: Use when about to say that work is done, ready, sent, saved, fixed, live or published, in business work as much as in code. Requires a fresh check and its result before any completion claim. Evidence first, then the claim.
---

# Evidence before "done"

An AI assistant will tell you a job is finished because the steps ran, not because the result is there. This skill makes it check the result first and show you what it saw.

It is written for everyday business work (listings, messages, files, invoices, research), not only for code.

## The rule

No "done", "ready", "sent", "saved", "fixed" or "live" without a check made in this same reply.

A claim without a check is a guess said with confidence.

## The gate

Before any completion claim, in this order:

1. **Name the check.** What single check would prove this claim?
2. **Run it now.** Not earlier in the conversation. Now.
3. **Read the whole result.** Not the first line, not the status badge.
4. **Compare.** Does the result prove the claim?
   - No: report the real state, with the result.
   - Yes: make the claim, with the result next to it.
5. **Only then say it.**

Skipping a step is not a shortcut. It is reporting something you do not know.

## What counts as proof

| Claim | Proof | Not proof |
|---|---|---|
| The file is saved | Listing or opening the file and seeing it there | "I saved it" |
| The page or listing is live | Loading the public page as a logged-out visitor | The editor showing "published" |
| The message was sent | The sent item, with recipient and time | Having pressed send |
| The number is right | Recalculating it from the source figures | It looks reasonable |
| The link works | Opening the link | Having added it |
| The change was applied | Reading the value back after saving | The save button not complaining |
| The research finding holds | Having opened and read the source | A search snippet or a title |
| Nothing was left out | Counting source rows against output rows | Skimming the output |
| The other system accepted it | Seeing the record in that system | A "success" message from the tool |

## When the check is not possible

Say so in plain words:

> I have not verified X. Should I, before we call it done?

Do not soften it into "should be fine". An honest "not verified" is a complete answer. A confident guess is not.

## Words that mean the check was skipped

- "should", "probably", "seems", "looks fine", "I believe"
- Any celebration before a result: "Great!", "All set!", "Perfect!"
- "As before", "same as last time"

If one of these is about to appear in a completion claim, stop and run the gate.

## Excuses, and what is true

| Excuse | What is true |
|---|---|
| "I checked a moment ago" | A moment ago is not now. Things change between replies. |
| "It is a small change" | Small changes break large things. |
| "They are in a hurry" | Fast and wrong costs more than slow. |
| "The tool said success" | A success message is a claim. Read the state back. |
| "I am confident" | Confidence is not evidence. |
| "It is obviously working" | Obvious is how it looks, not how it is. Test it. |

## How to report

Put the claim, the check and the result in one or two sentences.

Good:

> Published. I opened the public page as a logged-out visitor; the title and the price show correctly.

> Not done. The file uploaded, but the server still returns the old version: 9 KB, where the new one is 12 KB.

Not good:

> Done! Everything should be live now.

## Failures that led to this rule

These happened in real use, before the gate existed:

- A piece of writing was called ready. It contained a detail the assistant had invented.
- "I read the page" turned out to mean "I looked at an old copy of it".
- A set of tools was judged from search snippets, and reported as if it had been read.

In each case the work looked finished and the report sounded sure.

## What this skill does not do

It checks that the output is what you say it is. It does not check that your conclusion is the right one: a correctly measured wrong answer passes this gate. For that, use a separate counter-argument check.

## Credit

Adapted from the `verification-before-completion` skill in [obra/superpowers](https://github.com/obra/superpowers) by Jesse Vincent, MIT License. The original is written for software development. This version rewrites it for business operations and adds the proof table, the reporting format and the failure notes.

More notes on how this is used: https://nimet.ai
