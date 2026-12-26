# Security and repository integrity

- Use ExteraGram as the sole Telegram-client base.
- Do not import code, runtime dependencies, workflows or assets from unrelated Telegram clients.
- AutoCorrect is a separate user plugin and is excluded from Abysside.
- Never commit API hashes, tokens, passwords, private keys or keystores.
- Do not claim encryption, privacy guarantees or Ghost Mode behavior without implementation and tests.
- Keep original user assets immutable; store derived versions separately and record provenance and SHA-256.
- Use guarded patches and fail closed when source anchors or hashes differ.
- Do not rewrite Git history or delete branches without explicit approval.
- Keep archived source materials clearly marked as historical; do not execute archived workflows or patchers without a fresh review.
- Preserve upstream license notices and attribution.
