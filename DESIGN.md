# MORSEL Design System

## Direction

MORSEL treats a small learning session like noticing one clear point in a night sky. The interface pairs warm paper with a deep indigo focus space, then uses a signal-lime mark to show the next step. A four-point orbital diagram explains the lesson rhythm where it helps orient the learner.

The visual direction balances editorial warmth with clear, practical learning controls. Course color accents distinguish topics while shared typography, spacing, and progress patterns keep the experience cohesive.

## Tokens

| Role | Value |
| --- | --- |
| Ink | #1c2032 |
| Ink soft | #55596a |
| Warm paper | #f3f1eb |
| Surface | #fffefa |
| Observatory indigo | #1a1d30 |
| Signal lime | #d9ee72 |
| Human coral | #ee9b86 |
| Lilac | #c8b9e8 |
| Mint | #acd9c6 |
| Blue | #b8d7ed |
| Gold | #e9ce7f |
| Rose | #ebc2bc |
| Soft border | #e4e2dc |
| Card radius | 14px |
| Feature radius | 18px |

Night mode swaps the main paper and surface roles for #171a28 and #222538, with a dark sidebar and light text.

## Typography

- DM Sans carries interface text and controls.
- Newsreader adds warmth to lesson and editorial headings.
- Space Mono labels navigation context, progress, and measurements.
- Local fallbacks are system sans, Georgia, and monospace respectively.

## Components and behavior

- A fixed navigation rail frames the desktop learning space; mobile uses a five-item bottom bar.
- The Today view puts one lesson and the four-stop loop first, with daily intention and a focus timer beside it.
- Course tiles use a quiet tinted motif and concrete progress counts.
- Lesson steps share one clear progress bar and change one content area at a time.
- A single page entrance and small hover shifts provide motion; all motion respects system and in-app reduced-motion settings.
- Dialogs support search, preferences, local notes, reminders, and session planning.
- Visible focus rings, accessible labels, keyboard / search, semantic buttons, and native dialogs support keyboard use.

## Layout

- Main content is capped at 1480px.
- Desktop navigation rail: 248px (reduces to 218px at narrower desktop widths).
- Two-column daily and review layouts collapse below 1040px.
- Mobile navigation and single-column cards take over below 760px; a compact phone adjustment applies below 390px.
- The browser handles the responsive layout; no server rendering or device data collection is used.

