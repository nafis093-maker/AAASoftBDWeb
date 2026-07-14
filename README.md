# AAASoftBD — website

Static marketing site for **AAASoftBD** and its product **SP API Forge**. No build step, no framework —
just HTML/CSS. Designed to satisfy Paddle's domain-review requirements (live HTTPS site with product,
pricing, and reachable Privacy / Refund / Terms pages, plus the Merchant-of-Record disclosure).

## Before you publish — fill in these placeholders

Search the project for `[YOUR FULL LEGAL NAME]` and replace it with your **exact legal name** as it
appears on your government ID (this must match what you enter in Paddle's Business details). It appears in:

- `terms.html`, `privacy.html`, `contact.html`

Also set your real email addresses (currently `support@aaasoftbd.com` / `sales@aaasoftbd.com`) if different,
and — once your domain is live — you can add it to the `og:` / canonical tags in `index.html`.

> Consistency matters: the legal name here must match your Paddle account and the brand name **AAASoftBD**
> must appear on the site. A mismatch is the most common cause of a Paddle rejection.

## Files

```
index.html      landing page (hero, how it works, features, pricing)
terms.html      Terms & Conditions (incl. Paddle Merchant-of-Record text)
refund.html     Refund Policy (30-day money-back guarantee)
privacy.html    Privacy Policy
contact.html    Contact + business details
styles.css      shared styles (light theme)
favicon.svg     site icon
vercel.json     security headers
```

## Deploy to Vercel (free) via GitHub

1. Create a GitHub repo and push this folder:
   ```bash
   git init
   git add .
   git commit -m "AAASoftBD site"
   git branch -M main
   git remote add origin https://github.com/<you>/aaasoftbd-site.git
   git push -u origin main
   ```
2. Go to https://vercel.com → **Add New… → Project** → import the repo.
3. Framework preset: **Other**. Build command: **(leave empty)**. Output directory: **(leave empty / `.`)**.
   It's a static site, so no build is needed.
4. **Deploy.** You'll get a free HTTPS URL like `https://aaasoftbd.vercel.app`.

### Or deploy without GitHub
Install the CLI and run from this folder:
```bash
npm i -g vercel
vercel        # follow prompts; then `vercel --prod`
```

## Using this for Paddle

- The free `*.vercel.app` HTTPS URL is enough to submit for Paddle's **website approval**. A custom domain
  (Vercel → Project → Settings → Domains) looks more professional and is easy to add later.
- Paddle checks that Privacy, Refund and Terms are reachable — they're linked in the footer of every page.
- When your Paddle checkout is ready, wire the **Get Pro / Get Team** buttons in `index.html` to your
  Paddle checkout (Paddle.js overlay or a hosted checkout link).
