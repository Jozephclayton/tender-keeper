# Tender Keeper

https://tenderkeeper.nyc · Instagram: [@tenderkeeper.nyc](https://instagram.com/tenderkeeper.nyc)

A bespoke private bartending service in New York City. You host. We tend.

This repo holds the Tender Keeper website: a single static page (`index.html`) with three views (home, How we work, Who we work with) and a request form. No build step and no dependencies beyond Google Fonts.

## Run it locally

Open `index.html` in a browser.

## Before going live

- Confirm `hello@tenderkeeper.nyc` is a working inbox (it's used for the request form and the contact link).
- Add the black-and-white photo: put the image in this folder and uncomment the `<img>` tag inside `<figure class="photo">`.
- The request form currently opens the visitor's email app. To receive submissions directly, point the form at a form service such as Formspree.

## Files

- `index.html`: the site
- `404.html`: shown for any URL that doesn't exist
- `og-image.png`: the preview card shown when the link is texted or shared
- `favicon-32.png`, `apple-touch-icon.png`: browser tab and home-screen icons
- `robots.txt`, `sitemap.xml`: for search engines
- `CNAME`: tells GitHub Pages the domain is `tenderkeeper.nyc`

## Hosting on GitHub Pages

1. GitHub Pages on a private repo needs a paid GitHub plan. Either make the repo public (Settings, then General, then Change visibility) or upgrade.
2. Settings, then Pages: Source "Deploy from a branch", branch `main`, folder `/ (root)`.
3. At GoDaddy (DNS for tenderkeeper.nyc), delete the existing `A` records for `@` and add these four `A` records for `@`:
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
   Add a `CNAME` record for `www` pointing to `jozephclayton.github.io`.
   Turn off GoDaddy domain forwarding/parking if it's on.
4. Back in Settings, then Pages, wait for the DNS check to pass (minutes to a few hours), then tick "Enforce HTTPS".
