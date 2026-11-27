# CalmCampus (SDG 3: Good Health & Well-being)

AI stress check-in and mindfulness coach for university students, powered by Google AI Studio (Gemini API).
A wellness tool only. It does not diagnose or replace professional care.

## Run locally
1. Install Node.js 18+.
2. Get an API key at https://aistudio.google.com/apikey
3. In this folder:
   ```
   npm install
   cp .env.example .env      # then edit .env and paste your key
   npm start
   ```
4. Open http://localhost:3000

If you get a "model unavailable" error, set `GEMINI_MODEL` in `.env` to a model ID shown in AI Studio.

## Push to GitHub
```
git init
git add .
git commit -m "CalmCampus"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/calmcampus.git
git push -u origin main
```
`.env` is in `.gitignore`, so your key is not uploaded. Never commit it.

## Deploy
This app has a Node backend (to keep the API key private), so use a host that runs Node, e.g. Render or Railway:
build command `npm install`, start command `npm start`, and add `GEMINI_API_KEY` (and optionally `GEMINI_MODEL`) as environment variables in the host's dashboard.

## Before submitting
- Verify the hotline numbers and add the USC guidance contact in `config.js` (`CRISIS_RESOURCES`).
