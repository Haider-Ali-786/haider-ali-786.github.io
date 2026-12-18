# Haider Ali — AI Automation website

Single static site (index.html + haider.jpg). No build step.

## 1) GitHub Pages
1. github.com -> New repository. Name it exactly `Haider-Ali-786.github.io`, Public.
2. "Add file -> Upload files" -> drag ALL files from this folder (including .nojekyll) -> Commit.
3. Settings -> Pages -> Source: "Deploy from a branch" -> main / (root) -> Save.
4. Live in ~1-2 min at https://haider-ali-786.github.io

## 2) Vercel
1. vercel.com -> sign up with GitHub.
2. Add New -> Project -> Import the repo above. Framework: "Other". Build command: empty. Output directory: empty (root).
3. Deploy. You get https://<project>.vercel.app (Domains tab to add your own).

## 3) GitLab Pages
1. gitlab.com -> New project -> Create blank project (e.g. `haider-ali-786`), Public.
2. Upload all files from this folder (including .gitlab-ci.yml).
3. Build -> Pipelines: wait until it turns green. Then Deploy -> Pages shows the URL.

## Contact links
Edit the `SOCIAL` object in index.html: add `linkedin:'https://www.linkedin.com/in/<username>'` and `instagram:'https://www.instagram.com/<username>'`.
Email opens Gmail compose; WhatsApp opens a direct chat with +92 341 0484850.
If your final URL is not https://haider-ali-786.github.io, replace that text in index.html (canonical, og:url, JSON-LD) and in sitemap.xml / robots.txt.

## Contact form: one-time email activation (important)
The form sends straight to shigree424337@gmail.com using FormSubmit (free, no backend).
After the site is live, open it ONCE, fill the form and press "Send message". FormSubmit emails
shigree424337@gmail.com an "Activate Form" link (check Spam too). Click it once. After that every
message arrives in your inbox automatically. Until activated, the site falls back to opening Gmail.
WhatsApp opens a direct chat with +92 341 0484850 with the message pre-filled; the visitor taps send.
