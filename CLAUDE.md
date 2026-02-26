# CLAUDE.md

## Project Overview

**Blog Reader** is a Chrome extension (Manifest V3) that converts selected text on web pages into speech using OpenAI's Text-to-Speech API (TTS-1 model, "Nova" voice). It provides playback controls (start, pause, stop) via a browser popup.

## Repository Structure

```
blog-reader-extension/
├── manifest.json      # Chrome extension config (Manifest V3)
├── background.js      # Service worker — API calls and audio processing
├── content.js         # Content script — text extraction and audio playback
├── popup.html         # Popup UI with inline CSS
├── popup.js           # Popup interaction logic
├── icons/             # Extension icons (16, 32, 48, 128 px)
├── README.md          # User-facing documentation
└── .gitignore         # Git ignore rules
```

## Architecture

The extension uses Chrome's three-part architecture with message passing:

- **Background script** (`background.js`): Service worker that calls OpenAI TTS API, converts audio blobs to base64 data URLs, and routes messages between components.
- **Content script** (`content.js`): Injected into all pages (`<all_urls>`). Extracts selected text via `window.getSelection()` and manages an `Audio` element for playback.
- **Popup** (`popup.html` + `popup.js`): Provides four buttons (Extract Text, Start Reading, Pause, Stop) with enable/disable state management.

### Message Flow

```
Popup → "extractText" → Content Script → "textExtracted" → Background
                                                              ↓
                                                        OpenAI TTS API
                                                              ↓
Background → "audioReady" → Popup (enables Start button)
Background → "playAudio" → Content Script (plays audio)
```

### Message Types

| Message              | From       | To         | Purpose                        |
|----------------------|------------|------------|--------------------------------|
| `extractText`        | Popup      | Content    | Request text extraction        |
| `textExtracted`      | Content    | Background | Send extracted text for TTS    |
| `noTextSelected`     | Content    | Popup      | Alert user no text is selected |
| `startReading`       | Popup      | Background | Trigger audio playback         |
| `pauseReading`       | Popup      | Background | Pause audio                    |
| `stopReading`        | Popup      | Background | Stop and reset audio           |
| `playAudio`          | Background | Content    | Send audio data for playback   |
| `audioReady`         | Background | Popup      | Signal TTS conversion complete |

## Tech Stack

- **Vanilla JavaScript** — no frameworks, no transpilation, no bundler
- **Chrome Extensions Manifest V3** — service workers, content scripts, runtime messaging
- **OpenAI TTS API** — `POST https://api.openai.com/v1/audio/speech`
- **HTML5 Audio API** — in-page audio playback via `Audio` element

## Development

### Prerequisites

- Chrome browser with Developer Mode enabled
- OpenAI API key

### Setup

1. Clone the repo
2. Set your API key in `background.js` (replace `"your_api_key_here"`)
3. Open `chrome://extensions/` → Enable Developer mode → Load unpacked → Select this directory

### No Build System

This project has **no package manager, build tools, or transpilation**. Files are loaded directly by Chrome. There is no `package.json`, no npm scripts, no test runner, no linter config.

### Testing

Testing is manual only. Load the extension in Chrome, select text on a page, and use the popup controls.

### Debug Mode

Each script has a `const DEBUG = true;` flag at the top. When enabled, messages and actions are logged to the console. Set to `false` to disable logging.

## Code Conventions

- **`const` for declarations** — use `const` by default, `let` only when reassignment is needed
- **Arrow functions** for callbacks and event listeners
- **Chrome messaging pattern** — `chrome.runtime.onMessage.addListener` with action-based dispatch (`if/else if` on `request.action`)
- **No modules** — all files are standalone scripts, no `import`/`export`
- **Inline styles** — CSS is embedded in `popup.html`, not in a separate file
- **Debug logging** — wrap console logs in `if (DEBUG)` checks
- **2-space indentation** in all files
- **Double quotes** for strings in JavaScript
- **No semicolons at end of arrow function assignments** but semicolons after statements (mixed — follow existing patterns in each file)

## Security Notes

- **Never commit real API keys.** The `background.js` file contains a placeholder (`"your_api_key_here"`). Real keys should be managed outside version control.
- The `.gitignore` excludes `.env` files for this purpose.
- The extension requests `activeTab` and `storage` permissions only.

## Common Tasks for AI Assistants

### Adding a new message type
1. Define the action string (e.g., `"newAction"`)
2. Add a handler in the appropriate `chrome.runtime.onMessage.addListener` callback in the receiving script
3. Send the message from the originating script using `chrome.runtime.sendMessage` or `chrome.tabs.sendMessage`

### Modifying the popup UI
1. Edit `popup.html` for layout/style changes (CSS is inline in `<style>`)
2. Edit `popup.js` for interaction logic
3. Button state management (enabled/disabled) is handled manually in `popup.js`

### Changing TTS settings
- Model and voice are configured in `background.js` inside the `generateSpeech` function's fetch body (`model: "tts-1"`, `voice: "nova"`)

### Adding new permissions
- Update `manifest.json` `permissions` array
- Reload the extension in `chrome://extensions/`
