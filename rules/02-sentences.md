# Rule 2. Sentence length

Short sentences are easier to read.
Sentences that are all the same length sound robotic, though.
So we set a target average, a hard limit, and a need for some variety.

## 2.1 Targets

| Measure | Target |
|:-|:-|
| Average words per sentence | 12 to 15 |
| Longest sentence | 20 words, and never more |
| Sentences over 17 words | No more than one in five |
| Sentences under 6 words | Allowed, but no more than one in ten |

A profile may change these numbers. Check your profile file.

## 2.2 Variety

- Do not write three sentences in a row that are within two words of each other in length.
- Do not start three sentences in a row with the same word.
- Do not start three sentences in a row with the subject, like "The model... The model... The output...".

## 2.3 How to count

- A word is anything between spaces. "fine-tuning" counts as one word. "GPT-4" counts as one word.
- Numbers count as one word each.
- A sentence ends at a full stop, question mark, or exclamation mark.
- A list item counts as a sentence if it has a verb. A fragment without a verb is not counted.
- Do not count headings, code, equations, URLs, or table cells.

## 2.4 How to fix a long sentence

1. Find the "and", "which", "because", or "while" that joins two ideas.
2. Split the sentence there into two.
3. Repeat the subject in the second sentence if needed, like "This step..." or "The model...".
4. Do not fix length by deleting meaning.

- Bad (27 words): "The attention layer computes a weighted sum over all tokens in the sequence, which means its cost grows quickly as the input gets longer and longer."
- Good (11 and 10 words): "The attention layer computes a weighted sum over all tokens. So its cost grows quickly as the input gets longer."

## How to check

1. Count the words in every sentence and write the counts in a list.
2. Work out the average.
3. Mark every sentence over 20 words. Each one fails.
4. Check the variety rules in 2.2.
