# Katia's portfolio website — read this first

Last updated: December 17, 2026 (end of the first Claude Code session).

## Who I'm working with

Katia — lawyer, entrepreneur (started Pozolazo) and product manager; Master of Product Design & Development Management at Northwestern. She is **learning to code**: explain each step in plain English, keep comments in the code, and tell her before anything she has to do herself (sign-ins, approvals). She writes in English and Spanish; site copy is 100% English.

## Where we are (Dec 17, 2026)

- ✅ Repo is in this folder, hosting moved to Firebase, automatic deploys work, GitHub Pages is off.
- ✅ About section built and live, with Katia's photo.
- ✅ Feedback applied: wordmark and all titles in Corben Regular (Bold was tried and rejected), no pink dot after KATIA, "English & Spanish" as plain text under the photo.
- ✅ **Decided by Katia (Dec 17, 2026):** keep her About closing paragraph exactly as written (even with "relentlessly", "upskill", "holistic", "leveraged"), keep "$5M+ ARR", and keep the current headshot (no bigger version). Don't raise these again.
- 🔜 **Next: Projects section** (see "What's next" at the bottom).

## Where everything lives

| What | Where |
| --- | --- |
| Live site | **https://katia.web.app** (since Dec 17, 2026). The first address, https://katia-18298.web.app, forwards every page there (301 redirect). |
| Code (GitHub repo, public) | https://github.com/korozcos99/portfolio (branch `main`; renamed from `korozcos99.github.io` on Dec 17, 2026) |
| Old live site | https://korozcos99.github.io — GitHub Pages turned off Dec 17, 2026 (a repo named `<user>.github.io` can't turn Pages off, hence the rename) |
| Hosting | Firebase project **"katia"**, project ID `katia-18298`, with two Hosting sites: `katia` (the real site) and `katia-18298` (redirect only). Both are set in `firebase.json`. |
| Brand guidelines (Claude artifact copy) | https://claude.ai/artifact/SqCjVRW9DozsUeU55patfr — **out of date**: still shows the pink dot after KATIA and says Corben Bold is for the wordmark, and lacks the "no tilted/sticker text" rule. `brand/` in this folder is the source of truth. |
| Feedback doc (Katia writes changes, then says "my feedback is ready") | https://claude.ai/artifact/XEFhgnaR5RK57HLPzQJMmf |
| About section copy doc | https://claude.ai/artifact/7jL4jTLF8xiNYbpiFaGjSF |
| Reference site (structure only, NOT the look) | https://svivas.web.app/ (Santiago's portfolio) |

These claude.ai links open in Katia's browser; Claude Code can't read them. Ask her to paste content when needed.

## How publishing works (and gotchas)

