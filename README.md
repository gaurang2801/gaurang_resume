# Satyam — AEM Developer & Adobe Cloud Manager Portfolio

Flask portfolio site for **Satyam**, AEM Developer & Adobe Cloud Manager
(AEM Sites • Assets • AEM as a Cloud Service • Cloud Manager CI/CD • Dispatcher/CDN).

Experience content is based on Adobe Experience League / Cloud Manager CI/CD documentation:
- Cloud Manager pipelines: production, non-production, full-stack, front-end, web-tier config, config pipelines
- Flow: Git commit → build → code-quality gates (SonarQube/BPA) → dev/RDE → stage + performance test → production
- Ops: environments, Dispatcher validation, CDN/WAF + traffic filters, content releases, log forwarding, rollback runbooks

## Pages

- `/` — Home / hero (Satyam, AEM Developer & Cloud Manager)
- `/about` — profile + background
- `/experience` — AEM dev + Cloud Manager operations experience
- `/projects` — migration, headless, MSM, DAM projects
- `/skills` — AEM / Cloud Manager / integrations
- `/certificates` — Adobe recommended certs (replace links with your Credly URLs)
- `/achievements` — go-lives, performance, quality gates
- `/contact` — contact form + links
- `/health` — health check JSON

## Run locally

```bash
pip install -r requirements.txt
python app.py
# open http://localhost:5000
```

## Deploy to Vercel

This repo is Vercel-ready (`vercel.json` + `requirements.txt`).

Option A — Vercel Dashboard (recommended):
1. Push this repo to GitHub.
2. Go to https://vercel.com/new → Import the repo.
3. Framework: Other. Build: default. Deploy. No env vars required.

Option B — Vercel CLI:
```bash
npm i -g vercel
vercel
vercel --prod
```

## Customize

- Replace LinkedIn/GitHub/email links in `templates/base.html`, `templates/index.html`, `templates/contact.html`
- Replace Credly links in `templates/certificates.html`
- Replace avatar: current avatar is a CSS initial "S". Put your photo at `static/images/profile.jpg` and update `<div class="avatar-circle">` blocks if desired.

## Stack

Flask 2.3 • Bootstrap 5 • Font Awesome 6 • Gunicorn • Vercel Python runtime
