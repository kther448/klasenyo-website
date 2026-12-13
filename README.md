# Klasenyo public website

Independent coming-soon website for the 2027 launch. This repository does not import or connect to the Klasenyo application, authentication, database, credentials or APIs.

## Files
- `index.html`: responsive coming-soon page with English, French, Haitian Creole and Spanish, store availability notices and `info@klasenyo.com`.
- `assets/logo.png`: transparent brand logo.
- `assets/campus.webp`: optimized campus photograph.

## Preview
Open `index.html` in a browser, or run `python3 -m http.server 8080` and visit `http://localhost:8080`.

## Deployment
Serve the repository root as a static website. No build step, dependencies, form backend or environment variables are required. The store labels are informational, not download links; add real store links only after the listings are public. The contact link opens the visitor's email application. The site does not collect form submissions; it stores only the selected language on the visitor's device.

Use hosting and a domain configuration dedicated to this repository. Preserve all existing application and email DNS records.
