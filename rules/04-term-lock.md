# Rule 4. Term lock

Once you name a concept, keep that name for the whole text.
Language models like to swap in new words to sound varied.
In technical writing this confuses the reader.
They will think a new word means a new concept.

## 4.1 One concept, one term

- Pick one term for each concept before you draft. Write it in the glossary.
- Use that exact term every time you mean that concept.
- Do not switch to a synonym, a related term, or a more specific term.

Bad: "The activation passes through the layer. Later, the nonlinearity zeroes out negative values. Then ReLU is applied again."
Here "activation", "nonlinearity", and "ReLU" all seem to mean one thing, and the reader cannot tell.

Good: "The activation function zeroes out negative values. In this model, the activation function is ReLU. The next layer applies the same activation function."

## 4.2 When a new term is allowed

You may use a different term only when you mean a different concept.
When you do, make the difference plain the first time.
For example: "ReLU is one kind of activation function. From here on, we talk about ReLU only."

## 4.3 Keep the exact form

The same term must look the same every time.

- Case: "LLM" everywhere, not "LLM" and then "llm".
- Hyphens: "fine-tuning" everywhere, not "fine-tuning" and then "finetuning" or "fine tuning".
- Plural and short forms: if you write "sparse autoencoder (SAE)", use "SAE" after that, not "autoencoder" or "the sparse AE".
- Code names: if a term is in backticks once, keep it in backticks.

## 4.4 Acronyms

- Write the full form the first time, then the acronym in brackets. For example: "large language model (LLM)".
- After that, use only the acronym.
- Skip this for acronyms every reader knows, such as AI, GPU, and API.
- In a short post, define an acronym only if the reader might not know it.

## 4.5 Respect the user's terms

If the user or the source text already uses a term, use their term.
Do not "improve" it, even if you prefer another word.

## How to check

1. Go through the glossary one term at a time.
2. Find every place the concept appears in the text.
3. Mark any place where a different word, spelling, case, or hyphen form is used.
4. Mark any acronym used before its full form.
