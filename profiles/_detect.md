# Detect the type

Pick exactly one profile before you write.
Use the first row in this table that matches the request.

| Signs in the request | Profile |
|:-|:-|
| Paper, abstract, related work, methods, results, arXiv, LaTeX, citations | `paper.md` |
| LinkedIn, X, Twitter, thread, post, caption, under 300 words for a feed | `social-post.md` |
| Email, message, Slack, reply to someone, cover letter | `email.md` |
| README, docs, API reference, setup guide, comments for a codebase | `docs.md` |
| Blog, article, explainer, tutorial, newsletter, "explain X" at length | `explainer.md` |
| A direct question in chat that needs a short answer | `chat-answer.md` |

## Formality level

The profile sets the shape of the text.
The level sets how formal it is, and it comes from rule 7.
Pick the level from who will read the text and why, not from how the user typed the request.
State the level together with the profile.

## If two profiles match

Pick the one that matches where the text will be published.
A LinkedIn post that explains attention is a `social-post.md`, not an `explainer.md`.

## If nothing matches

Use `explainer.md` for anything longer than about 300 words.
Use `chat-answer.md` for anything shorter.
Say which one you picked, so the user can correct you.

## If the user names a type

Use the type the user named, even if the signs point to another one.
