# Shiksha Learning Toolkit 3.0

A free, open-source study toolkit for students and self-learners. Works offline after downloading. No accounts, tracking, or external API keys.

## Features
- Study plans with equal or earlier-topic-weighted time allocation
- Progress tracking and downloadable text plans
- Self-authored flashcards
- Offline, **rule-based** Python learning helper with ten starter lessons across programming, mathematics, science, English, history, geography, and biology (not generative AI)
- English, Hindi and Kannada interface labels (learning content remains English)
- Browser-local data storage and responsive layout

## Run
Open `index.html` in a modern browser. For development, use VS Code Live Server or `python -m http.server 8000` in the project folder, then visit `http://localhost:8000`.

## Publish with GitHub Pages
Upload all project files to your GitHub repository's root, including `app.js`. In **Settings > Pages**, deploy from branch `main`, folder `/(root)`.

## Test
Open `tests.html` in a browser to run basic time-allocation tests.

## Privacy and limitations
Study data stays in browser localStorage. Clearing site data removes it. This project does **not** currently call a language model, provide personalized AI answers, or have verified user adoption. Translations are a starter set and welcome community review.

## Contribute
See [CONTRIBUTING.md](CONTRIBUTING.md) and [good-first-issues.md](good-first-issues.md). Please don't claim users, download figures or contributions without evidence.

## License
MIT, see `LICENSE`.

## Credits
Created with assistance from Microsoft Copilot.

## School topics and teacher demo
- Class 1–12 selector with seven subjects and illustrative topic lists. These are **not** an official NCERT/CBSE/state-board curriculum and are not grade-validated.
- Sample fictional teacher profiles, one per subject, with a local-only request preview. **No real teachers, booking, messaging, or professional advice service is provided.**
- To expand curriculum accurately, contributors should use permitted educational resources, verify grade appropriateness, and cite sources.
- Upload `curriculum.js` alongside `index.html` and `app.js`; the class selector and teacher demo depend on it.

## Teacher contact demo and verification
Each fictional teacher card shows a non-working sample email at `example.com`, a deliberately invalid placeholder phone number (`+91 00000 00000`), and **NOT VERIFIED** status. Do not use these details to contact anyone. Real verification requires teacher consent, identity/qualification review, and an appropriate secure contact workflow before any verified badge or real contact details can be published.
