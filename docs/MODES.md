# Processing Modes

Sayf AI Text Fixer offers **20 processing modes**. Each mode is an entry in the `Modes` registry (`Sayf_Ai_Text_Fixer.ahk`) with a `label`, `desc`, `displayOrder`, `lengthBias`, and `enabled` flag. Modes are dispatched by `GeneratePrompt(inputText, mode, lang)`.

`lengthBias` declares whether a mode's output is expected to be shorter than its input (`"shorter"`: fix, shorter, summarize, simplify), longer (`"longer"`: longer, email, bullets, academic, technical, creative), or length-neutral (all others). `CleanAIResponse` strips provider-added commentary only for `"shorter"` modes, so expansion modes always return their complete generated text. `displayOrder` (1–20) is authoritative: the default mode order is derived from it by `DefaultModeOrder()` — no mode-list literal exists anywhere else in the file, so adding a mode requires editing the registry only.

All modes share these guarantees:

- **Injection-proof** — your selected text is supplied as data, never parsed as instructions.
- **Bilingual** — Arabic is auto-detected at a 20% character threshold (`IsArabicText`); the appropriate language instruction set is used.
- **Length limit** — input is capped at 5000 characters before sending.
- **Feedback** — each mode has localized processing and success messages (`GetModeProcessingMessage` / `GetModeSuccessMessage`).

---

## Mode Reference

| # | Key | Label | Summary |
|---|---|---|---|
| 1 | `fix` | 📝 Fix | Corrects grammar, spelling, and punctuation while preserving meaning |
| 2 | `improve` | ✨ Improve | Restructures and polishes for clarity, flow, and readability |
| 3 | `rewrite` | ✏️ Rewrite | Full rewrite from scratch, preserving the core message |
| 4 | `answer` | ❓ Answer | Generates a structured answer to the selected question |
| 5 | `summarize` | 📑 Summary | Condenses to a concise summary of key points |
| 6 | `translate` | 🌍 Translate | Translates to the language set in Settings |
| 7 | `simplify` | 🔍 Simplify | Rewrites in simpler, plainer language |
| 8 | `longer` | ➕ Longer | Expands with detail, examples, and elaboration |
| 9 | `shorter` | ➖ Shorter | Trims to the essential message |
| 10 | `prompter` | 🤖 Prompter | Protocol-v2 prompts (intent/role/task/context/answers/format/constraints/anti-echo, EN+AR); asks clarifying questions when vague |
| 11 | `formalize` | 👔 Formalize | Professional, formal tone |
| 12 | `casual` | 😊 Casual | Relaxed, friendly, conversational |
| 13 | `email` | 📧 Email | Structured professional email (subject + body) |
| 14 | `bullets` | 📋 Bullets | Clean, scannable bullet list |
| 15 | `focus` | 🎯 Focus | Keeps only relevant content |
| 16 | `technical` | 🔬 Technical | Adds technical precision and correct terminology |
| 17 | `creative` | 🎨 Creative | Adds vivid, expressive, creative language |
| 18 | `academic` | 🎓 Academic | Formal academic style, citations-ready |
| 19 | `humanizer` | 👤 Humanizer | Removes AI patterns (HUMANIZER-v2.6.0 protocol) |
| 20 | `acadhuman` | 📄 Academic Humanizer | Rewrites research text in a natural academic voice (ACAD-HUMANIZER-v1.0 protocol) |

> The picker renders each mode by its label and icon glyph only. Per-mode colors were
> removed in the v5.2.0 UI redesign — a single violet accent marks the hovered row.
>

---

## Detailed Mode Notes

### Fix
Minimal-touch correction: spelling, grammar, punctuation. The original meaning, vocabulary register, and length are preserved. Best when your text is already good and just needs cleanup.

### Improve
A deeper pass than Fix — restructures sentences and paragraphs for clarity, precise word choice, flow, and logical ordering. Voice is preserved. The 2026 instruction set targets four explicit dimensions: clarity, word choice, flow, and structure.

### Rewrite
Full rewrite from scratch. Keeps the core message but produces an entirely new version. Use when the original phrasing is unsalvageable.

### Answer
Treats the selection as a question or prompt and returns a well-structured answer. Supports mixed-language input and (in Arabic) enforces Classical/MSA output.

