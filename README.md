# Loop: smart email reply assistant

Loop drafts email replies with Google Gemini. Paste a message into the web app, or use the browser extension inside Gmail, pick a tone, and get a reply ready to edit and send.

## Features

- Replies in a professional, casual or friendly tone
- React web app with light and dark themes
- Gmail extensions for Chrome and Firefox
- One Spring Boot API behind every client

## Architecture

```mermaid
flowchart LR
  Web[React web app] --> API[Spring Boot API]
  Chrome[Chrome extension] --> API
  Firefox[Firefox extension] --> API
  API --> Gemini[Google Gemini]
```

| Part | Folder | Stack |
|---|---|---|
| API | `src/` | Java 17, Spring Boot 3.5, WebClient |
| Web app | `loop-frontend/` | React 19, Vite |
| Chrome extension | `email-writer-ext/` | Manifest V3 |
| Firefox extension | `email-writer-ext-firefox/` | Manifest V2 |

## Quick start

You need Java 17 or newer, Node.js 20.19 or newer, and a [Gemini API key](https://ai.google.dev/).

**1. Start the API** from the repository root. The key is appended to `GEMINI_URL`, so the URL ends in `?key=`.

```sh
export GEMINI_URL="https://generativelanguage.googleapis.com/v1beta/models/<model>:generateContent?key="
export GEMINI_KEY="<your key>"
./mvnw spring-boot:run          # http://localhost:8080
```

On Windows PowerShell, set the variables with `$env:GEMINI_URL = "..."` and run `.\mvnw.cmd spring-boot:run`.

**2. Start the web app**

```sh
cd loop-frontend
npm install
npm run dev                     # http://localhost:5173
```

**3. Add the Gmail extension**

- **Chrome:** open `chrome://extensions`, turn on Developer mode, choose **Load unpacked** and select `email-writer-ext`.
- **Firefox:** open `about:debugging#/runtime/this-firefox`, choose **Load Temporary Add-on** and select `email-writer-ext-firefox/manifest.json`.

Both extensions talk to the API at `http://localhost:8080`.

## API

`POST /api/email/generate` returns the reply as plain text.

```json
{
  "emailContent": "Hi, could we move Thursday's meeting to 3 pm?",
  "tone": "professional"
}
```

`tone` is optional.

## Authors

[@ZinniOggy](https://github.com/ZinniOggy) and [@sheikh2583](https://github.com/sheikh2583), for a Visual Programming Lab project.

## Licence

MIT
