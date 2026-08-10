# ben-adam (בן אדם)

**A bilingual humanizer skill: takes AI-written text in Hebrew or English and rewrites it so it reads like a person wrote it.**

**סקיל הומניזציה דו-לשוני: לוקח טקסט שנכתב על ידי AI, בעברית או באנגלית, ומשכתב אותו שיישמע כאילו בן אדם כתב אותו.**

[עברית](#עברית) · [English](#english)

---

## English

Most humanizer skills are English-only. Run one on Hebrew and it does the wrong thing, because Hebrew AI text and English AI text fail in opposite directions. `ben-adam` detects the language of the text and routes it to the matching engine.

### Why a router, not one merged catalog

The two catalogs overlap in spirit (em-dash overload, chatbot openers, significance inflation) but the *fixes* are language-specific, and at least one rule is a direct inversion:

| | English AI text | Hebrew AI text |
|---|---|---|
| **The copula** | *avoids* it: "serves as", "boasts", "features" | *overuses* it: "מהווה", "משמש", "הינו" |

Merging the two lists into one would cross these wires. Routing by language keeps each engine correct.

### What's in it

**Hebrew engine:** `references/PATTERNS-HE.md`, `LEXICON-HE.md`, `REGISTER-GUIDE-HE.md`

A 10-family taxonomy built for Hebrew, not translated into it: hidden-translation (English idioms calqued into Hebrew), inflation, syntactic plastic, discourse rituals, service tone, typography, gender/number, generation residue, rhythm and uniformity, voice and emotion. Plus a 4-level Hebrew register system (רשמי / מאמר / פוסט / דיבורי), a "doubt rule" for context-dependent patterns, and gender/number handling.

**English engine:** `references/PATTERNS-EN.md`

A mirrored 10-family taxonomy, a 3-tier vocabulary table, the same 4-level register spine, priority tiers (P0/P1/P2) for triaging long documents, and optional voice profiles.

**Shared machinery:** `SKILL.md`

Language detection and routing, four modes, the register spine, and the iron rules. `scripts/strip_long_dashes.py` is a deterministic safety net for the zero-em-dash rule.

### The iron rules

These are what make it more than find-and-replace.

**Rule 0, never invent content.** The rewrite must not contain a fact, name, number, date, quote, or citation that wasn't in the source. This outranks every other rule, because it's the only failure a second pass can't undo: leaving an AI-ism in makes the text worse, but inventing a number makes the writer wrong in public. When the honest version is weaker because a real detail is missing, the skill says so and asks for it.

**Rule 1, ask on context-dependent patterns.** Patterns tagged `?` for the current register are judgment calls. The skill quotes the text and asks rather than auto-fixing.

**Rule 2, mandatory second-pass audit.** After the rewrite, re-read and answer two questions explicitly: did anything get invented, and does anything still sound like AI.

**Rule 3, self-reference escape hatch.** When the text is *about* AI writing, don't flag the illustrative quotes.

**Rule 4, don't over-correct human writing.** Over-polishing sands off the texture that made the writing sound human, which is the opposite of the goal. Both engines carry an explicit protect-list of human-writing signals.

**Rule 5, zero em-dashes in Hebrew output, absolute.** Not a judgment call, not negotiable by a voice sample. A humanizer that names the em-dash as the number-one AI tell must never emit one.

**Rule 6, full scan before declaring clean.** No shortcutting because the text "already reads mostly human".

### Modes

| Mode | What it does |
|---|---|
| `rewrite` (default) | Flag, rewrite, audit, report |
| `detect` | Flag only, no rewrite |
| `edit` | Edit a file in place, minimal targeted edits |
| `embedded` | Output only the finished text, no report, for when another skill calls this one |

### Voice calibration

Give it a sample of your own writing and it extracts rhythm, habitual openings, vocabulary level, recurring tics, and stance, then matches those instead of imposing a generic "human" style. A rewrite that removes every AI-ism and still reads like a stranger has failed.

The one thing a sample cannot override is Rule 5. If your sample is full of em-dashes, the output still has zero; the skill matches what the dashes were *doing* (an aside, a beat, a self-interruption) using commas, periods, or parentheses.

### Scope: what this is for

`ben-adam` is a line editor for drafts you own. Every pattern in both engines is here because it makes prose worse, not because of how any classifier scores it. The skill is not tuned against AI detectors, claims nothing about what one outputs, and no rule in it was chosen with that as the goal.

Editing prose does not change who wrote something. Where authorship or AI use has to be disclosed, that obligation is unchanged by running this or anything else.

**Do not use it to pass off generated work as your own** where that breaks a rule: coursework, theses, journal submissions, certifications, hiring exercises, or any platform that requires disclosure. The skill says so in its own instructions and will say it back to you if you ask for that directly.

**Use it for** your own posts, newsletters, marketing copy, documentation, and internal writing, where the goal is prose that reads like a person and authorship is not in question.

### Honesty: signals, not proof

These patterns are statistically more common in machine-written output, but humans on autopilot, under deadline, in an unfamiliar genre, or writing in a second language produce the same shapes. Independent audits of AI detectors found false-positive rates above 60% on non-native English writers (Liang et al., Stanford, 2023).

So a flag is a writing observation, not a verdict about a person. Never use one as the sole basis for a consequential decision about someone: academic integrity, hiring, attribution. Worth acting on; not worth ruining someone's day over.

### Install

One build, every host. From 1.3.0 the skill names no vendor tool: it describes the capability it needs and gives a path that works when the host lacks it. Nothing to fork, nothing to convert.

**Claude / Cowork:** download [`ben-adam.skill`](ben-adam.skill) and save it as a skill.

**Claude Code:**

```bash
git clone https://github.com/bar148/ben-adam-humanizer ~/.claude/skills/ben-adam
```

**Codex CLI:**

```bash
git clone https://github.com/bar148/ben-adam-humanizer ~/.codex/skills/ben-adam
```

**ChatGPT (Skills):** upload `ben-adam.skill`, or point it at this repo.

**Anything else:** copy `SKILL.md`, `references/`, and `scripts/` into any harness that reads skill-style instructions. `agents/openai.yaml` is optional metadata; hosts that do not know it ignore it.

### Usage

Paste text and ask for it in either language:

```
תעשה הומניזציה לפוסט הזה
humanize this, it reads like ChatGPT wrote it
just flag what's wrong, don't rewrite    # detect mode
fix the AI-isms in draft.md directly     # edit mode
```

It also fires without an explicit request when text shows AI fingerprints: em-dash overload, "מהווה / חשוב לציין / בעידן הדיגיטלי", "delve / leverage / serves as", chatbot openers, hashtag stuffing, German low-quotes.

---

## עברית

רוב סקילי ההומניזציה עובדים באנגלית בלבד. מפעילים אותם על עברית והם עושים את הדבר הלא נכון, כי טקסט AI בעברית וטקסט AI באנגלית נכשלים בכיוונים הפוכים. `ben-adam` מזהה את שפת הטקסט ומנתב אותה למנוע המתאים.

### למה ראוטר ולא קטלוג ממוזג

שני הקטלוגים חופפים ברוחם (עודף מקף ארוך, פתיחי צ'אטבוט, ניפוח חשיבות) אבל **התיקונים** תלויי שפה, ולפחות כלל אחד הוא היפוך ישיר:

| | טקסט AI באנגלית | טקסט AI בעברית |
|---|---|---|
| **האוגד** | *בורח* ממנו: "serves as", "boasts" | *מנפח* אותו: "מהווה", "משמש", "הינו" |

מיזוג שתי הרשימות לאחת היה מצליב את החוטים האלה. ניתוב לפי שפה שומר על כל מנוע נכון.

### מה יש בפנים

**המנוע העברי:** `references/PATTERNS-HE.md`, `LEXICON-HE.md`, `REGISTER-GUIDE-HE.md`

טקסונומיה בת עשר משפחות שנבנתה לעברית, לא תורגמה אליה: תרגום נסתר (אידיומים אנגליים שהוקלקו לעברית), ניפוח, פלסטיק תחבירי, ריטואלים של שיח, טון שירות, טיפוגרפיה, מגדר ומספר, שאריות ג'נרוט, קצב ואחידות, קול ורגש. בנוסף מערכת משלב עברית בת ארבע רמות (רשמי / מאמר / פוסט / דיבורי), "כלל הספק" לדפוסים תלויי הקשר, וטיפול במין ומספר.

**המנוע האנגלי:** `references/PATTERNS-EN.md`

טקסונומיה מקבילה בת עשר משפחות, טבלת אוצר מילים בשלוש דרגות, אותו שדרת משלב, דרגות עדיפות (P0/P1/P2) לטריאז' של מסמכים ארוכים, ופרופילי קול אופציונליים.

### כללי הברזל

אלה מה שהופך את זה ליותר מ-find and replace.

**כלל 0, לעולם לא להמציא תוכן.** השכתוב לא יכיל עובדה, שם, מספר, תאריך, ציטוט או מקור שלא היו במקור. הכלל הזה גובר על כל השאר, כי זה הכשל היחיד שמעבר שני לא יכול לתקן: להשאיר AI-ism בפנים עושה את הטקסט גרוע יותר, אבל להמציא מספר עושה את הכותב טועה בפומבי. כשהגרסה הכנה חלשה יותר בגלל שחסר פרט אמיתי, הסקיל אומר את זה ומבקש אותו.

**כלל 1, לשאול על דפוסים תלויי הקשר.** דפוסים שמסומנים `?` במשלב הנוכחי הם שיקול דעת. הסקיל מצטט את הטקסט ושואל במקום לתקן אוטומטית.

**כלל 2, מעבר ביקורת שני, חובה.** אחרי השכתוב, לקרוא שוב ולענות במפורש על שתי שאלות: האם הומצא משהו, והאם משהו עדיין נשמע כמו AI.

**כלל 3, פטור התייחסות עצמית.** כשהטקסט **עוסק** בכתיבת AI, לא לסמן את הציטוטים הממחישים.

**כלל 4, לא לתקן יתר על המידה כתיבה אנושית.** ייפוי יתר מוחק את החספוס שגרם לכתיבה להישמע אנושית, וזה ההפך מהמטרה. שני המנועים נושאים רשימת הגנה מפורשת של סימני כתיבה אנושית.

**כלל 5, אפס מקפים ארוכים בפלט עברי, מוחלט.** לא שיקול דעת, ולא ניתן לביטול על ידי דוגמת כתיבה. הומניזר שמכריז על המקף הארוך כתל מספר אחת של AI לא יכול לפלוט אחד כזה בעצמו.

**כלל 6, סריקה מלאה לפני שמכריזים שנקי.** בלי קיצורי דרך כי הטקסט "כבר נקרא בעיקר אנושי".

### מצבים

| מצב | מה הוא עושה |
|---|---|
| `rewrite` (ברירת מחדל) | לסמן, לשכתב, לבקר, לדווח |
| `detect` | לסמן בלבד, בלי שכתוב |
| `edit` | לערוך קובץ במקום, עריכות מינימליות וממוקדות |
| `embedded` | פלט של הטקסט המוגמר בלבד, בלי דוח, לשימוש כשסקיל אחר קורא לזה |

### כיול קול

נותנים לו דוגמה מהכתיבה שלכם והוא מחלץ ממנה קצב, פתיחות הרגליות, רמת אוצר מילים, טיקים חוזרים ועמדה, ואז מתאים את עצמו אליהם במקום לכפות סגנון "אנושי" גנרי. שכתוב שהסיר כל AI-ism ועדיין נקרא כמו זר, נכשל.

הדבר היחיד שדוגמה לא יכולה לעקוף הוא כלל 5. אם הדוגמה שלכם מלאה במקפים ארוכים, בפלט עדיין יהיו אפס. הסקיל מתאים את **התפקוד** שהמקפים עשו (הערת אגב, פאוזה, קטיעה עצמית) באמצעות פסיקים, נקודות או סוגריים.

### למה הסקיל מיועד

`ben-adam` הוא עורך לשוני לטיוטות שאתם הבעלים שלהן. כל דפוס בשני המנועים נמצא שם כי הוא הופך כתיבה לגרועה יותר, לא בגלל איך מסווג כלשהו מנקד אותה. הסקיל לא מכויל מול גלאי AI, לא טוען שום דבר לגבי מה גלאי כזה יפלוט, ואף כלל בו לא נבחר מתוך המטרה הזאת.

עריכה לשונית לא משנה מי כתב את הטקסט. במקום שבו יש חובה לגלות מי כתב או שנעשה שימוש ב-AI, החובה הזאת נשארת בדיוק כמו שהיא.

**אל תשתמשו בו כדי להגיש תוצר שנוצר במודל כאילו הוא שלכם** במקום שבו זה מפר כלל: עבודות אקדמיות, תזות, הגשות לכתבי עת, הסמכות, מבחני קבלה לעבודה, או כל פלטפורמה שמחייבת גילוי. זה כתוב בתוך הוראות הסקיל עצמו, והוא יגיד לכם את זה בחזרה אם תבקשו ממנו בדיוק את זה.

**כן להשתמש בו** בפוסטים שלכם, בניוזלטר, בקופי שיווקי, בתיעוד ובכתיבה פנים-ארגונית, כשהמטרה היא ניסוח שנקרא כמו בן אדם ואין שאלה לגבי מי כתב.

### כנות: אותות, לא הוכחה

הדפוסים האלה שכיחים יותר סטטיסטית בטקסט שנכתב במודל, אבל בני אדם על טייס אוטומטי, תחת דדליין, בז'אנר לא מוכר, או שכותבים בשפה שנייה, מייצרים בדיוק את אותן צורות. בדיקות עצמאיות של גלאי AI מצאו שיעורי false positive של מעל 60% אצל כותבים שאנגלית אינה שפת אמם (Liang et al., Stanford, 2023).

לכן סימון הוא הערה על הכתיבה, לא פסק דין על בן אדם. לעולם לא כבסיס יחיד להחלטה בעלת השלכות לגבי מישהו, לא ביושרה אקדמית, לא בגיוס ולא בייחוס. שווה לפעול לפיו, לא שווה להרוס למישהו את היום בגללו.

### התקנה

גרסה אחת לכל הפלטפורמות. מ-1.3.0 הסקיל לא מזכיר שום כלי של ספק מסוים: הוא מתאר את היכולת שהוא צריך ונותן דרך שעובדת גם כשהיא חסרה. אין מה לפצל ואין מה להמיר.

**Claude / קוורק:** להוריד את [`ben-adam.skill`](ben-adam.skill) ולשמור כסקיל.

**Claude Code:**

```bash
git clone https://github.com/bar148/ben-adam-humanizer ~/.claude/skills/ben-adam
```

**Codex CLI:**

```bash
git clone https://github.com/bar148/ben-adam-humanizer ~/.codex/skills/ben-adam
```

**ChatGPT (Skills):** להעלות את `ben-adam.skill`, או להפנות לריפו הזה.

**כל השאר:** להעתיק את `SKILL.md`, `references/` ו-`scripts/` לכל סביבה שקוראת הוראות בסגנון סקיל. `agents/openai.yaml` הוא מטא-דאטה אופציונלי, וסביבות שלא מכירות אותו פשוט מתעלמות ממנו.

### שימוש

מדביקים טקסט ומבקשים, בכל אחת מהשפות:

```
תעשה הומניזציה לפוסט הזה
תנקה AI מהטקסט הזה
רק תסמן, אל תשכתב              # מצב detect
תנקה את draft.md ישירות         # מצב edit
```

הוא נדלק גם בלי בקשה מפורשת כשהטקסט מראה טביעות אצבע של AI: עודף מקף ארוך, "מהווה / חשוב לציין / בעידן הדיגיטלי", "delve / leverage / serves as", פתיחי צ'אטבוט, ערימת האשטגים, מרכאות גרמניות נמוכות.

---

## License and acknowledgments

MIT. See `LICENSE` and `references/NOTICE.md`.

Both engines are original work. The approach was informed by the open-source community's work on detecting AI writing tells, in particular [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (maintained by WikiProject AI Cleanup) and [blader/humanizer](https://github.com/blader/humanizer). That influence is methodological; no text from either appears here. `references/NOTICE.md` documents exactly which patterns came from reviewing them.

Built by **בר שאלתיאל** · בינה מלאכותית בגובה העיניים.
