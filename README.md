# AuthorConsole

A browser-based writing environment that creates a cryptographic provenance record for human-authored text.

## The problem

AI detection tools guess from the finished page. They are wrong by design — and wrong in both directions. Andrea Bartz [wrote in the NYT in March](https://www.nytimes.com/2026/03/25/opinion/shy-girl-ai-publishing.html) that her own prose, written without AI assistance, was flagged as 82% AI-generated. Detection is broken. It cannot be fixed.

AuthorConsole records the writing session instead.

## What it does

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
