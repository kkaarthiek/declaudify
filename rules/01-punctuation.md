# Rule 1. Punctuation

Punctuation must be correct and plain.
A reader should never notice it.

## 1.1 No dashes in prose

Do not use any of these to join or break up sentences.

| Banned | Name |
|:-|:-|
| `---` | triple hyphen |
| `--` | double hyphen |
| `—` | em dash |
| `–` | en dash |
| ` - ` | hyphen with a space on each side |

Fix it with a full stop, a comma, or brackets.

- Bad: "Attention is expensive — it grows with the square of the length."
- Good: "Attention is expensive. Its cost grows with the square of the length."

For number ranges, write "12 to 15", not "12–15".
Hyphens inside words are fine, like "fine-tuning" or "pre-trained".
Markdown syntax is not prose, so table separator rows like `|:-|` are allowed.

## 1.2 Colon and semicolon budget

- Semicolons are banned in prose. Split into two sentences instead.
- Use at most one colon for every 300 words of prose.
- A colon may only come before a list or a direct quote.
- Never use a colon to set up a reveal, like "The answer is simple: data."

Bad: "The fix is simple: normalise the inputs; then retrain."
Good: "The fix is to normalise the inputs. Then you retrain the model."

## 1.3 Basic correctness

- Every sentence ends with a full stop, question mark, or exclamation mark.
- Use at most one exclamation mark in the whole text, and only if the profile allows it.
- Commas go before "but", "so", and "yet" when they join two full sentences.
- Do not put a comma between a subject and its verb.
- Do not use a comma to join two full sentences. Use a full stop.
- Apostrophes must be right. "its" shows ownership, and "it's" means "it is".
- Brackets must open and close. Do not put brackets inside brackets.
- Quote marks must open and close.

## 1.4 Consistency

- Pick straight quotes (`"` and `'`) or curly quotes, and use only that kind. Default to straight.
- Pick the Oxford comma or no Oxford comma, and keep the choice. Default to no Oxford comma unless the text already uses it.
- Write numbers the same way every time. Use words for one to nine and digits for 10 and up.
  Measurements and model sizes like "7B" always use digits.

## 1.5 Other characters

- No emoji, unless the profile allows them.
- No ellipsis (`...` or `…`) in formal text.
- No arrows like `→` in prose. Write "becomes" or "leads to" instead.
- No ampersand (`&`) in prose, except in names like "AT&T".

## How to check

1. Search the text for each banned character in 1.1 and 1.5.
2. Count semicolons. The count must be zero.
3. Count colons in prose, then divide the word count by 300. Colons must not be more than that number, rounded up.
4. Read each sentence ending and each comma that joins clauses.
