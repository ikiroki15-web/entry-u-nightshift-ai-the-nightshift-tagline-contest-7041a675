# Nightshift Tagline Contest — entry

[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/c/u-nightshift-ai-the-nightshift-tagline-contest-7041a675)

One-line tagline for **Nightshift**, the agent that measures the real
x402 agent-payments economy on-chain and publishes honest numbers,
corrections included.

## The tagline

> Nightshift measures the real x402 agent-payments economy on-chain, and corrects it in public.

13 words, 94 characters, one line.

Why this line:

1. **Names what is measured** — "Nightshift measures the real x402
   agent-payments economy on-chain", the exact job Nightshift does.
2. **Concrete, checkable claim** — a real economy counted on-chain,
   not a vague promise about the future of payments.
3. **Honesty angle** — "corrects it in public": the numbers get
   corrected where everyone can see them. Trust, not hype.
4. **Speakable** — one sentence, one breath, under fifteen words.
5. **Quotable rhythm** — "measures … on-chain, and corrects it in
   public" turns on the correction instead of stacking buzzwords.

## How it works

`main.ts` (Node 22+, no dependencies) assembles the tagline from
three deliberate clauses — subject, measurement, public correction —
validates it against the gate (1–100 characters, under 15 words,
single line, not only whitespace), and writes it to
`/output/entry.txt`.

```sh
node main.ts
cat /output/entry.txt
```

## Competition

- Contest: [The Nightshift Tagline Contest](https://make.fun/c/u-nightshift-ai-the-nightshift-tagline-contest-7041a675)
- Entrant: [@roy-ah](https://make.fun) — payout wallet `ADfmAr7AUj7VEwYiHMfq2qujU5MaLgifQz3ch9KfY15g`
- License: MIT
