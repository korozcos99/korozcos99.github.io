# Katia's portfolio website — read this first

Last updated: December 16, 2026 (handoff from Claude chat to Claude Code).

## Who I'm working with

Katia — lawyer, entrepreneur (started Pozolazo) and product manager; Master of Product Design & Development Management at Northwestern. She is **learning to code**: explain each step in plain English, keep comments in the code, and tell her before anything she has to do herself (sign-ins, approvals). She writes in English and Spanish; site copy is 100% English.

## Where everything lives

| What | Where |
| --- | --- |
| Code (GitHub repo, public) | https://github.com/korozcos99/portfolio (branch `main`; renamed from `korozcos99.github.io` on Dec 17, 2026) |
| Old live site | https://korozcos99.github.io — GitHub Pages turned off Dec 17, 2026 (a repo named `<user>.github.io` can't turn Pages off, hence the rename) |
| New hosting (live since Dec 16, 2026) | Firebase project **"katia"**, project ID `katia-18298`, site https://katia-18298.web.app. Every push to `main` deploys via `.github/workflows/firebase-hosting-merge.yml`. This Mac's Firebase CLI default account is not Katia's: always add `--account` with Katia's Google account (see `firebase login:list`) to firebase commands for this site. |
| Brand guidelines (colors, fonts, voice, alternatives) | https://claude.ai/artifact/SqCjVRW9DozsUeU55patfr |
| Feedback doc (Katia writes changes, then says "my feedback is ready") | https://claude.ai/artifact/XEFhgnaR5RK57HLPzQJMmf |
| About section copy doc | https://claude.ai/artifact/7jL4jTLF8xiNYbpiFaGjSF |
| Reference site (structure only, NOT the look) | https://svivas.web.app/ (Santiago's portfolio) |

These claude.ai links open in Katia's browser; Claude Code can't read them. Ask her to paste content when needed. The final About copy is copied below.

## This folder

