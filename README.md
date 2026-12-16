# Safaet & Rinvi — Wedding Reception Invitation

Single-page digital invitation. No build step, no framework. Just static files.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole website (HTML + CSS + JS in one file) |
| `google-apps-script.gs` | Code to paste into Google Apps Script so the RSVP form saves into a Google Sheet |
| `music.mp3` | *(optional)* background music. If you don't add it, the music button hides itself automatically |

## The only thing you must edit

Open `index.html`, scroll to the bottom and find:

```js
const CONFIG = {
  SHEET_URL : "PASTE_YOUR_GOOGLE_SCRIPT_URL_HERE",
  ...
};
```

Replace the text between the quotes with your Google Apps Script **Web app URL**
(it looks like `https://script.google.com/macros/s/AKfy..../exec`).

Until you do, the form still works but nothing is saved.

## Deploy

1. Put these files in a GitHub repository.
2. Go to vercel.com → **Add New → Project** → import the repository.
3. Framework Preset = **Other**. Leave everything else empty. Click **Deploy**.

Every time you push a change to GitHub, Vercel updates the live site automatically.

## Where the text lives

All wording is plain text inside `index.html`. Search for the Bengali/English
line you want to change and type over it. Key places:

- Names → search `Safaet` and `Rinvi`
- Parents' names → search `জাহাঙ্গীর কবীর`
- Date / time / venue → search `২১ ডিসেম্বর`
- Countdown target → `EVENT_DATE` in CONFIG
- Phone number → search `01312721343`
