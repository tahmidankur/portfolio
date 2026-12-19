# Portfolio

My personal portfolio site, live at [tahmidankur.dev](https://www.tahmidankur.dev). It's plain HTML, CSS and JavaScript with no framework and no build step, deployed on Vercel.

## Projects on the site

| Project | What it is | Links |
|---|---|---|
| SpoofCheck BC | Checks B.C. public bodies' email spoofing protection (SPF, DKIM, DMARC) | [code](https://github.com/tahmidankur/spoofcheck-bc) · [live](https://spoofcheck-bc.vercel.app) |
| Mini SIEM | Log-based intrusion detection tool (Python, SQLite, Streamlit) | [code](https://github.com/tahmidankur/mini-siem) · [live](https://mini-siem-xup9tgpprnay5uk8fs8kof.streamlit.app) |
| B.C. Dangerous Goods Incidents | Python, DuckDB and React pipeline for B.C. dangerous goods incident reports, shown on synthetic data | [code](https://github.com/tahmidankur/bc-dg-incidents) · [live](https://bc-dg-incidents-demo.vercel.app) |
| ZoroFit | Food and workout logger with a chat assistant (FastAPI, React, PWA) | [code](https://github.com/tahmidankur/zorofit) |
| Divine Mood | Matches your mood to Quran and Bible verses | [code](https://github.com/tahmidankur/DivineMood) · [live](https://divine-mood.vercel.app) |
| Far Care | One-tap "I'm okay" check-ins for family abroad | [code](https://github.com/tahmidankur/FarCare) · [live](https://far-care.vercel.app) |
| StudyForge | Study planner with tasks, a Pomodoro timer and progress tracking | [code](https://github.com/tahmidankur/StudyForge) · [live](https://study-forge-ecru.vercel.app) |
| Fair Share | Android app for splitting chores and expenses with roommates | [code](https://github.com/tahmidankur/Fair-Share-Android) |
| Campus Event Booking System | Team course project: event booking site with student and admin sides (PHP, MySQL) | [code](https://github.com/tahmidankur/campus-event-booking-system) |
| World Cup 2026 Analysis | pandas, SQLite and SQL analysis of real 2026 World Cup player and match data | [code](https://github.com/tahmidankur/fifa-wc2026-analysis) · [live](https://tahmidankur.github.io/fifa-wc2026-analysis/) |

The home page shows the first four. `projects.html` shows all of them.

## Files

- `index.html` - home page (about, featured projects, skills, timeline, contact)
- `projects.html` - full project list
- `style.css` - all styles
- `script.js` - navbar state, mobile menu, scroll reveal
- `images/` - profile photo

## Adding a project

Copy one of the `<article class="project-card">` blocks in `index.html` (and `projects.html` if it should be on both pages) and change the text and links. The grid has two columns, so every card takes half the row on desktop.

## Running locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server
```

Every push to `main` redeploys the site on Vercel.
