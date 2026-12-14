# Deploying loveistheanswer.to

## Where things stand (checked Dec 14 2026)

- The old Namecheap shared hosting for loveistheanswer.to was cancelled on Apr 14 2026.
- The domain still points at the old shared host (198.54.115.175), which serves a
  certificate for another name, so browsers show a TLS warning.
- Mail for the domain runs on Namecheap Private Email (MX `mx1/mx2.privateemail.com`).
  **Do not touch the MX, SPF, DKIM or DMARC records** when changing DNS.
- `hello@loveistheanswer.to` (the site's contact link) bounces: the mailbox does not exist.
  Create it (or an alias to `love@`) in Private Email, or change the link.

## Hosting: GitHub Pages

The repo is public, so GitHub Pages hosts it free, with an automatic
Let's Encrypt certificate. `.github/workflows/pages.yml` publishes
`index.html`, `css/`, `js/` and `assets/` on every push to `main`.
Only the site files are published, not the docs or CI files.

Self-hosted alternative: serve the same files with Caddy on the nu cloud VPS
(Caddy gets the certificate automatically). Same DNS idea, pointed at the VPS IP.

## Going live

1. **Repo settings**: Settings > Pages > Build and deployment > Source: **GitHub Actions**.
2. **Custom domain**: Settings > Pages > Custom domain: `loveistheanswer.to`.
3. **Verify the domain** (stops anyone else claiming it on Pages):
   GitHub account or org settings > Pages > Add a domain, then add the TXT record it shows.
4. **DNS at Namecheap** (Domain List > loveistheanswer.to > Advanced DNS).
   Remove the old `@` and `www` records that point to 198.54.115.175, then add:

   | Type  | Host | Value                       |
   |-------|------|-----------------------------|
   | A     | @    | 185.199.108.153             |
   | A     | @    | 185.199.109.153             |
   | A     | @    | 185.199.110.153             |
   | A     | @    | 185.199.111.153             |
   | AAAA  | @    | 2606:50c0:8000::153         |
   | AAAA  | @    | 2606:50c0:8001::153         |
   | AAAA  | @    | 2606:50c0:8002::153         |
   | AAAA  | @    | 2606:50c0:8003::153         |
   | CNAME | www  | lov3isth3answ3r.github.io.  |

5. Once GitHub shows the DNS check as passed, tick **Enforce HTTPS**.
6. Check: `https://loveistheanswer.to` and `https://www.loveistheanswer.to`
   load with no certificate warning.
