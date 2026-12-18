# My World — personal interest library

## Included
- Phone-friendly, installable web app (PWA).
- Starter entries based on topics already discussed.
- Categories: Games, Watch, Read, Interests and Projects.
- Search, filters, status, descriptions, details and optional links.
- Add/edit/delete entries.
- JSON backup and import.
- **ChatGPT update** button: paste structured update JSON to add new interests or update existing entries by name.
- Browser-local storage and offline caching after first load.

## Honest sync limitations
This app does not have access to ChatGPT's other conversations and cannot receive automatic updates from every chat. The ChatGPT update button is a practical bridge: ask ChatGPT for a My World update in the specified JSON format, copy it, then paste it into that button. The data remains in this browser unless backed up. Cross-device cloud sync would require connecting a database account (for example Supabase) and configuring its project URL and public anon key.

## Publish free with GitHub Pages
1. Sign in to GitHub and create a **public** repository named `my-world`.
2. Upload `index.html`, `manifest.webmanifest`, `sw.js`, and `icon.svg` from this folder to the repository root.
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main`, folder `/ (root)`, then Save.
6. Wait for GitHub Pages to show the published HTTPS address.
7. Open that address in Chrome on your Pixel.
8. Tap Chrome's `⋮` menu → **Add to Home screen** (or **Install app**).

## Important privacy note
A public GitHub Pages repository makes the website files public. The entries are stored in local browser storage, not in the repository, so your personal library data is not published by this starter app. Do not put passwords, API keys or sensitive information in entries.

## Updating from ChatGPT
Ask ChatGPT: "Give me a My World update JSON for the new things we've discussed." It should return:
```json
{"entries":[{"name":"Title","category":"Games","description":"Short useful summary","status":"Interested","details":"Platform, order, runtime, pages or progress","link":""}]}
```
Copy the JSON only, open My World → ChatGPT update, paste, and apply. Existing entries with the same name are updated rather than duplicated.
