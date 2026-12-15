# Chinonso Iwu — Portfolio

Live at **https://itsnonso.github.io**

Personal portfolio of Chinonso Iwu, a .NET backend developer based in Metro Vancouver, BC.
4+ years building payment, booking, wallet and vehicle-hire systems (currently at GIGM).
AWS Certified Cloud Practitioner (2025) and AWS Certified AI Practitioner (2026).

- LinkedIn: https://www.linkedin.com/in/chinonso-iwu
- GitHub: https://github.com/Itsnonso
- Email: iwu.nonso11@gmail.com

## Stack

- Blazor WebAssembly (.NET 8 — see note below)
- Hand-written cinematic CSS (Fraunces + Inter), scroll-reveal via IntersectionObserver
- EmailJS for the contact form (public client IDs in `wwwroot/appsettings.json`)
- GitHub Pages, deployed by GitHub Actions (`.github/workflows/static.yml`) on every push to `main`
- SPA deep-link fallback for GitHub Pages via `wwwroot/404.html`
- SEO basics: meta/OG/Twitter tags, `wwwroot/sitemap.xml`, `wwwroot/robots.txt`, web app manifest

## Run locally

```bash
dotnet run
```

Then open the URL printed in the console.

## Publish

```bash
dotnet publish -c Release -o publish
# static site lands in publish/wwwroot
```

Merging to `main` deploys automatically via GitHub Actions.

## Note on .NET version

The app targets .NET 8 because the deploy workflow pins `dotnet-version: '8.0.x'`.
.NET 8 is out of support; the planned follow-up is a single change retargeting the
project and NuGet packages to .NET 10 and bumping the workflow to `10.0.x`.
