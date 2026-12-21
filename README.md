# Visota Air Talent

Visota Air Talent is the crew platform from Visota: a referral-only marketplace connecting private aviation clients with vetted freelance cabin crew. GitHub Pages serves this repository as a static site.

- `index.html`: the landing page. Explains the problem and the core features (including referral-only crew) and has a "Register your interest" form.
- `demo/index.html`: the clickable, single-file MVP demo. All people, companies and rates are sample data.

## Search engines

- `robots.txt` lets every crawler in and points to `sitemap.xml`, which lists only the landing page.
- The demo and the draft privacy page carry a `noindex` tag. Don't block them in `robots.txt`, or search engines can't see the tag.
- `img/logo.png` is the site icon and search logo. `img/preview.jpg` is the picture shown when the link is shared.

## Register your interest form

The form posts to the URL in `FORM_ENDPOINT` near the bottom of `index.html`. While it is empty, the form checks the fields but does not send anything, and tells visitors registration opens soon. Set it to the form service's endpoint (for example a Formspree form URL) to start collecting sign-ups. A hidden `_gotcha` field catches spam bots.

## Demo

Open `demo/index.html` in a browser. A six step guided walkthrough runs across the top. Use Next and Back, or jump to any step:

- **Client:** post a trip, see crew ranked by fit (aircraft type, SEP, certificates valid through the trip, languages, availability, base, rate), open a verified profile, send a booking request, chat.
- **Crew:** see your profile as clients see it, mark days unavailable, accept or decline requests, chat.
- **Admin:** tick off each document, approve or reject applicants, send renewal reminders for expiring certificates.

No backend: state lives in the page. Planned production stack (from the product brief): Next.js, Supabase, Resend, Stripe Connect later.
