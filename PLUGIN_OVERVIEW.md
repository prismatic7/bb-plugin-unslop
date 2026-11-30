# Strip the AI voice out of output

"I hope this helps", "It's important to note that", "Let me know if you have any questions" — the patterns that mark text as machine-written, and that a reader skips. Unslop removes them.

## Tool

`unslop_filter` — pass text and get it back without the patterns. In `rewrite` mode they are removed; in `flag_only` mode each one is wrapped in a warning marker so you can see what would have gone.

Call it on your own output before sending, or on text you have read and want to quote cleanly.

## What it catches

- Hedging and filler — "I hope this helps", "I'd be happy to help", "Please let me know if you have any questions", "Feel free to reach out".
- Corporate affect — "It's important to note that", "As an AI language model", "However, it's worth noting that", "I completely understand your frustration".
- Over-apologising — "I apologize for the confusion".
- Redundant sign-offs — "Happy coding!", "Good luck!", "Let me know if you need anything".

## Settings

- `customPatterns` — your own regexes, one per line, case-insensitive.
- `mode` — `rewrite` or `flag_only`.

The built-in list is short on purpose: a filter that rewrites too much is worse than one that misses a phrase.
