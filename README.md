# AuthorConsole

A browser-based writing environment that creates a cryptographic provenance record for human-authored text.

## The Problem

AI detection tools operate on the finished artifact. This is a structurally difficult position: large language models are trained explicitly to produce text that is indistinguishable from human output. Detection will always be playing catch-up against a moving target optimised to defeat it. This is not a criticism of detection — it is a description of the problem space. A tool observing the end state is doing something genuinely hard.

The result is high error rates in both directions. Andrea Bartz [wrote in the NYT in March](https://www.nytimes.com/2026/03/25/opinion/shy-girl-ai-publishing.html) that her own prose, written entirely without AI assistance, was flagged as 82% AI-generated. This is not an edge case. It is the expected behaviour of a system trying to infer process from product.

## Proposed Approach

Web 2.0 was built for openness and maximum freedom. Security was retrofitted — firewalls, CAPTCHAs, content moderation — and remains a permanent arms race against bad actors exploiting a system not designed with them in mind. Web 3.0's insight was to intervene at the foundation: bake trust and verification into the protocol itself, rather than observe behaviour and try to detect fraud after the fact.

The same logic applies here. Detection observes the end state. AuthorConsole intervenes at inception — at the moment of creation — before any question of authenticity arises.

The proposal is not that detection is useless. It is that detection alone is insufficient, and that a complementary approach — provenance at the creative foundation rather than forensics on the finished product — is both more tractable and more durable.

## What it Does

Every keystroke, edit, idle pause, and paste event is logged and timestamped in real time. When you attest a checkpoint, the tool seals a SHA-256 hash of the current text alongside session metadata into an immutable ledger — each entry signed against the previous one.

The result is a self-verifiable credential: proof that a human sat at a keyboard, typed this text, revised it in this sequence, over this much time.

- No server. No account. Nothing transmitted.
- Single HTML file — open in any browser, works offline.
- The credential is a small JSON file you submit alongside your manuscript.
- Any party can verify it client-side. The math either checks out or it doesn't.

## Use

Download `author-console.html` and open it in a browser. That's it.

## Paper

Full writeup — system design, threat models, limitations, proposed open credential standard:

→ [a-i-ron.com](https://a-i-ron.com)

## Is this a stupid idea?

Maybe. The threat models are real: a sufficiently motivated forger with a custom keyboard logger could fabricate a plausible session. The paper discusses this honestly. The argument is that this raises the cost of forgery high enough to matter for most real-world cases — prize submissions, publisher queries, academic work — where the forger is not a nation-state.

Discussion and proposed improvements welcome. Open an issue or join the Discord:

→ [discord.gg/ZENbJEB4](https://discord.gg/ZENbJEB4)

## License

MIT
