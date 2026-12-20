# Character Messenger

A local-first character chat PWA built with React, Vite, TypeScript, Dexie and a Netlify Function.

## Deploy
- Build command: `npm run build`
- Publish directory: `dist`
- Set `OPENAI_API_KEY` in Netlify site environment variables. Never put the API key in frontend files or GitHub.
- Optional `OPENAI_MODEL`; default is `gpt-4.1-mini`.

## Local data
Characters, chats, messages and settings are stored in this browser's IndexedDB. The app requests persistent browser storage when supported, but browsers can still remove site data. Use Settings → Data and privacy → Export JSON regularly. Import JSON restores a backup on the current browser.

## Included character profiles
Adds the requested 11 Uma Musume characters without overwriting existing characters or user-created profiles. Group conversations can receive replies from multiple selected members in sequence. Conversation context and a compact memory summary are retained locally per chat.

## Important
This app does not have cross-device account sync. The OpenAI API key must be configured in Netlify environment variables by the account owner/guardian. The app cannot work with AI until that server-side variable is configured.
