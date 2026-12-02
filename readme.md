# PrecisionResearcher — Personal Research App

**AI-Powered Intelligence Briefing Engine**

PrecisionResearcher is a single-file, client-side research assistant built with HTML, CSS, JavaScript, and the Google Gemini API. Enter any research topic (with optional reference context or notes), and the app synthesizes a structured intelligence briefing with a confidence score, key analytical insights, opportunities, risks, and actionable recommendations.

## Features

- **Structured Research Briefings**: Uses `gemini-3.5-flash-lite` with JSON `responseSchema` to generate an Executive Intelligence Abstract, Confidence Score (0–100), Key Analytical Insights, Exploration Opportunities, Mitigation Risks & Vulnerabilities, and Definitive Recommendations.
- **Ambiguity Safeguard**: Automatically detects overly broad or vague queries and prompts the user with clarifying questions instead of generating generic filler.
- **Supplementary Context Support**: Accepts pasted articles, notes, or background data alongside your topic to ground the briefing in your own material.
- **Local Briefing Archive**: Automatically saves generated briefings in browser `localStorage` so you can revisit past research sessions.
- **Export Options**: Export any briefing as Markdown (`.md`) or print/save it as a PDF directly from the browser.
- **Client-Side Security**: Runs 100% locally in your browser with XSS-safe HTML escaping and no hardcoded API keys.

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Frontend | HTML5, CSS3, Vanilla JavaScript (ES6+) |
| AI Engine | Google Gemini API (`gemini-3.5-flash-lite`) with Structured JSON Output |
| Storage | Browser `localStorage` (API key cache & research history) |
| Export | Client-side Markdown download & browser PDF print |

## Getting Started

1. Download or clone this repository.
2. Open `index.html` in any modern web browser (no build tools or server needed).
3. Get a free API key from Google AI Studio and paste it into the **Gemini API Key** field.
4. Enter a specific research topic (and optional source context) and click **Generate**.

## Security Note

Your Gemini API key is stored only in your own browser's `localStorage` and sent directly to the Google Gemini API from your browser. No API keys or user data are stored in this repository.

## Author

**Pushpendra Singh**
- GitHub: [github.com/LearnerPrince](https://github.com/LearnerPrince)
- Portfolio: [sites.google.com/view/pushpendra-singh12](https://www.google.com/search?q=https://sites.google.com/view/pushpendra-singh12)