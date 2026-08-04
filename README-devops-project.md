# My DevOps Project — CI/CD Pipeline for a Static Site

A small static website with a fully automated, properly gated CI/CD pipeline. Built as a hands-on introduction to DevOps fundamentals — no prior coding or Linux experience going in.

**Live site:** https://ud123df.github.io/my-devops-project/

## What this demonstrates

- **Version control** with Git and GitHub
- **Continuous Integration (CI)** — every push automatically runs [HTMLHint](https://htmlhint.com/) to validate the HTML
- **Continuous Deployment (CD)** — the site is published to GitHub Pages automatically, but **only if validation passes**
- **Job dependencies** — the deploy job uses `needs: validate`, so broken code physically cannot reach production, not just get flagged after the fact

## How the pipeline works

```
git push
   │
   ▼
GitHub Actions triggers
   │
   ▼
Job: validate  →  runs HTMLHint on index.html
   │
   ├── ❌ fails → pipeline stops here, nothing deploys
   │
   └── ✅ passes
        │
        ▼
     Job: deploy → publishes to GitHub Pages
        │
        ▼
     Live site updates
```

This two-job structure was a deliberate fix: an earlier version of this pipeline ran validation and deployment as two *independent* processes, so a failing check didn't actually stop a broken page from going live. Wiring `deploy` to depend on `validate` (`needs: validate`) closed that gap — a real pattern used in production CI/CD systems.

## Tech stack

- HTML
- GitHub Actions (CI/CD)
- HTMLHint (validation)
- GitHub Pages (hosting)

## Running the checks locally

```bash
npx htmlhint index.html
```

## Project structure

```
.
├── index.html
└── .github/
    └── workflows/
        └── check.yml   # CI/CD pipeline definition
```
