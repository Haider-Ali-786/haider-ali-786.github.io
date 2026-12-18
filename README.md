# Haider Ali — AI Automation

Portfolio and agency website of **Haider Ali**, an independent AI automation developer from Pakistan.
Voice agents, chatbots, workflow automation, machine learning, NLP, computer vision and video editing.

**Live site:** https://haider-ali-786.github.io

## Features

- Responsive single-page site with interactive 3D visuals (three.js) and smooth scroll animations
- Services, 3D AI Lab, video editing showcase, portfolio, about, process, FAQ and contact sections
- Contact form that sends to email, plus a direct WhatsApp chat link
- SEO ready: meta tags, Open Graph preview image, sitemap and robots.txt

## Project structure

```
index.html     Website (HTML, CSS and JavaScript in one file)
haider.jpg     Profile photo
og-image.png   Link preview image (WhatsApp, social media)
favicon.svg    Site icon
sitemap.xml    Sitemap for search engines
robots.txt     Crawler rules
```

No build step is needed. Everything is plain static files.

## Deploy on GitHub Pages

1. Create a public repository named `Haider-Ali-786.github.io`.
2. Upload all files from this folder to the repository and commit.
3. Open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. The site goes live within a couple of minutes at https://haider-ali-786.github.io

## Contact form setup (one time)

The form sends messages to the owner's email through [FormSubmit](https://formsubmit.co).
After the site is live, submit the form once. FormSubmit sends an activation email;
click its link one time. After that, every message arrives in the inbox automatically.
Until it is activated, the form falls back to opening Gmail with the message ready.

WhatsApp buttons open a direct chat with the pre-filled message.

## Customize

Social links, profile details and other settings are at the bottom of `index.html`:

- `SOCIAL` — add `linkedin` and `instagram` profile URLs; each icon appears once its link is set
- `PROFILE` — add the university name to show it on the About card

If the site address changes, update it in `index.html` (canonical, `og:url`, JSON-LD), `sitemap.xml` and `robots.txt`.

## Contact

- Email: shigree424337@gmail.com
- WhatsApp: +92 341 0484850
- GitHub: https://github.com/Haider-Ali-786

© Haider Ali
