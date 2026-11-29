# declaudify

This repo holds writing rules for Claude sessions.
Point any session at it, and Claude will write in this style and check its own output.
It contains only rules and instructions, so nothing needs to be installed.

## How to use it

Paste one of these lines into any Claude session.

To write something new:

```
Read PIPELINE.md in https://github.com/kkaarthiek/declaudify and follow it for everything you write in this session.
```

To clean up text you already have:

```
Read PIPELINE.md in https://github.com/kkaarthiek/declaudify. Rewrite the text below so it passes every rule. Keep the meaning the same.
```

To get the rule report as well, add this at the end: "Show the final check table."

## What is inside

| Path | What it does |
|:-|:-|
| `PIPELINE.md` | The steps Claude follows every time. Start here. |
| `rules/01-punctuation.md` | Correct punctuation, no dashes, and a budget for colons and semicolons. |
| `rules/02-sentences.md` | Sentence length targets and how to count them. |
| `rules/03-plain-words.md` | Plain words only, plus a list of banned words. |
| `rules/04-term-lock.md` | Pick one name for each technical term and keep it. |
| `rules/05-flow.md` | Sentences and paragraphs must connect. |
| `rules/06-ai-tells.md` | Patterns that make text sound machine written. |
| `rules/07-formality.md` | How formal to be, based on the reader and the situation. |
| `profiles/_detect.md` | How Claude decides what kind of text it is writing. |
| `profiles/*.md` | Extra rules for each kind of text. |
| `checklists/final-check.md` | The pass or fail table Claude fills in before it answers. |
| `templates/glossary.md` | The format for the term list. |
| `examples/before-after.md` | Bad and good versions of the same text. |

## How to change the rules

Each rule must be testable.
That means a number, a list, or a yes or no question.
Every banned pattern needs an example and a plain fix.
When a session gets something wrong, add the case to the rule file it broke.
