# Harken AI — Static Website

A clean, minimal, production-ready static website for **www.harken-ai.com**, built for
Twilio A2P 10DLC compliance. Plain HTML/CSS — no build step, no backend, no analytics,
no cookies, no third-party scripts.

## Pages

| Route       | File                  | Purpose                                              |
|-------------|-----------------------|------------------------------------------------------|
| `/`         | `index.html`          | Home: hero, SMS Messaging Program, opt-in form       |
| `/privacy`  | `privacy/index.html`  | Privacy Policy (incl. SMS & mobile information)      |
| `/terms`    | `terms/index.html`    | Terms & Conditions (incl. SMS Messaging Terms)       |
| `/contact`  | `contact/index.html`  | Contact page with the SMS opt-in form                |

Routes use a directory/`index.html` structure so clean URLs (`/privacy`, `/terms`,
`/contact`) work on virtually any static host with no rewrite configuration.

Other files:
- `styles.css` — shared stylesheet (white background, dark text, responsive)
- `robots.txt` — allows indexing, points to the sitemap
- `sitemap.xml` — lists all four pages

## Compliance notes

- The SMS opt-in checkbox is **never pre-checked** (no `checked` attribute).
- The home page and contact page both include the required consent checkbox language.
- Required Twilio/CTIA disclosures (frequency varies, message & data rates, HELP, STOP,
  consent not a condition of purchase, no sharing of opt-in data) appear on the home page,
  Privacy Policy, and Terms & Conditions.
- The contact/opt-in forms are **non-functional examples** — they do not submit, transmit,
  or store any data.

## Run locally

No build required. Serve the folder with any static server so that clean routes resolve:

```bash
cd harken-ai-website
python3 -m http.server 8000
# then open http://localhost:8000
```

Or with Node:

```bash
npx serve .
```

## Deployment

### Vercel
1. Push this folder to a Git repo (or run `vercel` from the CLI in this directory).
2. Framework preset: **Other** (no build command, output directory `.`).
3. Clean URLs work out of the box because each route is a directory with `index.html`.
4. Add the custom domain `www.harken-ai.com` in the project's Domains settings.

### Netlify
1. Drag-and-drop this folder into the Netlify dashboard, or connect the Git repo.
2. Build command: *(none)*. Publish directory: `.` (the project root).
3. Add the custom domain `www.harken-ai.com` under Domain management.

### Any static host (S3 + CloudFront, GitHub Pages, Cloudflare Pages, nginx, etc.)
Upload the folder contents as-is. Because each route is an `index.html` inside a
directory, default "directory index" behavior serves the correct page at `/privacy`,
`/terms`, and `/contact` with no extra configuration.

After deploying, confirm:
- `https://www.harken-ai.com/robots.txt` is reachable.
- `https://www.harken-ai.com/sitemap.xml` is reachable.
- All four routes load and internal nav/footer links work.
