# Changelog

## 1.3.1

Bugfix. 1.3.0 could not be installed as a Claude skill: the `description` field was 1067 characters against a 1024 limit, so the loader rejected the file with `field 'description' in SKILL.md must be at most 1024 characters`.

The closing sentence of the description — "It edits prose for readability only; it never conceals authorship and must not be used where authorship must be disclosed" — has been removed. It carried no trigger value and it duplicated the Scope section in the body, which states the same limits at length. The description is now 944 characters. Every trigger phrase, Hebrew and English, is unchanged.

Nothing else changed. Same engines, same rules, same portability behaviour as 1.3.0.

**1.3.0 is unusable as a Claude skill. Use this version instead.**

## 1.3.0

Portability pass. The skill now installs and runs unchanged on any host that reads a `SKILL.md`, not just Claude. Not one line of the Hebrew or English engines changed.

The problem: a Codex user could not install 1.2.0. The frontmatter carried Claude-only keys, and the instructions named Claude tools directly (`AskUserQuestion`, `Bash`, `visualize:show_widget`), so on another host those steps had nothing to bind to.

**Frontmatter reduced to the portable set.** Now `name`, `version`, `license`, `description`. The nested `metadata:` map is gone and the author line moved into the body. `allowed-tools` is gone: it listed Claude tool names, and without it a host simply uses whatever it has.

**Tools replaced by capabilities.** Every step that needed a host feature now describes the feature and gives a path that works without it. A new "Portability" section at the top of `SKILL.md` states the four rules once:

- *Ask the user*: use a structured question tool if the host has one, otherwise ask in plain text with the same two or three options. Never skip the question for lack of a widget.
- *Read / write / edit a file*: do it if the host can, otherwise print the result and say the file was not written.
- *Run the dash-stripping script*: run it if a shell exists, otherwise do the manual sweep, which was already Rule 5's enforcement.
- *Show a rich card*: markdown is the default and always correct; a renderer is an optional upgrade.

**The signature card is markdown-first.** The HTML version was the primary and markdown was labelled a fallback. That is now inverted: markdown is what the skill renders, and the card is an explicit optional upgrade for hosts that can draw one. The text is identical either way.

**Added `agents/openai.yaml`** with `interface` and `policy` blocks, per the Codex skill layout.

## 1.2.0

Scope and framing pass. No pattern was added, removed, or changed. What changed is why each one is there, and what the skill says when someone asks it for the wrong thing.

**New section: what this skill is for, and what it is not for.** Sits at the top of `SKILL.md`, before the engines. States plainly that this is a line editor for drafts the writer owns, that editing prose does not change authorship, and that it must not be used to pass generated work off as your own where disclosure is required: coursework, theses, journal submissions, certifications, hiring exercises.

**New behavior.** When a request is explicitly about concealing authorship ("rewrite my essay so my professor won't know it's AI"), the skill no longer treats it as an ordinary rewrite. It says the edit does not remove the disclosure obligation, and proceeds only on those terms.

**Rules re-justified on writing-quality grounds.** Several passages explained a rule by pointing at what AI detectors weight. Those justifications are gone, replaced with the reason the rule actually earns its place, which is that the pattern makes prose worse:

- Family 9 (rhythm and uniformity), both engines: was "the strongest detection signal, weighted higher than vocabulary in detection research". Now: uniform sentence length flattens emphasis, because nothing stands out when everything is the same size. The removed claim was also unsourced.
- Family 10 (voice and emotion), English engine: was "modern detectors weight emotionally flat tone heavily". Now: flat writing does not hold a reader. Also unsourced.
- Rule 4 and its two engine restatements: was "over-polishing pushes text toward the AI statistical profile". Now: over-polishing sands off the texture that made the writing sound human.

The Liang et al. (Stanford, 2023) false-positive finding stays. It is sourced, and it argues against treating a flag as a verdict about a person.

**Description rewritten.** The trigger list dropped "שלא יזהו שזה ChatGPT" and now leads on writing quality. Plugin keyword `ai-detection` replaced with `line-editing` and `writing-quality`.

**Dogfooding.** `README.md` and `CHANGELOG.md` used em-dashes as separators throughout their own prose, in a repo whose Rule 5 is zero em-dashes. Both are now at zero. The remaining em-dashes in `SKILL.md` and `PATTERNS-EN.md` are the character under discussion in the rule that bans it, which Rule 3 exempts.

## 1.1.0

Added after reviewing [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and [blader/humanizer](https://github.com/blader/humanizer). All additions written from scratch in this skill's own taxonomy; see `references/NOTICE.md`.

**New iron rule**

- **Rule 0, never invent content.** Placed above the existing rules because it is the only failure a second pass cannot undo. Covers the three specific pressures that break it (vagueness begging for a number, emotional flatline begging for an anecdote, a gap begging for a bridge), the line between voice and fact, and what to do when the honest version is weaker. Wired into the audit pass as the first question and into the output format as a "gaps I did not fill" section.

**New patterns, both engines**

- `1.6` / `2.7` **participial commentary.** The trailing clause that comments on a fact's importance without adding information ("..., marking a pivotal shift", "מה שמדגיש את החשיבות של"). Includes the deletion test.
- `1.7` / `2.8` **aphorism formulas.** Ordinary claims recast as portable maxims ("X is the currency of Y", "X היא השפה של Y"). Flags on the stack, not the single deliberate line.
- `9.9` / `9.5` **manufactured punchlines and staccato drama.** Engineered closers and fragment stacks. Notes the tension with the existing sentence-variety rule.

**New sections**

- **Signs of human writing: protect these on sight.** An explicit protect-list in both engines, replacing prose-only guidance. The Hebrew version adds two signals the English one has no equivalent for: precise Israeli slang and natural Hebrew-English code-switching.
- **Voice calibration from a writing sample.** Extract rhythm, openings, vocabulary level, tics, and stance from a user-supplied sample and match them. Explicitly subordinate to Rule 5: a sample governs everything except the em-dash.
- **`embedded` mode.** Output only the finished text, no signature and no report, for when another skill calls this one as a step.

## 1.0.0

Initial release. Bilingual router, Hebrew and English engines, 4-level register spine, doubt rule, six iron rules, deterministic em-dash enforcement script.
