# Changelog

## 1.1.0

Added after reviewing [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and [blader/humanizer](https://github.com/blader/humanizer). All additions written from scratch in this skill's own taxonomy; see `references/NOTICE.md`.

**New iron rule**

- **Rule 0, never invent content.** Placed above the existing rules because it is the only failure a second pass cannot undo. Covers the three specific pressures that break it (vagueness begging for a number, emotional flatline begging for an anecdote, a gap begging for a bridge), the line between voice and fact, and what to do when the honest version is weaker. Wired into the audit pass as the first question and into the output format as a "gaps I did not fill" section.

**New patterns, both engines**

- `1.6` / `2.7` **participial commentary** — the trailing clause that comments on a fact's importance without adding information ("..., marking a pivotal shift", "מה שמדגיש את החשיבות של"). Includes the deletion test.
- `1.7` / `2.8` **aphorism formulas** — ordinary claims recast as portable maxims ("X is the currency of Y", "X היא השפה של Y"). Flags on the stack, not the single deliberate line.
- `9.9` / `9.5` **manufactured punchlines and staccato drama** — engineered closers and fragment stacks. Notes the tension with the existing sentence-variety rule.

**New sections**

- **Signs of human writing: protect these on sight** — an explicit protect-list in both engines, replacing prose-only guidance. The Hebrew version adds two signals the English one has no equivalent for: precise Israeli slang and natural Hebrew-English code-switching.
- **Voice calibration from a writing sample** — extract rhythm, openings, vocabulary level, tics, and stance from a user-supplied sample and match them. Explicitly subordinate to Rule 5: a sample governs everything except the em-dash.
- **`embedded` mode** — output only the finished text, no signature and no report, for when another skill calls this one as a step.

## 1.0.0

Initial release. Bilingual router, Hebrew and English engines, 4-level register spine, doubt rule, six iron rules, deterministic em-dash enforcement script.
