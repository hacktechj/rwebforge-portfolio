# Rahman — Portfolio Website

Portfolio site for Rahman, a full-stack web developer based in Lahore, Pakistan,
working European hours (13:00–21:00 PKT), building websites for small
businesses in the UK and Europe.

## Stack

- **Front end:** HTML, CSS, JavaScript (static, mobile-first, no build step)
- **Back end:** Python, FastAPI, SQLite (see the dental demo booking API)
- **Contact form:** FormSubmit AJAX → rwebforge@gmail.com

## What's here

- `index.html` + `styles.css` — portfolio page (services, starter pricing,
  process, full-stack overview, contact form)
- `demos/dental/` — **concept demo**: dental clinic site with online booking
  UI plus a FastAPI + SQLite backend (`backend/app.py`)
- `demos/trades/` — **concept demo**: home-services trades site with
  quote-request form

The demos are concept work built to show capability honestly. They are not
client projects, and there are no invented clients or testimonials anywhere
on the site.

## Deploy (GitHub Pages)

Publish only the site files: `index.html`, `styles.css`, `.nojekyll`, and
`demos/`. Do **not** publish lead lists, outreach drafts, or internal
reports if this folder is copied into a public repository.

1. Create a public repo (e.g. `portfolio`) under github.com/hacktechj.
2. Upload the site files above, keeping the `demos/` structure.
3. Repo → Settings → Pages → deploy from `main` branch, root folder.
4. Site appears at `https://hacktechj.github.io/portfolio/` (repo name may vary).

## Contact

- Email: rwebforge@gmail.com
- GitHub: https://github.com/hacktechj
- LinkedIn: Muhammad Rehman, Full-Stack Web Developer

Note: the contact form uses FormSubmit, which needs a one-time activation —
the first submission sends an activation email to rwebforge@gmail.com that
must be clicked before enquiries are delivered.
