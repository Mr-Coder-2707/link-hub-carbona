# CARBONA Link Hub

A lightweight, independent static page using a traced vector version of the CARBONA mascot, globe artwork, and colors from the source project. It has no build step, backend, framework, or runtime dependency on the CARBONA platform.

## Run locally

Open `index.html` in a browser, or serve this folder with any static file server.

## Edit destinations

All link destinations are centralized in `js/main.js` in the `LINKS` object. The website, email, and phone values are taken from the source project. Facebook, Instagram, and LinkedIn URLs were provided and are active. Add a URL to the remaining social entries there when available.

## Verified links included

- Website: https://www.carbona.me
- Email: Carbona.info@gmail.com
- Phone: +20 11 55328297

Social URLs provided: Facebook, Instagram, and LinkedIn.

## Independent deployment

Deploy the contents of this folder as a static site on Vercel, Netlify, GitHub Pages, or any static host. For Vercel, import a separate project and set the Root Directory to `link-hub`; no build command or output directory is required for static HTML. Do not point a production domain here until its owner configures DNS.

Facebook, Instagram, and LinkedIn are active links. X, YouTube, WhatsApp, and TikTok appear as “Link coming soon” cards until their URLs are added. Their configuration entries are in `LINKS.social` in `js/main.js`.

