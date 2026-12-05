# Examples

`skill-reader/` holds a small fixture skill with deliberately risky lines and the output a correct run of `skill-reader` should give. To try it:

1. Install `skill-reader` (see the main README).
2. In Claude Code, ask: "Use skill-reader on examples/skill-reader/risky-skill".
3. Compare with `skill-reader/expected-output.md`. The last line must be `STOP`.

The fixture is not a real skill. Do not install it, and do not run its scripts.