- This folder (`~/Code/portfolio`) is the Git checkout of the repo (remote `origin` = https://github.com/korozcos99/portfolio.git).
- **Publishing = commit + `git push origin main`.** The GitHub Action `.github/workflows/firebase-hosting-merge.yml` deploys to Firebase in about 1 minute. Check with `gh run list --workflow firebase-hosting-merge.yml --limit 1`. Pull requests get a preview link via `firebase-hosting-pull-request.yml`.
- `firebase.json` has two entries: site `katia` publishes the repo root (`.`), and site `katia-18298` only redirects to katia.web.app. The `katia` entry hides `CLAUDE.md`, `README.md`, `brand/`, settings files, logs and every hidden folder (`.git`, `.github`). Verified on the live site. Any new private/working file at the root must be added to its `ignore` list or `.gitignore`.
- **Firebase CLI account:** Katia's Google account is the default on this Mac since Dec 17, 2026 (Santiago's account is also signed in, not the default; don't sign it out). Check with `firebase login:list` before firebase commands; if the default ever changes, add `--account` with Katia's account.
- **GitHub:** `gh` is signed in as `korozcos99` with the `workflow` permission; git uses it for pushes. Katia chose to keep the "Firebase CLI" OAuth app authorized on GitHub so future projects connect faster.
- **Browser cache:** Firebase lets browsers keep files for up to 1 hour. If Katia sees an old version, tell her to press Cmd+Shift+R.
- Never put Katia's email or other personal details in files: the repo is public.

## Brand guidelines — follow them every time

The full brand guidelines are in the `brand/` folder:
- `brand/brand-guidelines.md` — colors and where each one goes, typography, shapes and buttons, layout, voice and writing, words to avoid, the "AI look" to avoid, site structure.
- `brand/tokens.json` — every color, type style, spacing, radius and shadow value, with a usage note for each.
- `brand/alternatives.md` — palettes we explored and set aside (do NOT use unless Katia asks to switch).

Rules:
1. Read `brand/brand-guidelines.md` and `brand/tokens.json` before writing or changing any design, CSS or copy.
2. Use only the exact values from `brand/tokens.json` (as CSS variables, already defined at the top of `style.css`). Never invent a new color, font, size or shadow.
3. After every change, review it against the guidelines before telling Katia it's done: grounds per section, text colors allowed on each ground, contrast, fonts and sizes, buttons, the stamp shadow, spacing, voice and the words to avoid. List anything that doesn't match and fix it.
4. If something Katia asks for goes against the guidelines, say so plainly and ask before doing it.
5. If a design decision changes, update `brand/` and this file too, so they stay the single source of truth, and tell Katia the claude.ai artifact copy now differs.

## How we work

- Katia reviews the live site and writes changes in the feedback doc (or in chat). When she says it's ready, apply ALL changes in one go, publish, and tell her what changed.
- She worries about the site looking "AI-made": avoid default fonts, gradients, emoji, generic card grids, buzzwords (passionate, leverage, seamless…), and Santiago's words (e.g. "whole-brain").
- Her own copy wins: when her wording goes against the voice guidelines, point it out once with a suggestion, then keep her version if she says so.
- She does **not** like "playful" text treatments (tilted text, stickers, badges). Keep text plain and straight.
- Ask before anything hard to undo (deleting files, renaming things, changing settings).
- Check each change in the Browser pane at desktop (1280px) and phone width before publishing, then check the live site after the deploy.

## Design decisions — quick summary (full details in brand/)

- **Grounds:** cacao #261A15 (dark) for Hero, Projects, Contact, footer; masa #F6EEDF (cream) for About, Experience; masa-deep #EEDFC6 for Skills. A papel picado scalloped edge (`.scallop`) marks each change of ground.
- **Accents on cacao:** pitaya-bright #E8558F (star), ladrillo-bright #E0704E (primary buttons, cacao text), nopal-bright #9CC27E, cempasúchil #E9A23B (spark only). Text crema #F3E6D3 / crema-soft #CDBBA7.
- **Accents on masa:** ladrillo #B4462B (main), nopal #3D6B35, pitaya #D63A7A (big only), text barro #2E1B12 / barro-soft #6E5547.
- **Fonts (Dec 17, 2026):** Corben **Regular 400** for every title, big figure and the "KATIA" wordmark — only Corben, set once as `--weight-display` in `style.css`. Katia tried Corben Bold and didn't like it: don't use Bold. Wordmark is plain "KATIA", no pink dot. Figtree for text, DM Mono uppercase for labels and buttons. Headlines in sentence case. Rejected: Caprasimo, Gloock, Calistoga, Fraunces.
- **Saved alternative palette:** Nopal night #1E3A2C + terracota #E88A5E.
- **No drawings for launch:** flat color shapes (discs, pills, blocks). Illustrations may come later.
- **Stamp effect:** buttons and cards lift 2px up-left on hover with a solid offset shadow, never blurry shadows.
- **Section pattern:** eyebrow (DM Mono, nopal on masa) → section title → 64px → content. Shared classes: `.section-head`, `.section-title`, `.tag`.

## Files in the repo

- `index.html` — header, hero, About, small menu script. Comments explain each part.
- `style.css` — numbered sections: 1 brand tokens as CSS variables, 2 basics, 3 shared pieces (eyebrow, buttons), 4 header, 5 hero, 6 papel picado edge, 7 section titles + tags, 8 About, 9 phones (≤860px), 10 reduce motion.
- `katia.jpg` — Katia's headshot (640×959), shown in a 4:5 frame from the top (`object-position: center top`). Her original `Headshot.jpeg` stays in the folder but is ignored by Git.
- `firebase.json`, `.firebaserc`, `.github/workflows/` — hosting and automatic deploys.
- `.gitignore`, `README.md`, `CLAUDE.md`, `brand/`.
- Not yet there: `resume.pdf`, `real-life.html` (menu links already point to them), and the Projects, Experience, Skills and Contact sections + footer. The About section currently ends the page (no scallop after it yet — add one, masa → cacao, when Projects is built).

## Small known issues (fix when building Projects)

- Two font sizes not in the brand system, from before Dec 17: menu links at 15px (`.nav a`) and the hero description at 18px on phones (`.hero-lead` in the phone section).

## Current hero copy (live)

- Label: "Lawyer · Entrepreneur · Product manager"
- Title: "Turning complex systems into *human-first* products." ("human-first" in pink; changed by Katia Dec 17, 2026, was "Product, with people first.")
- Description: "Bilingual, multicultural, and trained to see every problem from more than one side."
- Buttons: "See my work", "Say hello"

## About section copy (live)

Katia approved this copy Dec 16, 2026. On the site, the headline and "Customs precedent" are in sentence case (guideline rule); Katia saw this and didn't object.

- **Tagline:** Lawyer · Entrepreneur (shown uppercase by the label style)
- **Headline:** Product manager.
- **Under the photo:** English & Spanish

**Opening** (updated by Katia, Dec 17, 2026):
My dual background in law and entrepreneurship taught me how to get to the root of a problem and push through obstacles to solve it.

**Highlights:**
- **Law.** I worked in international human rights and humanitarian law, and also in international commerce and arbitration. Law taught me to read the fine print, weigh competing interests, and keep the people most affected in view.
- **Entrepreneur.** I was the first to import freeze-dried soup with real meat into the U.S., setting a precedent with U.S. Customs. Today, Pozolazo is a growing Mexican brand that has over 15 products in major U.S. retailers.
- **Product manager.** I also led product innovation at Pozolazo, focused on clean, ingredient-transparent nutrition. I tested several product concepts before launching our flagship product: Pozolazo outdoor pouches.
- **Master of Product Design & Development Management (Northwestern University)**
    - I created a countertop-cleaning device that families can use easily and safely in collaboration with Bissell.
    - I led user research and design for a voice AI startup in collaboration with ElevenLabs.

**Closing** (Katia's final choice, keep as is):
I relentlessly adopt the latest tools and technology to upskill myself and take holistic steps toward my purpose: delivering real solutions to people who need them. I leveraged my Master's program and applied AI skills to build Grace Space: a platform that helps H-1B visa holders navigate their careers.

**Numbers row:**
| Number | Label |
| --- | --- |
| Customs precedent | Set a new U.S. import precedent for freeze-dried soup with real meat |
| 1st to market | freeze-dried traditional Mexican soup |
| 15+ | products launched |
| $5M+ | ARR |

If the About doc changes later, Katia will paste the new copy.

## What's next

1. **Projects** (cacao ground, papel picado edge from About): Grace Space (gracespace.web.app), Pozolazo, Northwestern capstone with Bissell. Each as a story card (see guidelines: cards on cacao = `cacao-card` + 1.5px `cacao-line`, stamp shadow on hover). Ask Katia for the copy for each project first.
2. Then Experience + Education, Skills, Contact, footer, Real life page, resume.pdf.

Still unknown (ask when needed): dates of past roles, names of law organizations, Katia's last name for the footer, email and LinkedIn URL, the resume PDF.
