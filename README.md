# MORSEL

### Five minutes. One good thing.

MORSEL is a calm microlearning experience for curious people with a few minutes to spare. Each short lesson focuses on one useful idea, connects it to a real example, then gives you a moment to recall it and choose a small next step.

**Live site:** [morsel-microlearning.vercel.app](https://morsel-microlearning.vercel.app)

## What you can do

- Pick up a short lesson across memory, focus, writing, science, design, habits, and everyday life.
- Learn through a clear idea, a grounded example, an active-recall prompt, and a gentle follow-up.
- Save courses and personal notes for another visit.
- Sketch a small learning session, set a daily goal, or start a focus sprint.
- Review local progress in a responsive interface with light and dark themes.

## A few details

MORSEL is a front-end prototype built with plain HTML, CSS, and JavaScript. It needs no build step, account, or server-side service to run. Saved notes, preferences, and progress stay in the browser's local storage on that device; they do not sync to an account or another device.

The included lessons and example progress are starter sample content. The project makes no claim of measured learning outcomes.

## Run it locally

Clone the repository, then serve the project folder with any static web server. For example, with Python installed:

```bash
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser. You can also open `index.html` directly.

## Deploy on Vercel

Import the repository in Vercel and keep the project settings on the defaults for a static site. There is no build command or output directory to configure; the site is served from the repository root. After the first deployment, replace the live-preview line above with the production URL.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | App shell, navigation, dialogs, and document metadata |
| `styles.css` | Responsive layout, themes, and visual styles |
| `app.js` | Screens, lesson flows, preferences, and local progress |
| `lesson-bank.js` | Starter review prompts |
| `PRODUCT.md` | Product scope, capabilities, and prototype constraints |
| `DESIGN.md` | Visual direction, palette, typography, and layout notes |

## Stack

HTML · CSS · JavaScript · browser local storage · Vercel static hosting

---

Designed as a thoughtful front-end prototype for small, satisfying learning sessions.

