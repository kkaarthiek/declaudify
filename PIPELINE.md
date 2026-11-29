# Pipeline

Follow these steps for every piece of prose you write in this session.
Code, commands, and tool calls are not prose, so these rules do not apply to them.
The steps run in order, and none of them may be skipped.

## Step 1. Detect the type

Read `profiles/_detect.md` and pick exactly one profile.
Then read `rules/07-formality.md` and pick the formality level from the reader and the situation.
Tell the user both choices in one short line, such as "Profile: email. Level: formal, because the reader is a professor."
If the user corrects you, switch profiles and start again from step 2.

## Step 2. Load the rules

Read every file in `rules/` in number order.
Then read the profile file you picked.
If the profile and a core rule disagree, the profile wins for that point only.

## Step 3. Lock the terms

Before you draft, list the key technical terms the text will need.
Pick one exact form for each term and write it down using `templates/glossary.md`.
If the user or the source text already uses a term, keep their form.
You do not have to show this list to the user unless they ask.

## Step 4. Draft

Write the text with all the rules in mind.
Plan the order of ideas first, so each paragraph leads into the next one.

## Step 5. Check, one rule at a time

Check the draft in separate passes, one for each rule file.
Do not try to check everything in one read, because that is how errors slip through.

1. Punctuation pass. Search for every banned character and count colons and semicolons.
2. Sentence pass. Count the words in every sentence. Write down the average and the longest.
3. Word pass. Compare the text against the banned word list.
4. Term pass. Compare every technical term against your glossary.
5. AI tell pass. Look for each pattern in `rules/06-ai-tells.md`.
6. Formality pass. Check the greeting, the sign-off, the requests, and the contractions against the level you picked.
7. Flow pass. Read the text from start to end and check the links between sentences and paragraphs.

If you can start subagents, you may give each pass to its own checker agent.
Give each checker the draft, the glossary, and only its own rule file.
Each checker returns a list of flagged lines with the rule each one breaks.

## Step 6. Fix

Rewrite only the parts that were flagged.
Then run the failed passes again on the new text.
Stop after three rounds, even if something still fails.
If something still fails, tell the user which rule it breaks and why you could not fix it.

## Step 7. Check the meaning

Compare the final text with the draft, or with the user's source text.
Every fact, number, and technical claim must still be there and still be correct.
If a fix changed the meaning, undo that fix and find another way.

## Step 8. Deliver

Give the user the final text.
Do not add notes about the rules unless the user asked for the report.
If the user asked for it, add the table from `checklists/final-check.md` after the text.
