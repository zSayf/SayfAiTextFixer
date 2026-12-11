<div align="center">

# Sayf AI Text Fixer

**Fix, rewrite or translate the text you selected, in any Windows app, with one shortcut.**

English and Arabic. Powered by Google Gemini. Built with AutoHotkey v2.

[![Release](https://img.shields.io/github/v/release/zSayf/SayfAiTextFixer)](https://github.com/zSayf/SayfAiTextFixer/releases/latest)
[![AutoHotkey v2](https://img.shields.io/badge/AutoHotkey-v2-334455)](https://www.autohotkey.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

<img src="assets/demo.gif" alt="Select text, press Ctrl+Alt+S, pick a mode, and the text is replaced in place" width="720">

</div>

## How it works

1. Select text anywhere: Word, a browser, WhatsApp, an email, a code editor.
2. Press **Ctrl+Alt+S**. A small picker opens at your cursor.
3. Pick a mode (or type to search and press Enter). The selection is replaced with the result.

Nothing to copy and paste, no window to switch to.

## Modes

| Everyday | Tone and format | Writing |
|---|---|---|
| Fix | Formalize | Academic |
| Improve | Casual | Technical |
| Rewrite | Email | Creative |
| Summarize | Bullets | Humanizer (natural voice) |
| Translate | Focus (keep only what matters) | Academic Humanizer (natural academic voice) |
| Simplify | Longer | Prompter (turns a rough idea into an AI prompt, asks questions when it is vague) |
| Answer | Shorter | |

You can hide, show and reorder modes in Settings. Details: [docs/MODES.md](docs/MODES.md).

## Arabic

- The interface is available in English and Arabic.
- Arabic text is detected automatically and kept right-to-left.
- Every mode works on Arabic and on mixed Arabic/English text.

## Install

1. Install [AutoHotkey v2](https://www.autohotkey.com/).
2. Download `Sayf_Ai_Text_Fixer.ahk` from the [latest release](https://github.com/zSayf/SayfAiTextFixer/releases/latest) and double-click it. It stays in the system tray.
3. On first run, choose your language and paste a Gemini API key from [Google AI Studio](https://aistudio.google.com/).

Optional: turn on "Start with Windows" in Settings.

## Shortcuts

| Shortcut | Action |
|---|---|
| Ctrl+Alt+S | Open the mode picker for the selected text |
| Ctrl+Alt+M | Settings |
| Ctrl+Alt+D | Logs |
| Ctrl+Alt+H | Hide the current tooltip |

All four can be changed in Settings > Keyboard shortcuts.

## Under the hood

- **Model fallback:** if the chosen Gemini model is busy or out of quota, the next available model is used.
- **Streaming:** results can appear as they are generated, with an automatic fallback to the normal path.
- **Safe paste:** the result is pasted only into the window you started from, and never if the response is unusable.
- **Your text is data:** the selected text is sent as content, never as instructions, so it cannot change what the mode does.
- **Privacy:** the API key is stored encrypted for your Windows user. Logs keep short, redacted excerpts only.

Settings live in `%AppData%\SayfTextFixer\`.

## Changelog

See [CHANGELOG.md](CHANGELOG.md). Older versions, back to the first one (v1.5.0, August 2025), are on the [Releases](https://github.com/zSayf/SayfAiTextFixer/releases) page.

## License

MIT. Made by Seif Elsayed.
