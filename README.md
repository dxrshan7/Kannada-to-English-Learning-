# Sasta English — Kannada to English

A responsive, beginner-friendly English learning website for Kannada speakers.

## Included features
- Seven daily beginner lessons with English words, Kannada meanings and example sentences
- Browser text-to-speech pronunciation (English - India)
- Speaking practice using browser speech recognition where supported
- Real-life conversation practice
- Three simple grammar lessons
- Five-question quiz with feedback and score
- Local progress: completed lessons, quiz score, practice minutes, streak and learner name
- Responsive layout for desktop and mobile

## Run it
Open `index.html` in a modern browser. Text-to-speech works in most modern browsers. Microphone speaking practice generally requires Chrome/Edge and a secure HTTPS site (or localhost), plus microphone permission.

## Publish free using GitHub Pages
1. Sign in to GitHub and create a **Public** repository, for example `sasta-english`.
2. Upload `index.html`, `style.css`, `script.js`, and `README.md` to the repository's main/root folder.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then click **Save**.
6. Wait for deployment. Your site address will look like `https://YOUR-USERNAME.github.io/sasta-english/`.

## Important notes
- This is a static website; no server or paid API is required for the included features.
- Learner progress is saved in that visitor's browser using localStorage. It is not shared between friends or devices.
- Speaking feedback is a basic transcript/word-match aid, not an AI pronunciation assessment. A real AI tutor with personalised corrections requires a secure backend and an AI speech service/API; never put a private API key in public JavaScript.
- Google Fonts are loaded online. The site remains usable if they fail to load.
