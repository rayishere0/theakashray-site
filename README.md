# theakashray.com

Source for https://theakashray.com — Ray's Android fan-port site
(Project IGI, IGI 2 recompilation, Joint Strike Fighter port).
Plain HTML/CSS/JS, no framework, no build step, no external fonts or CDN.
Every file is inspectable and editable by hand.

Unofficial fan project. No game data is hosted here or in any download:
users supply files from their own legally obtained copies.

## How updates work (auto-deploy)

This repo is connected to Cloudflare Pages. Every merge to `main`
auto-deploys to theakashray.com, usually within a minute. No zip
uploads.

Update flow:
1. Changes go on a branch and are opened as a pull request against
   `main` (short plain title, empty body).
2. Ray reviews and merges.
3. Cloudflare Pages builds and deploys automatically. The Pages
   project uses no build command and the repository root as the
   output directory, since the site is plain static files.

Local preview:

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Structure

```
index.html  igi1.html  igi2.html  jsf.html  about.html  contact.html
privacy.html  terms.html  404.html
guides/install.html  guides/faq.html
devlog/index.html  devlog/igi2-recomp-complete.html
devlog/igi2-multi-version.html  devlog/jsf-first-lift.html
assets/style.css  assets/main.js
sitemap.xml  robots.txt  ads.txt
```

## Placeholders / TODO

- IGI 2 public download URL: swap in when released (button currently
  points at the WhatsApp channel for release announcements).
- Support link (Ko-fi / UPI): add to footer when one exists.
- Contact email: add to `contact.html` if Ray wants one public.
- AdSense: commented snippet placeholder in every page `<head>`
  (`ca-pub-XXXXXXXXXXXXXXXX`) and placeholder `ads.txt`. Replace with
  the real publisher ID / ads.txt line only after AdSense approval.
  Never place ad units next to download buttons, never ask for clicks.
- Privacy policy is a template; review services named before applying
  for AdSense.
