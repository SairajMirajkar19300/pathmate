# Pathmate

> Find someone figuring it out alongside you.

A platform that matches you with one real person — same stage, same mindset, same kind of thing they're working through. Not a network. Not a mentor. A thinking partner.

**Live:** [pathmatee.com](https://pathmatee.com)

---

## Why I built this

Going through any transition alone is brutal. Career changes, building something from zero, post-graduation drift — friends mean well but don't get it, LinkedIn matches credentials not mindsets, and mentors give advice from ahead instead of company in the middle.

So I built Pathmate. A small platform that matches you with one real person on a similar journey.

## What it does

- 11-question onboarding designed to capture **mindset, stage, and goal** — not credentials
- Two open-text fields where the real matching signal lives (*"what are you working on right now"* and *"what would annoy you in a thinking partner"*)
- A clean, honest signup flow that respects the user's time
- A 3D animated hero showing two figures meeting in the middle — the product concept in one image

## Tech stack

- **Frontend:** Single-file HTML + CSS + vanilla JavaScript
- **3D scene:** Three.js (CDN-loaded) — two procedurally-built low-poly figures with walk cycle and handshake animation
- **Backend:** Google Apps Script webhook → writes to Google Sheets (no database, no server costs)
- **Hosting:** Netlify (free tier)
- **Fonts:** Plus Jakarta Sans + Inter via Google Fonts

## Running this yourself

This repo is a template — the backend connection is intentionally removed. To use it for your own project:

1. Clone the repo
2. Create a Google Sheet with the headers listed in `SETUP.md` (coming soon)
3. Set up a Google Apps Script webhook (instructions in `SETUP.md`)
4. Replace `YOUR_APPS_SCRIPT_URL` in `index.html` (around line 1948) with your real webhook URL
5. Deploy to Netlify (drag-and-drop the file)

## Why no real users / testimonials

Pathmate is in early access. There are no fake numbers on the landing page on purpose. Every signup is read personally and matched manually while I learn what makes pairings actually click. Once I have enough data, I'll build the matching algorithm properly — not before.

## Lessons from building

1. **AI dramatically shortens the gap between an idea and a shipped product.** End-to-end build in days, not months.
2. **Clean prompt engineering is the new system architecture.** How you structure intent is the skill.
3. **Solving your own problem is the fastest way to build something meaningful.**

## License

MIT — feel free to learn from, fork, and adapt. If you build something with it, I'd love to hear about it.

---

Built by [Sairaj Mirajkar](https://www.linkedin.com/in/sairajmirajkar/) ·  London, UK
