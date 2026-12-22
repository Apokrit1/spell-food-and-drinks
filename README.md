# Word Kitchen – Spell Food and Drinks

Classroom spelling practice for English food and drink vocabulary. Select a pictured word, type it with the on-screen keyboard or a physical keyboard, correct mistakes with Delete, and move on with Next. Correct spellings earn a star and automatically advance. All 26 original items, categories, emojis, visual design and controls are retained.

Original publicly shared Gemini Canvas: https://gemini.google.com/share/b2e2d083a0b3
Original code: `src/OriginalGemini.jsx` (unaltered); adapted app: `src/App.jsx`.

This version uses React, Vite, Tailwind and bundled Fredoka One/Quicksand fonts. No external AI API or sign-in required. The original does not have audio. It also improves keyboard accessibility and guards stale auto-advance timers.

Build: `npm ci && npm run build`. Vite emits a subpath-safe deployment in `dist/`. Publish the contents of that folder to GitHub Pages; the root deployment includes the source ZIP for reproducibility.
