# jesaz design notes

These design notes explain why jesaz keeps its aud scan report sorted, small and free of runtime dependencies.

Goal: aud scan for JSON Web Tokens. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Alg none must be rejected, or anyone can forge a token, so this case is handled explicitly.
