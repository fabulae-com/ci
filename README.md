# CI

**The Comprehensible Input engine.** Adaptive learning system for [fabulae.com](https://fabulae.com).

Tracks each child's exposure to Latin expressions, models their acquired vocabulary, and proposes the next step — always i+1. One new word in a context of known words, with illustrations.

## How it works

1. **Track** — record every expression a child has seen, how many times, in what modality (visual, audio)
2. **Model** — build a picture of their acquired vocabulary based on exposure frequency
3. **Propose** — generate the next expressions using Krashen's i+1: one unknown word surrounded by known context
4. **Generate** — call [pictor](https://github.com/fabulae-com/pictor) to illustrate new expressions
5. **Present** — assemble expressions into ordered collections for delivery

## Stack

Next.js

## Part of

[fabulae.com](https://fabulae.com) — free, open-source Latin Comprehensible Input materials for children.

## License

MIT
