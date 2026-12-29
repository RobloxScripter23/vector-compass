# VectorLab — A Game Played with Embeddings

Solve word-algebra equations (`King − Man + Woman ≈ ?`) and play Semantic Hot/Cold using **real vector embeddings** from `POST https://gen.pollinations.ai/v1/embeddings`.

Built for Pollinations Quest [#23936](https://github.com/pollinations/pollinations/issues/23936).

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

## Live Demo
https://robloxscripter23.github.io/vector-compass/

## Features
- **Vector Algebra Mode**: Computes `vec(A) - vec(B) + vec(C)` and scores your guess with cosine similarity.
- **Semantic Hot/Cold Mode**: Guess the hidden target concept using live embedding similarity bars.
- **Quest-credit models**: Defaults to `openai/text-embedding-3-small`, plus `cohere/embed-v5.0-fast` and `openai/text-embedding-3-large` (all `paid_only: false`).
- **Pollinations Pay (`<polli-connect>`)**: 100% browser-side, zero backend.
