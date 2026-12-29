# Shiksha Learning Toolkit 3.0

A free, open-source study toolkit for students and self-learners. Works offline after downloading. No accounts, tracking, or external API keys.

## Features
- Study plans with equal or earlier-topic-weighted time allocation
- Progress tracking and downloadable text plans
- Self-authored flashcards
- Offline, **rule-based** Python learning helper with four starter lessons (not generative AI)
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
