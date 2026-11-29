# Before and after

Each "before" shows the patterns these rules remove.
The "before" text breaks the rules on purpose, so do not copy it.

## Explainer

Before:

> Great question! Let's delve into how attention works — it's truly a pivotal concept in the realm of NLP. At its core, attention isn't just a mechanism; it's a paradigm shift. The nonlinearity in each layer, combined with the attention weights, allows the model to seamlessly capture intricate, nuanced, and multifaceted relationships between tokens. Furthermore, the activation is then passed to the next block.

Problems: filler opener (6.1), em dash (1.1), semicolon (1.2), banned words (3.2), "not X, but Y" (6.3), list of three (6.4), "Furthermore" (5.2), a 22-word sentence (2.1), and "nonlinearity" drifting into "activation" (4.1).

After:

> Attention lets each token decide which other tokens matter for it. For every pair of tokens, the model computes a score. These scores become weights that add up to one. The model then takes a weighted sum of the other tokens' vectors. This sum is the attention output, and it goes on to the next block.

## Paper

Before:

> Our robust framework leverages a novel approach to significantly enhance performance across a wide range of benchmarks; notably, it achieves state-of-the-art results. The proposed method — which we call SAE-Lens — utilizes sparse autoencoders to meticulously decompose the residual stream into interpretable features.

After:

> We propose SAE-Lens, a method that splits the residual stream into interpretable features. SAE-Lens trains a sparse autoencoder (SAE) on activations from each layer. On three interpretability benchmarks, it beats the best prior method by 4 to 9 points (Table 2).

## Social post

Before:

> 🚀 Excited to share something game-changing! Have you ever wondered why LLMs hallucinate? It's not about the data — it's about the decoding. Here's what I learned 👇 Thoughts?

After:

> We cut hallucinations in our LLM by 30% without new training data. The change was in decoding. We lowered the temperature on factual questions and kept it high for open-ended ones. The model got both more accurate and less dull.

## Email to a professor (formal level)

Before:

> Hey Prof! Hope you're doing great! I'm super interested in your work on interpretability and was wondering if you've got any openings. Let me know, thanks!

After:

> Dear Professor Rao,
>
> My name is Arjun Mehta, and I am a final-year B.Tech student in computer science at [University]. I read your 2025 paper on sparse autoencoders and would like to work on a related problem. I have attached a two-page summary of my project on feature steering in small language models. Could you please tell me whether you are taking research interns this summer? I would be happy to share my code and results.
>
> Thank you for your time.
>
> Best regards,
> Arjun Mehta
> [University], [Phone]

## Email to a colleague (polite level)

Before:

> I hope this email finds you well! I just wanted to follow up on my previous message regarding the comprehensive evaluation results. Please don't hesitate to reach out if you have any questions!

After:

> Hi Priya, could you send the eval results for the 7B run by Friday? I need them for the Monday review. Thanks.
