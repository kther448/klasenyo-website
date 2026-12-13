# Klasenyo public website

Standalone coming-soon page. It does not import the Klasenyo application or use its authentication, database, credentials, dependencies, or API.

## Files
- `index.html`: responsive landing page, four languages (EN, FR, HT, ES) and an interest form.
- `assets/logo.png`: transparent PNG cropped from the provided logo.
- `assets/campus.webp`: optimized version of the provided campus photograph.

## Preview
Open `index.html` in a browser, or from this repository run `python3 -m http.server 8080` and visit `http://localhost:8080`.

## Form setup
The interest form is intentionally disabled until a dedicated HTTPS form endpoint has been configured. Set the `content` attribute of the `form-endpoint` meta tag in `index.html` to your own verified endpoint (for example, a separate Formspree form). The endpoint must accept JSON POST requests from the public site's origin. Only submit to a service you control; configure spam protection, retention, access permissions, privacy notice and unsubscribe handling before enabling it. The page sends name, email, role, consent and language only. No data is stored locally except language preference. No Klasenyo application database is used. Test successful and failed requests before launch.

## Deployment
Use an independent static hosting project connected ONLY to `kther448/klasenyo-website`, with no build step and the repository root as the publish directory. Add the custom domain in that hosting project and verify existing DNS records before changing anything. Never repoint existing application or email subdomains.
