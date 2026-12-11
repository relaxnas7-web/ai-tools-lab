# AI Tools Lab

A lightweight, responsive, static website starter for an AI software directory and affiliate content project.

## Run locally
No build step is required. Open `index.html` in a browser, or run a local static server:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy / update the static site
The site has no build step. Upload the contents of this folder to the GitHub repository connected to your static hosting deployment. Commit and push the changes; the hosting service should publish the updated files automatically.

Current public URL configured for canonical metadata and the sitemap:
`https://ai-tools-lab.relaxnas7.workers.dev`

## Before launch — required owner edits
- If you later connect a custom domain, update the canonical URL in `index.html`, plus the URLs in `robots.txt` and `sitemap.xml`.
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


## AdCreative.ai visual assets
Official feature visuals and promotional examples are stored in `assets/adcreative/` and used on the homepage and AdCreative.ai overview page.
