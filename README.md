# J.A.R.V.I.S. — Gemini-Powered Voice AI Assistant

An interactive, Iron Man-inspired 3D voice assistant running in the browser, refactored from its original Claude/Anthropic architecture to use the **Google Gemini API (`@google/genai`)** as its core brain.

## Features
- **Gemini AI Brain:** Streams low-latency conversational responses using the `@google/genai` SDK (supports Gemini Flash and Gemma models).
- **Interactive 3D HUD:** Real-time animated reactor core, particle field, and orbiting elements built with React, TypeScript, and Vite.
- **Voice Recognition & Speech:** Hands-free wake word ("Hey Jarvis") and push-to-talk (`Space`), supporting both ElevenLabs premium voice and built-in browser speech fallback.
- **Hand Gesture Controls:** Built-in webcam hand tracking (`G` to toggle) for touchless interaction.
- **Barge-In Support:** Interrupt J.A.R.V.I.S. mid-sentence to immediately stop generation and start a new query.
- **Windows Auto-Start Ready:** Can be launched as a standalone desktop app window on Windows startup.

## Tech Stack
- **Frontend:** React, TypeScript, Vite, CSS
- **AI Engine:** Google GenAI SDK (`@google/genai`)
- **Voice & Audio:** Web Speech API / ElevenLabs API, VAD (Voice Activity Detection)
- **Backend / Bridge:** Node.js

## Quick Start
1. Clone the repository and install dependencies:
   ```bash
   npm install
   Create a .env.local file in the project root:

Code snippet
VITE_GEMINI_API_KEY=your_gemini_api_key
VITE_ANTHROPIC_API_KEY=your_gemini_api_key
# Optional: add for ElevenLabs voice
# ELEVENLABS_API_KEY=your_elevenlabs_api_key
Start the application:

Bash
npm start
Open the localhost URL printed in your terminal in Chrome or Edge, click INITIALISE, and say "Hey Jarvis".


*(Before pushing to GitHub, make sure you remove any hardcoded API key from `src/lib/an
