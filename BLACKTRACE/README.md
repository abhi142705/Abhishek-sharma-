# BLACKTRACE

**Investigate. Understand. Verify. Protect.**

BLACKTRACE is a multilingual, browser-based awareness project for students and citizens. It brings together public corruption indicators, online-fraud awareness, RTI learning tools and interactive learning activities in one interface.

> A front-end educational project built with plain HTML, CSS and JavaScript. No framework or build step is required.

## Features

- **Corruption explorer:** country-level CPI 2025 scores and Indian state-level case data labelled as NCRB 2024 in the app data.
- **Scam Checker:** checks message text against known suspicious keywords and patterns. It is rule-based, not an AI service.
- **RTI learning and letter tools:** guidance and a letter-making experience to help users understand the RTI process.
- **Online safety tools:** password-strength guidance and fraud-awareness activities.
- **Interactive globe:** canvas-based globe visualisation.
- **Eight interface languages:** English, Hindi, Hinglish, Bengali, Marathi, Tamil, Telugu and Gujarati.
- **Browser storage:** selected user data is saved locally using localStorage.

## Tech stack

HTML5 · CSS3 · Vanilla JavaScript · HTML Canvas · localStorage

## Run locally

1. Download the complete BLACKTRACE source folder.
2. Keep the `js` folder alongside `index.html` and `style.css`.
3. Open `index.html` in a modern browser.

No package installation or build command is required.

## Project structure

```text
BLACKTRACE/
├── index.html
├── style.css
├── README.md
└── js/
    ├── app.js
    ├── corruption-data.js
    ├── globe-data.js
    └── translations.js
```

## Data notes

The included app data labels Transparency International's Corruption Perceptions Index 2025 and NCRB Crime in India 2024 as sources for displayed indicators. Consult the original publications before using figures in formal research. Population figures in the project are based on Census 2011.

## Limitations

- Front-end only: no backend, account system or database.
- Reports and saved items remain in the user's browser and are not submitted to an authority.
- The Scam Checker uses local keyword/rule matching; it does not verify links or provide an AI-based verdict.
- Translations should be reviewed by native speakers before public deployment.
- Public datasets may have different reporting periods and definitions and should not be treated as directly equivalent measures.

## Future scope

- PHP and MySQL backend with secure authentication.
- Admin dashboard and verified data-update workflow.
- Improved scam detection with carefully evaluated models and clear safety warnings.
- Accessibility and native-speaker translation review.

## Author

**Abhishek Sharma** — BCA student
