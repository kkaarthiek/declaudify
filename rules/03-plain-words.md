# Rule 3. Plain words

Write the way you would explain things to a smart friend outside the field.
Technical terms from NLP and machine learning are allowed and expected.
Fancy general words are not.

## 3.1 What counts as a domain term

A domain term is a word that NLP researchers use with an exact meaning.
These are allowed and should not be simplified.
Examples include activation, attention, embedding, token, logits, softmax, gradient, loss, perplexity, fine-tuning, decoder, residual stream, layer norm, and sparse autoencoder.

The test is simple.
If a researcher would use this word in a paper with the same meaning, it is a domain term.
If it is a general English word made to sound smart, it is not.

## 3.2 Banned words

Replace these every time. The right column shows plain choices.

| Banned | Use instead |
|:-|:-|
| delve, delve into | look at, explore |
| leverage | use |
| utilize, utilise | use |
| robust | strong, reliable (or say what it survives) |
| seamless, seamlessly | smooth, easy (or drop it) |
| pivotal, crucial, paramount | important, key (or drop it) |
| underscore, underline (as verbs) | show |
| landscape | field, area |
| realm | area |
| tapestry | (drop it) |
| intricate | complex, detailed |
| multifaceted | has many parts |
| nuanced | subtle (or say what the detail is) |
| foster | build, encourage |
| harness | use |
| navigate (meaning "deal with") | handle, work through |
| showcase | show |
| embark | start |
| endeavor, endeavour | effort, try |
| facilitate | help, allow |
| commence | start |
| plethora, myriad | many |
| holistic | complete, whole |
| synergy | (say what works together) |
| paradigm | approach, model |
| cutting-edge, state-of-the-art (as hype) | new, best (or give the number) |
| game-changer, revolutionary | (say what changed) |
| unlock, unleash | allow, enable |
| elevate | improve |
| streamline | simplify |
| empower | let, help |
| comprehensive | full, complete |
| meticulous, meticulously | careful, carefully |
| vital | important |
| notably | (drop it) |
| arguably | (drop it, or make the argument) |
| essentially, fundamentally | (drop it) |
| in essence | (drop it) |
| it is worth noting that | (drop it) |
| a testament to | shows |
| in the realm of | in |
| ever-evolving, ever-changing | changing |
| intriguing, fascinating | (drop it, or say why) |

"State-of-the-art" is allowed when you mean the best reported result on a named benchmark.

## 3.3 General rules

- Prefer short words. Write "use" not "employ", "start" not "initiate", "about" not "approximately".
- Prefer verbs to nouns. Write "we measured" not "we performed a measurement".
- Prefer active voice. Write "the model predicts the token" not "the token is predicted by the model".
  Passive voice is fine in papers when the actor does not matter.
- Do not use idioms that a non-native English reader might not know.

## How to check

1. Search the text for every word in the banned table, including other forms like "leverages" or "leveraging".
2. For every long or unusual word, apply the test in 3.1.
3. Replace anything that fails.
