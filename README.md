# CalmCampus: AI Stress Check-in & Mindfulness Coach

**SDG 3: Good Health & Well-being** | Course: GE-FEL-AIS

CalmCampus helps university students (built for USC, Cebu) do a quick daily stress check-in and get a short guided mindfulness routine, powered by Google AI Studio (Gemini API). It is a wellness tool only. It does not diagnose or replace professional care.

**Live demo:** https://calmcampus-va5d.onrender.com
**Video walkthrough:** _add link_

## Features

- Daily check-in form: mood, stress level (1-10), hours of sleep, and an optional note
- Structured Gemini response (JSON schema): stress level, summary, mindfulness routine with steps, self-care tips, referral message
- Streaming response with a loading state
- Safety: System Instructions (no diagnosis, no medication advice, off-topic refusal, prompt-injection resistance), plus a fixed crisis panel with hotlines that appears before any AI call when crisis language is detected
- Input validation, backup-model retry, and clear error messages
- API key kept on the server (environment variable), never sent to the browser

## How it works

Browser (HTML + Tailwind) -> Express server (`server.js`) -> Gemini API via `@google/genai` -> streamed JSON back to the browser as Server-Sent Events.

| File | Purpose |
|---|---|
| `server.js` | Express API, validation, crisis pre-check, streaming, error handling |
| `config.js` | System Instructions, JSON schema, generation parameters, safety settings, crisis resources |
| `public/index.html` | User interface |
| `.env.example` | Template for environment variables |

## Run locally

1. Install Node.js 18 or newer.
2. Get an API key at https://aistudio.google.com/apikey
3. In the project folder:

```
npm install
cp .env.example .env     # then edit .env and paste your key
npm start
```

4. Open http://localhost:3000

Environment variables: `GEMINI_API_KEY` (required), `GEMINI_MODEL` (optional, defaults to `gemini-3.8-flash`), `PORT` (optional).

## Deployment

Deployed on Render as a Node web service (build command `npm install`, start command `npm start`) with `GEMINI_API_KEY` and `GEMINI_MODEL` set as environment variables. The `.env` file is listed in `.gitignore` and is never committed.

## Disclaimer

CalmCampus is not a therapist, doctor, or crisis service. If you or someone you know is in danger, contact local emergency services or a crisis hotline.
