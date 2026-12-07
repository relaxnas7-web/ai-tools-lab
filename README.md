# AI Tools Lab

A lightweight, responsive, static website starter for an AI software directory and affiliate content project.

## Run locally
No build step is required. Open `index.html` in a browser, or run a local static server:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy to Vercel
1. Create a GitHub repository and upload the contents of this folder.
2. In Vercel, choose **Add New → Project** and import that repository.
3. Framework preset: **Other**. Build command: leave empty. Output directory: `.`.
4. Deploy. Vercel will assign a free `*.vercel.app` address.

## Before launch — required owner edits
- Replace `https://YOUR-DOMAIN.vercel.app` in `index.html`, `robots.txt` and `sitemap.xml` with the actual Vercel URL.
- Replace the placeholder contact details in `contact.html`.
- Complete `privacy.html` based on the actual analytics, cookies, forms and services you enable.
- Verify AdCreative.ai's current trial terms, pricing, product features and affiliate terms directly with the provider.
- Test the affiliate link from a clean browser session and confirm that the affiliate attribution is retained.
- Add original screenshots and genuinely hands-on observations before describing any page as a review.
- Add cookie consent if you later use non-essential tracking technologies that require consent.

## Affiliate link
The supplied link is used as provided:
`https://free-trial.adcreative.ai/generation`

It is marked `rel="sponsored nofollow noopener"` on outbound links. Confirm that this is your valid tracking URL and that its terms permit this placement.

## Notes
This is a static first version. It intentionally avoids fabricated ratings, pricing, testimonials, product screenshots or performance claims. The AdCreative.ai page is labelled as an introductory overview, not a hands-on review.
