# pager-test

You wrote the error message, so of course it makes sense to you. Would it make sense to someone who was asleep a minute ago?

With this plugin, Claude makes your code fail on purpose, collects the real error text, and prepares it for a fresh reader who has never seen the code. That can be a colleague, or a new conversation with Claude that you paste it into. Bring back the answer, and Claude compares what the reader thinks broke with what really broke.

You find out which messages are **misleading**, which failures are **silent**, and which are fine. Claude can rewrite the bad ones and test them again on a new reader.

## Use it

Ask Claude something like:

- "Could someone on call debug this?"
- "Are the errors in this diff any good?"
- "Why are our failures so hard to track down?"

## What you need

A project with code that can fail, in any language, and a minute to paste one block of text into a new conversation.

## What it does on your computer

This plugin is instructions for Claude and contains no programs. Claude reads the code you point it at, and may write and run small temporary scripts to trigger the errors with made-up data. It asks for permission as usual before running commands. It is told never to cause a failure in a live system. The plugin collects no data and contacts no service.

## Limits

- If the reader is an AI model, it knows many common errors by heart. A tired person may struggle with a message that it understood.
- It tests whether a message can be understood, not whether the error handling is right.
- Two runs can differ a little.

## License

MIT
