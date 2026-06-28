# Cambridge AS Tutor 🎓

An AI-powered revision tool for Cambridge AS Level built as a single HTML file.

**Live app:** [your-username.github.io/cambridge-tutor](https://github.com)

## Subjects

| Subject | Code |
|---|---|
| Physics | 9702 |
| Pure Mathematics 1 & Statistics 1 | 9709 |
| Chemistry | 9701 |
| Biology | 9700 |
| ICT | 9626 |

## Features

- **AI Tutor** — streaming responses powered by Claude Sonnet, with subject-specific analogies and Cambridge syllabus boundaries enforced
- **Practice Papers** — adaptive difficulty that focuses on your weak topics
- **Flashcards** — spaced repetition (SM-2 algorithm) so you review what you need most
- **My Notes** — upload your own notes (text, PDF, photo, PowerPoint) and the AI summarises them, generates questions, or creates flashcards from them
- **Progress Tracking** — per-topic performance, weak topic detection, study timer
- **Daily Streak** — keeps you consistent
- **200+ questions** from real Cambridge past papers across all subjects

## How to use

1. Open the app at the link above
2. Enter your [Anthropic API key](https://console.anthropic.com) when prompted (stored only in your browser)
3. Select a subject and start revising

The API key is only used to call Anthropic's API directly from your browser. It is never stored on any server.

## Running locally

```bash
# Option 1: Python server (any browser)
python -m http.server 8000
# then open http://localhost:8000/index.html

# Option 2: Just open index.html in Chrome
```

## Built by

Priyen Gopal Halai — Cambridge AS Level student (Physics 9702, Maths 9709, ICT 9626)

Built with: HTML · CSS · JavaScript · Anthropic Claude API · KaTeX · PDF.js · JSZip
