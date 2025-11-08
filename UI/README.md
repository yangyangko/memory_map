# UI (Memory Map)

This folder contains a minimal Vite + React app demonstrating a Google Maps integration.

Quickstart

1. Copy `.env.example` to `.env` inside this folder and set your API key:

   VITE_GOOGLE_MAPS_API_KEY=YOUR_REAL_KEY

2. From the `UI` folder, install dependencies:

   npm install

3. Run the dev server:

   npm run dev

4. Open the URL printed by Vite (usually http://localhost:5173)

Notes

- The app reads the API key from `import.meta.env.VITE_GOOGLE_MAPS_API_KEY`.
- Do not commit your real API key into source control.

If you want TypeScript support, sample markers, or additional controls, tell me which feature to add next.
