# clegg.dev

Personal site of Thomas Clegg: a static page served at https://clegg.dev.

## Hosting

- **Cloudflare Pages**, project `clegg-dev`, deploys every push to `main`. There is no build step;
  the repo root is the site.
- **DNS** is on Cloudflare (DNSSEC on). `www.clegg.dev` redirects to the apex with a Cloudflare
  redirect rule. The domain is registered at GoDaddy.
- HSTS, TLS settings and HTTP/3 are Cloudflare zone settings; every other response header comes from
  [`_headers`](_headers).

## Files

| Path | What it is |
| --- | --- |
| `index.html`, `style.css`, `main.js` | Home page. `main.js` fills in live GitHub stars and NuGet downloads. |
| `privacy.html`, `privacy.css` | Privacy policy, served at `/privacy`. |
| `404.html` | Not-found page. Without it, Pages would answer unknown paths with the home page and a 200. |
| `_headers` | Security headers (CSP with Trusted Types, frame, referrer, permissions, COOP/CORP). |
| `fonts/` | Self-hosted Space Grotesk and IBM Plex Sans (latin subsets, SIL OFL 1.1; licences alongside). |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | Icons. |
| `.well-known/security.txt` | Security contact (RFC 9116). Renew `Expires` before 2027-11-24. |

## Rules that keep the security headers working

- **No inline `<script>` or `<style>`, and no `style=` attributes.** The CSP allows scripts and styles
  from this origin only; put code in `main.js` and styles in `style.css`.
- **No `innerHTML`** (or other HTML-string sinks) in scripts. Trusted Types is enforced; set text with
  `textContent`.
- **New third-party requests** (a fetch to another API, an image from another host) need their origin
  added to the matching CSP directive in `_headers` and in the page's `<meta>` CSP.
- Each page also has a `<meta>` CSP. Browsers enforce both it and the header, so a source has to be
  allowed in both.
- In the Cloudflare dashboard, leave **Email Obfuscation** and **Web Analytics** off. Both inject scripts
  that the CSP blocks; Email Obfuscation would also break the `mailto:` link.

## Local preview

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000. Locally `/privacy` needs the `.html` suffix; Pages serves it without.
