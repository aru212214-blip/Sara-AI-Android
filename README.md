# Sara AI Android starter

Android Kotlin app + FastAPI backend + Supabase schema.

## Features
- Tap Start listening; grant microphone permission.
- Android SpeechRecognizer listens for “Sara”, then accepts one command.
- Opens installed YouTube, WhatsApp, Chrome, Camera, and Calculator apps where package names match.
- Sends other speech to FastAPI and speaks the response using Android Hindi TTS.
- Foreground microphone service notification while listening.

## Limitations
Android SpeechRecognizer is not a dedicated always-on wake-word engine. Device/OEM battery rules and Android background-microphone restrictions can interrupt long sessions; one-hour uninterrupted listening is not guaranteed. For robust low-power wake-word detection, add a licensed wake-word SDK and a custom Sara model. That model and access key are not included. This is a starter, not a production-secure multi-user release.

## Build
Open `android/` in Android Studio, install SDK 35, sync Gradle, set `BACKEND_URL` in `android/app/build.gradle.kts`, then build APK. Start listening from the app and grant microphone permission.

## Backend
`cd backend && pip install -r requirements.txt`; copy `.env.example` to `.env`, fill server-side keys, then run `uvicorn app.main:app --host 0.0.0.0 --port 8000`.

Run `database/schema.sql` in Supabase SQL Editor. Never put OpenAI or Supabase service-role keys in Android or GitHub. Add real authentication before public deployment.
