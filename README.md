# AveFold profile card

A responsive personal profile card with a light/dark theme switch and a downloadable contact card. Built with OpenAI Codex as the practical assignment for AveFold's Software Engineer role.

**Live:** https://divyanshupatel17.github.io/avefold-profile-card/ · **Built:** 19 December 2026

![Light theme](preview-light.png)
![Dark theme](preview-dark.png)

Theme switch (light wipes up, dark wipes down):

![Theme switch](theme-switch.gif)

## What it does

| Requirement | In this project |
|---|---|
| Name, role, three technical skills | Divyanshu Patel, Full-Stack & AI Software Engineer. React & Next.js, Node.js & TypeScript APIs, Python, each with one line of proof |
| Light/dark toggle | Follows the system setting, remembers the choice in localStorage, applied before first paint so nothing flashes. The switch is a directional reveal (View Transitions API): up from the bottom to light, down from the top to dark. Instant when the API is missing or reduced motion is on |
| Desktop and mobile | One fluid layout from 320px up. Wraps cleanly with enlarged text |
| One extra feature | Save contact builds a vCard 3.0 file in JavaScript and downloads it: name, title and two links, no phone or email |

## Design

A flat card like a printed business card, with a small folded corner as a nod to the company name. Warm paper in light mode, warm near-black in dark, one teal accent used only on the primary button and the focus ring. No gradients, glass or glow. Colour transitions only, 150 ms.

## How it was built

All of `index.html` was written and changed in OpenAI Codex, in one thread, in four rounds: a first build from a written spec, a redesign away from a generic template look, a polish round (theme reveal, icon animation, a visible "Saved" state, fold hover, copy fixes), and a QA pass.

The QA pass found one real bug: at 320px with text enlarged to 200%, the links widened the page to 367px. The header controls, links and name now wrap. Codex reported its final checks, run in Chromium: tab order, visible focus, minimum text contrast of 5.23:1 in light and 7.71:1 in dark, no horizontal overflow at 320px at normal or 200% text, and a vCard with CRLF line endings and the required VERSION, FN and N fields.

## Run it

Open `index.html` in a browser. It is a single file with no dependencies and no build step.
