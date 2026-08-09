# ben-adam (בן אדם)

**A bilingual humanizer skill: takes AI-written text in Hebrew or English and rewrites it so it reads like a person wrote it.**

Most humanizer skills are English-only. Run one on Hebrew and it does the wrong thing, because Hebrew AI text and English AI text fail in opposite directions. `ben-adam` detects the language of the text and routes it to the matching engine.

---

## Why a router, not one merged catalog

The two catalogs overlap in spirit (em-dash overload, chatbot openers, significance inflation) but the *fixes* are language-specific, and at least one rule is a direct inversion:

| | English AI text | Hebrew AI text |
|---|---|---|
| **The copula** | *avoids* it: "serves as", "boasts", "features" | *overuses* it: "מהווה", "משמש", "הינו" |

Merging the two lists into one would cross these wires. Routing by language keeps each engine correct.

---

## What's in it

**Hebrew engine** — `references/PATTERNS-HE.md`, `LEXICON-HE.md`, `REGISTER-GUIDE-HE.md`

A 10-family taxonomy built for Hebrew, not translated into it: hidden-translation (English idioms calqued into Hebrew), inflation, syntactic plastic, discourse rituals, service tone, typography, gender/number, generation residue, rhythm and uniformity, voice and emotion. Plus a 4-level Hebrew register system (רשמי / מאמר / פוסט / דיבורי), a "doubt rule" for context-dependent patterns, and gender/number handling.

**English engine** — `references/PATTERNS-EN.md`

A mirrored 10-family taxonomy, a 3-tier vocabulary table, the same 4-level register spine, priority tiers (P0/P1/P2) for triaging long documents, and optional voice profiles.

**Shared machinery** — `SKILL.md`

Language detection and routing, four modes, the register spine, and six iron rules. `scripts/strip_long_dashes.py` is a deterministic safety net for the zero-em-dash rule.

---

## The iron rules

These are what make it more than find-and-replace.

**Rule 0 — never invent content.** The rewrite must not contain a fact, name, number, date, quote, or citation that wasn't in the source. This outranks every other rule, because it's the only failure a second pass can't undo: leaving an AI-ism in makes the text worse, but inventing a number makes the writer wrong in public. When the honest version is weaker because a real detail is missing, the skill says so and asks for it.

**Rule 1 — ask on context-dependent patterns.** Patterns tagged `?` for the current register are judgment calls. The skill quotes the text and asks rather than auto-fixing.

**Rule 2 — mandatory second-pass audit.** After the rewrite, re-read and answer two questions explicitly: did anything get invented, and does anything still sound like AI.

**Rule 3 — self-reference escape hatch.** When the text is *about* AI writing, don't flag the illustrative quotes.

**Rule 4 — don't over-correct human writing.** Over-polishing pushes text back *toward* the AI statistical profile, which is the opposite of the goal. Both engines carry an explicit protect-list of human-writing signals.

**Rule 5 — zero em-dashes in Hebrew output, absolute.** Not a judgment call, not negotiable by a voice sample. A humanizer that names the em-dash as the number-one AI tell must never emit one.

**Rule 6 — full scan before declaring clean.** No shortcutting because the text "already reads mostly human".

---

## Modes

| Mode | What it does |
|---|---|
| `rewrite` (default) | Flag, rewrite, audit, report |
| `detect` | Flag only, no rewrite |
| `edit` | Edit a file in place, minimal targeted edits |
| `embedded` | Output only the finished text, no report — for when another skill calls this one |

---

## Voice calibration

Give it a sample of your own writing and it extracts rhythm, habitual openings, vocabulary level, recurring tics, and stance, then matches those instead of imposing a generic "human" style. A rewrite that removes every AI-ism and still reads like a stranger has failed.

The one thing a sample cannot override is Rule 5. If your sample is full of em-dashes, the output still has zero; the skill matches what the dashes were *doing* (an aside, a beat, a self-interruption) using commas, periods, or parentheses.

---

## Honesty: signals, not proof

These patterns are statistically more common in AI output, but humans on autopilot, under deadline, in an unfamiliar genre, or writing in a second language produce the same shapes. Independent audits of AI detectors found false-positive rates above 60% on non-native English writers (Liang et al., Stanford, 2023).

This is a writing-quality tool, not a verdict. Use it to clean up writing or gauge whether something reads as AI. Never use it as the sole basis for a consequential decision about authorship — academic integrity, hiring, attribution. Worth acting on; not worth ruining someone's day over.

---

## Install

**As a Claude skill (Cowork / claude.ai):** download `ben-adam.skill` from Releases and save it, or clone this repo into your skills directory.

**Claude Code:**

```bash
git clone https://github.com/USERNAME/ben-adam ~/.claude/skills/ben-adam
```

**Manually:** copy `SKILL.md`, `references/`, and `scripts/` into any agent harness that supports skill-style instructions.

---

## Usage

Paste text and ask for it in either language:

```
תעשה הומניזציה לפוסט הזה
humanize this, it reads like ChatGPT wrote it
just flag what's wrong, don't rewrite    # detect mode
fix the AI-isms in draft.md directly     # edit mode
```

It also fires without an explicit request when text shows AI fingerprints: em-dash overload, "מהווה / חשוב לציין / בעידן הדיגיטלי", "delve / leverage / serves as", chatbot openers, hashtag stuffing, German low-quotes.

---

## License and acknowledgments

MIT. See `LICENSE` and `references/NOTICE.md`.

Both engines are original work. The approach was informed by the open-source community's work on detecting AI writing tells, in particular [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (maintained by WikiProject AI Cleanup) and [blader/humanizer](https://github.com/blader/humanizer). That influence is methodological; no text from either appears here. `references/NOTICE.md` documents exactly which patterns came from reviewing them.

Built by **בר שאלתיאל** · בינה מלאכותית בגובה העיניים.
