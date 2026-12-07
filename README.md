# SKAI Space · Shared Source of Truth

The SKAI Space master deck, shared between ConveGenius and Chrysalis: the pitch, curriculum design, operating model, financial model and market positioning.

It is a static site: plain HTML, images and scripts, with no build step and nothing to install.

## Open it on your computer

1. Unzip the folder first. Opening `index.html` from inside the zip breaks the images and frames.
2. Double-click `index.html`.
3. Use **Back** / **Next** or the arrow keys to move between slides. **Present** goes full screen, and the section tabs at the top jump to each section.

## Deploy it

Upload the whole folder, keeping every file at the top level next to `index.html`.

- **Vercel (current host):** replace the files in the GitHub repo that Vercel deploys from with the files in this folder, then commit. Vercel redeploys on its own. Or run `npx vercel --prod` from inside this folder.
- **GitHub Pages:** push the files to the repo, then go to Settings → Pages and deploy from the `main` branch, root folder.
- **Netlify:** drag the folder onto app.netlify.com/drop.

## Files

| File | What it is |
|---|---|
| `index.html` | The deck: a cover plus 25 slides |
| `mission-map.html` | Interactive Mission Map (400 missions, Grades 1–10), embedded on the Mission Map slide and in its full-screen view |
| `room3d.html` | Interactive 3D model of the room, embedded on The room slide |
| `room3d-room.js`, `room3d-walls.js`, `room3d-skill.js`, `room3d-tvkit.js`, `room3d-site.js` | The 3D model parts that `room3d.html` loads (about 18 MB together) |
| `logo.png` | SKAI Space logo |
| `art.jpg` | Background artwork from the SKAI Space design system |
| `swiftee.png` | Swiftee, the AI companion |
| `passport.jpg` | Skills Passport cover |
| `thumb-*.jpg` | Mission thumbnails for the Experience it slide |

## Pitching to a school: hide the financial model

Use the unlabelled on/off switch at the top right. Off removes the seven financial-model slides from the deck: the section tab, the cover agenda, Back / Next and the page numbers all skip them, so the deck reads as 18 slides. The setting is remembered in that browser. A link ending `?finance=off` (for example `https://your-site/?finance=off`) always opens with the financial model hidden, and `?finance=on` shows it.

## Certification logos (slide 2)

Slide 2 shows "Certified by Google · AWS · Adobe". To show the official logos instead of the names, add the logo files from each partner's certification or brand kit to this folder, named exactly:

`logo-google.svg`, `logo-aws.svg`, `logo-adobe.svg` (`.png` also works)

Each one replaces its name as soon as the file is there. Use a version that reads on white; it is shown about 15 px tall.

Fonts load from Google Fonts. The "Play" buttons on the Experience it slide open the live missions in a new tab, so both need internet.

## What changed in this version (3 Dec 2026)

- **Nominal upfront fee:** every "zero upfront" or "no capital" line now says the school pays a nominal one-time fee at the MOU and SKAI Space funds the rest of the lab. The amount is not stated anywhere yet; the billing table shows it as "To agree".
- **Product pop-ups (slide 3):** clicking Mission platform, Swiftee or Skills Passport and dashboard opens a full product card: what it is, what it does, who uses it and how it differs.
- **Financial model switch:** see above.
- **Market map moats (slide 23):** "Skills-first, mapped to CBSE" moved up to second.
- **Certification logos (slide 2):** logo slots, see above.

## Earlier changes (Dec 2026)

- **MOU to launch (slide 12):** rebuilt from the SKAI Lab Launch Tracker. The lab is ready to launch on Day 30 and the first student walks in on Day 35. Each week button lists the tracker's 33 steps, with an owner and a day window for each. The full lab check moved to Days 29–30 so that the lab is ready on Day 30.
- **30 / 35-day timeline everywhere:** the slide 3 stat, governance, the PO delivery line, the billing Q1 row and the FAQs now match.
- **Financial model:** reframed around no capital from the school. Changes cover the Part 1 divider and its stats, the finance slide titles, the PO checks and the pricing FAQ.
- **Competitor teardown:** new Grades column showing each provider's advertised grade range (Nov 2026). Hover a bar for detail.
- **National curricula (new slide 7):** maps the SKAI curriculum, grade by grade, to NEP 2020, NCF-SE 2023, the CBSE CT & AI curriculum, NCERT Kaushal Bodh and the CBSE Composite Skill Lab.
