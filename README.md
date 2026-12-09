# Oranj Solutions – refreshed site

Plain HTML/CSS/JS, no build step. Upload the contents of this folder to your web root.

    index.html, who-we-are.html, what-we-do.html, our-projects.html
    css/style.css
    js/main.js
    images/            (optional photos, see below)

## Before you go live

1. **Contact form**: each page's form posts to `/contact` as a placeholder. Change the
   `action` attribute (search for `TODO`) to your existing handler. Field names are
   `name`, `email`, `message`, plus a hidden honeypot field called `website`. If your
   handler expects different names, adjust them.
2. **URLs**: pages link as `who-we-are.html` etc. If your server serves the old
   extensionless URLs (`/who-we-are`), the `.html` versions will work alongside them.

## Optional free imagery

Two spots show a clean orange gradient until a photo exists, then pick it up automatically:

- `images/victoria-harbour.jpg` (home page, About). Search Unsplash or Pexels for
  "Victoria BC inner harbour". Landscape, about 1600x1200.
- `images/principal.jpg` (Who we are). A portrait of James, if wanted.

Unsplash and Pexels photos are free for commercial use without attribution (check the
licence on each photo). Compress to under ~300 KB (squoosh.app works well).
