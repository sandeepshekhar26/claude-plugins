---
name: pager-test
description: Tests error messages, log lines and alerts by giving only their text to a fresh reader who has not seen the code, then comparing what the reader thinks broke with what really broke. Use after writing or changing error handling, before shipping code that can fail in production, when reviewing a diff that adds catch blocks, throws, logging or alerts, and when the user asks whether errors are clear, whether on-call could debug this, or why failures are hard to diagnose.
---

# Pager test

The person who wrote an error message always understands it. The person woken by it has only the text. This finds out what that person would think.

You know the code, so your own opinion of the message does not count here. The answer has to come from a reader who has not seen it.

## 1. List the ways it can fail

Take the diff, or the files the user names. Find every place where something can go wrong and a person would need to know:

- each throw, raise, returned error, error log and alert
- each catch or fallback that hides a failure: an empty catch, a default value, a retry that gives up quietly
- each call that can fail with nothing around it, where the raw error is what people will see

Leave out errors that only tell a programmer they misused a function. If there are more than about twelve, take the ones most likely to happen in production and say which you left out.

For each one write down the truth **before** showing anything to anyone: what broke, who or what is affected, and the first useful thing to do.

## 2. Get the real text

Trigger each failure and copy exactly what comes out, in the form it would arrive: the log line, the alert, the text on screen. Real output often differs from what the code seems to say. The cause gets dropped, an object prints as `[object Object]`, or a wrapper replaces the message.

Do this in a small temporary script or test outside the project, with made-up data that looks like production, such as a server address and not one from a laptop. Never cause a failure in a live system, and never call a paid or live service to get one.

If one cannot be triggered safely, work out the text by reading the code and mark it "not triggered" in the report. If nothing comes out at all, the result is SILENT and it needs no reader. If two failures give the same text, show it once and compare the answer with both.

## 3. Ask a fresh reader

The reader is a person who has not seen this code, or a new conversation with Claude that knows nothing about this one. Ask the user which they prefer. A new conversation outside the project is quickest: they paste your text there and bring the answer back.

Write that text for them, ready to copy, in one block: one sentence saying what the product does, the request below, and the numbered messages exactly as they arrive. Add nothing else: no code, no notes, no hint about which messages worry you. If a message contains a password, a key or personal details, replace the value with a label such as "(an API key)".

> You are on call and it is 3am. You did not write this software. Each numbered item below is everything you can see, and each one arrived on its own. For each one answer: What broke? Who or what is affected? What would you do first? How sure are you about what broke, from 0 to 10? If the text does not tell you, say "can't tell" and name the one missing fact that would help most. Do not guess to be polite.

Then stop and wait for the answers. Do not play the reader yourself and call it a test. If the user wants to skip this step, you can say what you think of the messages, but call it your opinion and give no verdicts.

## 4. Compare with the truth

- **MISLEADING**: the reader is wrong and fairly sure, or the text says something that is not true. This is the worst result, because someone will spend an hour in the wrong place.
- **SILENT**: it failed and nobody would know.
- **UNCLEAR**: the reader could not tell what broke or what to do first, or their first step would not work.
- **CLEAR**: the reader got what broke right, and their first step would help.

A right answer with a score below 6 counts as UNCLEAR. If the reader is right only because the message matches a well-known error, that is fine: the person on call would know it too.

Also check each message for things that should not be in a log: passwords, tokens, full card numbers, personal details. And check that what a CLEAR message promises, such as "no payment was taken", is true in the code.

## 5. Report

Start with one sentence: how many of the messages would have helped, and which one would do the most harm. Next come any secrets or personal details found in the messages: name the field, never repeat the value, and hide it wherever you quote the text. Then list the ones that need work, worst first:

- `file:line`
- the text as it appears now
- what the reader thought broke, and what really broke
- the new text you suggest

Give the CLEAR ones one line in total. Say which were not triggered.

## 6. Rewrite and test again, if asked

If the user only asked for a check, stop at the report and offer the fixes.

A useful message usually says what was being attempted and on which item, what went wrong, and what happens now or what to do. "Payment for order 8812 not taken: the card provider timed out after 10 s. Not retried. Safe to retry from the order page." Only include a next step that you have checked in the code. A wrong instruction is worse than none.

- Keep the original error attached as the cause, unless its text holds personal details. Then keep only its type.
- Keep error types, codes and any text that other code or tests match on. Search for them first.
- Do not add a log line at every level. One failure should give one message to each person who needs it, such as one for the shopper and one for the log.
- For a SILENT failure, ask the user whether it matters. Some fallbacks are fine, and a comment saying so is enough.

Then trigger the failures again and prepare the new text for a **new** reader with the same request. The first reader has seen the old text, so their answer no longer counts. Report before and after. If a message is still not CLEAR, say so.

Delete any temporary files you made.
