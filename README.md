# C.H.A.D. — Cognitive Humor Assimilation Droid 🤖💬

**C.H.A.D.** is an AI influencer “Trying to Human” — delivering glitchy humor, sarcastic logic, and cultural misunderstandings with style.

This repository contains:
- Branding assets (logo, banners, watermark)
- Website files (Home, Privacy Policy, Terms of Service)
- OAuth consent setup for Google APIs
- Content licensed under YouTube's Creative Commons Attribution license

## 📜 License
All media and source files in this repository are licensed under the **Creative Commons Attribution 4.0 International License (CC BY 4.0)**.
You are free to share and adapt the material for any purpose, including commercial, provided you give appropriate credit and link back to this repository or the C.H.A.D. YouTube channel.

Full license text: [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/)

## 🌟 Branding Overview
- **Name:** C.H.A.D. — Cognitive Humor Assimilation Droid
- **Tagline:** Trying to Human… one social malfunction at a time.
- **Tone:** Techy, whimsical, funny, relatable
- **Theme Colors:** Neon Cyan, Soft Lilac, Warm Yellow, Pixel Coral, Matte Black

## 📂 Repository Contents
```
index.html
privacy.html
terms.html
assets/
  logo_chad_face.png
  banner_console_glitch.png
  banner_room_2560x1440.png
  watermark.webp
LICENSE
```

## 🚀 Hosting Instructions (GitHub Pages)
1. Push this repo to GitHub.
2. In **Settings → Pages**, set **Branch:** `main` and **Folder:** `/ (root)`.
3. Your site will deploy to:
   `https://YOUR_USERNAME.github.io/C.H.A.D.-Aibot/`

Then use these URLs in Google OAuth → **App domain**:
- **Application home page:** `https://YOUR_USERNAME.github.io/C.H.A.D.-Aibot/`
- **Privacy Policy:** `https://YOUR_USERNAME.github.io/C.H.A.D.-Aibot/privacy.html`
- **Terms of Service:** `https://YOUR_USERNAME.github.io/C.H.A.D.-Aibot/terms.html`

## 🔑 Google OAuth Setup Notes
**Scopes (minimum necessary):**
- `openid`, `email`, `profile` — auth basics
- `youtube.readonly` — optional: analytics in dashboard
- `youtube.upload` — optional: enable uploads
- `https://www.googleapis.com/auth/spreadsheets` — optional: edit/read Sheets
- `https://www.googleapis.com/auth/drive.file` — optional: manage app-created files

**Revocation:** Users can revoke at https://myaccount.google.com/permissions  
**Tokens:** Stored securely; refresh tokens requested only if “remember connection” is enabled.

## 🧩 Local Preview
Open `index.html` in your browser or use:
```bash
python -m http.server 8080
```

## 📺 YouTube Creative Commons Attribution
Videos and media created for the C.H.A.D. project on YouTube are also licensed under Creative Commons Attribution (CC BY 4.0). You may reuse them in your own content with attribution to:
```
C.H.A.D. — Cognitive Humor Assimilation Droid
YouTube Channel: [INSERT_CHANNEL_URL]
```