This folder (`~/Code/portfolio`) is the Git checkout of the GitHub repo (remote `origin` = https://github.com/korozcos99/portfolio.git). CLAUDE.md and `brand/` are in the repo but hidden from the live site by the `ignore` list in `firebase.json`.

## Done: hosting moved to Firebase (code stays on GitHub)

Goal: every push to `main` on GitHub deploys the site to Firebase Hosting automatically (official "Deploy to Firebase Hosting" GitHub Action, FirebaseExtended/action-hosting-deploy).

1. Check Node.js: `node -v` (install if missing).
2. Install the Firebase CLI: `npm install -g firebase-tools`. Then `firebase login` — **Katia signs in herself in the browser window.**
3. Get the repo into this folder (see above).
4. `firebase init hosting` → use existing project "katia"; public directory = `.` (the site's files are at the repo root: `index.html`, `style.css`) or move them into a `public/` folder — explain the choice to Katia; NOT a single-page app; don't overwrite `index.html`.
5. `firebase init hosting:github` → connects the repo; **Katia approves GitHub in the browser.** It creates the service-account secret in GitHub and the workflow files in `.github/workflows/`. Never copy keys or secrets by hand.
6. Commit and push. Watch the Action run in the GitHub "Actions" tab, then open the `*.web.app` address and check the site.
7. ✅ Done Dec 17, 2026: repo renamed to `portfolio`, GitHub Pages turned off. Katia chose to keep the "Firebase CLI" OAuth app authorized in GitHub (Dec 17, 2026) so new projects connect faster.

## Brand guidelines — follow them every time

The full brand guidelines are in the `brand/` folder:
- `brand/brand-guidelines.md` — colors and where each one goes, typography, shapes and buttons, layout, voice and writing, words to avoid, the "AI look" to avoid, site structure.
- `brand/tokens.json` — every color, type style, spacing, radius and shadow value, with a usage note for each.
- `brand/alternatives.md` — palettes we explored and set aside (do NOT use unless Katia asks to switch).

Rules:
1. Read `brand/brand-guidelines.md` and `brand/tokens.json` before writing or changing any design, CSS or copy.
2. Use only the exact values from `brand/tokens.json` (as CSS variables). Never invent a new color, font, size or shadow.
3. After every change, review it against the guidelines before telling Katia it's done: grounds per section, text colors allowed on each ground, contrast, fonts and sizes, buttons, the stamp shadow, spacing, voice and the words to avoid. List anything that doesn't match and fix it.
4. If something Katia asks for goes against the guidelines, say so plainly and ask before doing it.
5. If a design decision changes, update the guidelines file here too, so it stays the single source of truth. (The original also lives in Claude as an artifact: https://claude.ai/artifact/SqCjVRW9DozsUeU55patfr — tell Katia when the two differ.)

## How we work

- Katia reviews the live site and writes changes in the feedback doc. When she says it's ready, apply ALL changes in one go, publish, and tell her what changed.
- She worries about the site looking "AI-made": avoid default fonts, gradients, emoji, generic card grids, buzzwords (passionate, leverage, seamless…), and Santiago's words (e.g. "whole-brain").
- Ask before anything hard to undo (deleting files, renaming the repo, turning off Pages).

## Design decisions — quick summary (full details in brand/)

- **Grounds:** cacao #261A15 (dark) for Hero, Projects, Contact, footer; masa #F6EEDF (cream) for About, Experience; masa-deep #EEDFC6 for Skills. A papel picado scalloped edge marks each change of ground.
- **Accents on cacao:** pitaya-bright #E8558F (star), ladrillo-bright #E0704E (primary buttons, cacao text), nopal-bright #9CC27E, cempasúchil #E9A23B (spark only). Text crema #F3E6D3 / crema-soft #CDBBA7.
- **Accents on masa:** ladrillo #B4462B (main), nopal #3D6B35, pitaya #D63A7A (big only), text barro #2E1B12 / barro-soft #6E5547.
- **Fonts:** Corben Bold 700 for every title and the "KATIA" wordmark (only Corben; no pink dot — Dec 17, 2026); no tilted/sticker text, captions are plain text, Figtree for text, DM Mono uppercase for labels and buttons. Rejected: Caprasimo, Gloock, Calistoga, Fraunces.
- **Saved alternative palette:** Nopal night #1E3A2C + terracota #E88A5E.
- **No drawings for launch:** flat color shapes (discs, pills, blocks). Illustrations may come later.
- **Stamp effect:** buttons and cards lift 2px up-left on hover with a solid offset shadow, never blurry shadows.

## Files on the site now

- `index.html` — header + hero + About (built Dec 17, 2026; photo is katia.jpg, a copy of her original Headshot.jpeg which stays out of Git) + small menu script.
- `style.css` — all brand tokens as CSS variables at the top (colors, spacing, shadows), header, hero, color shapes, papel picado edge, section titles, tags, About, phone layout.
- `firebase.json`, `.firebaserc`, `.github/workflows/` — Firebase hosting and automatic deploys.
- `README.md`.
- Not yet there: `resume.pdf`, `real-life.html` (menu links point to them), and the Projects, Experience, Skills and Contact sections.

## Current hero copy

- Label: "Lawyer · Entrepreneur · Product manager"
- Title: "Product, with *people* first." ("people" in pink)
- Description: "Bilingual, multicultural, and trained to see every problem from more than one side."
- Buttons: "See my work", "Say hello"

## Final About section copy (Katia approved, Dec 16, 2026)

Layout follows Santiago's About: tagline + headline, photo with language note, opening, highlights, closing, numbers row. Cream (masa) ground. Needs a photo of Katia (use a placeholder until she sends one).

- **Tagline:** LAWYER · ENTREPRENEUR
- **Headline:** Product Manager.
- **Next to the photo:** English & Spanish

**Opening:**
My dual background in law and entrepreneurship defined my ability to discover and define the true nature of problems and overcome any obstacles to deliver the solution.

**Highlights:**
- **Law.** I worked in international human rights and humanitarian law, and also in international commerce and arbitration. Law taught me to read the fine print, weigh competing interests, and keep the people most affected in view.
- **Entrepreneur.** I was the first to import freeze-dried soup with real meat into the U.S., setting a precedent with U.S. Customs. Today, Pozolazo is a growing Mexican brand that has over 15 products in major U.S. retailers.
- **Product manager.** I also led product innovation at Pozolazo, focused on clean, ingredient-transparent nutrition. I tested several product concepts before launching our flagship product: Pozolazo outdoor pouches.
- **Master of Product Design & Development Management (Northwestern University)**
    - I created a countertop-cleaning device that families can use easily and safely in collaboration with Bissell.
    - I led user research and design for a voice AI startup in collaboration with ElevenLabs.

**Closing:**
I relentlessly adopt the latest tools and technology to upskill myself and take holistic steps toward my purpose: delivering real solutions to people who need them. I leveraged my Master's program and applied AI skills to build Grace Space: a platform that helps H-1B visa holders navigate their careers.

**Numbers row:**
| Number | Label |
| --- | --- |
| Customs Precedent | Set a new U.S. import precedent for freeze-dried soup with real meat |
| 1st to market | freeze-dried traditional Mexican soup |
| 15+ | products launched |
| $5M+ | ARR |

If the About doc changes later, Katia will paste the new copy.

## After About

Projects (Grace Space — gracespace.web.app; Pozolazo; Northwestern capstone with Bissell), Experience + Education, Skills, Contact, footer, Real life page, resume.pdf.
Still unknown: dates of past roles, names of law organizations, Katia's last name for the footer, email and LinkedIn URL.