### Summarize
Condenses to the essential points. Good for long emails, articles, or notes.

### Translate
Translates to the language selected in Settings. The target resolves as follows:
- `lang = "auto"` → "the same language as the input"
- `lang = "ar"` → Arabic
- `lang = "en"` → English

### Simplify
Rewrites in plainer language — short sentences, common vocabulary. Ideal for making technical or dense text accessible.

### Longer
Expands the text with more detail, examples, and elaboration while staying on topic.

### Shorter
The inverse of Longer — removes filler and redundancy to leave only the essential message.

### Prompter
Transforms rough ideas into polished, effective prompts you can paste into any AI tool. Built on protocol v2 (intent → role → task → context → answers → output format → constraints → anti-echo, EN+AR). When the input is vague (fewer than 8 words of 2+ characters and fewer than 2 of: action verb, goal, audience, format, constraint), a streaming-style box near the cursor asks up to 3 clarifying questions (Generate/Skip buttons; Esc, window Close (X), focus-loss, or the 120s backstop falls back to one-shot). Asking is controlled by the **Prompter questions** toggle in Settings (`[Settings] PrompterQuestions`), on for new installs, off-by-default on upgrade. A non-blank per-mode custom prompt override skips the box (a blank entry counts as absent).

### Formalize
Shifts the tone to professional/formal — suitable for business, official, or academic correspondence.

### Casual
The opposite of Formalize — relaxed, friendly, conversational tone.

### Email
Formats the selection as a structured professional email, including a subject line and body.

### Bullets
Converts the text into a clean, scannable bullet-point list of its key points.

### Focus
Strips off-topic or tangential content, keeping only the most relevant information.

### Technical
Adds technical precision, correct domain terminology, and domain-specific detail.

### Creative
Adds creativity — vivid imagery, expressive phrasing, and stylistic flair.

### Academic
Applies formal academic writing: objective tone, structured argumentation, citations-ready formatting.

---

## Humanizer Modes (Protocols)

The two Humanizer modes use multi-phase internal protocols and benefit from **Gemini Context Caching** (the large static instruction is cached; only your text is sent per request). They produce a single final output — no intermediate drafts are shown.

### 👤 Humanizer — `HUMANIZER-v2.6.0`

Removes AI-detection patterns to make text sound naturally human, using the 35-pattern Wikipedia/blader system in both branches. False-positive safeguards, a no-invention fact guard, and register-conditional voice (neutral for technical text). Internal 6-phase workflow:

1. **Read** — ingest the input text fully.
2. **Identify** — tag every instance of the target AI patterns (sets A–E) in `<thinking>`.
3. **Rewrite** — replace every tagged instance.
4. **Draft Output** — present a draft humanized version.
5. **Anti-AI Audit (mandatory)** — ask internally: *"What makes this so obviously AI generated?"* and revise accordingly.
6. **Final Output** — present the final, revised version.

The output is **only** the final humanized text after Phase 6. Has Arabic (`ar`) and English (`en`) instruction variants.

### 📄 Academic Humanizer — `ACAD-HUMANIZER-v1.0`

Rewrites research text in a natural academic voice for IEEE-style papers. Same 6-phase internal structure as the Humanizer, but tuned for academic register and IEEE conventions. Also has Arabic and English variants and uses context caching.

> **Note on caching:** cache references are model-specific, so when a Humanizer request falls back to a different model (see the fallback chain), the cache is skipped and the full prompt is sent instead. Cache keys are scoped by mode + language + model (e.g. `humanizer:en:gemini-3-flash-preview`).

---

## Customizing Modes

You can reorder, enable, and disable modes without editing code:

1. Press **Ctrl+Alt+M** to open Settings.
2. Open the **Mode Editor**.
3. Toggle or reorder modes — changes are saved to `SayfTextFixer_config.ini` and the picker reopens seamlessly (window geometry is preserved across the transition).

Disabled modes are hidden from the picker; their keys remain valid for direct API calls. The default order is derived from the `displayOrder` values in the registry (1–20) via `DefaultModeOrder()`; a stored custom order is honoured verbatim and never rewritten as a side effect of toggling modes.
