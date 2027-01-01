# Deploying loveistheanswer.to

The page is static files served by Caddy on our VPS, SOUL. Caddy gets and renews the HTTPS certificate by itself.

This repo is public: keep the server's IP address, SSH port and keys out of it. The commands below use `soul`, an entry in your own `~/.ssh/config`.

## Where things stand (checked Dec 14 2026)

- The old Namecheap shared hosting was cancelled on Apr 14 2026. The domain still points at it, so browsers show a certificate warning.
- Mail for the domain runs on Namecheap Private Email. **Do not touch the MX, SPF, DKIM or DMARC records** when changing DNS.
- `hello@loveistheanswer.to`, the site's contact link, bounces: the mailbox does not exist. Create it, or an alias to `love@`, in Private Email, or change the link.

## Set up once

1. On SOUL, make the site folder, owned by the user you deploy as:

   ```bash
   sudo install -d -o "$USER" /srv/www/loveistheanswer.to /srv/www/loveistheanswer.to/releases
   ```

2. Deploy the page (next section), so there is something to serve.
3. Copy `deploy/loveistheanswer.to.caddy` to `/etc/caddy/sites/` on SOUL. `/etc/caddy/Caddyfile` must contain `import /etc/caddy/sites/*.caddy`.
4. At Namecheap (Domain List > loveistheanswer.to > Advanced DNS), remove the `@` and `www` records that point to the old host, then add an A record for each with SOUL's IPv4 address. Add AAAA records only if SOUL answers on IPv6.
5. Once DNS has changed, load the site:

   ```bash
   sudo caddy validate --config /etc/caddy/Caddyfile && sudo systemctl reload caddy
   ```

6. Check that `https://loveistheanswer.to` loads without a warning and that `www` redirects to it.

## Deploy

From PowerShell 7.4 or later, in this repo. It publishes what is on `main`, not your working copy:

```powershell
git fetch origin
$id = Get-Date -Format yyyyMMdd-HHmmss
git archive origin/main index.html css js assets |
    ssh soul "set -e; cd /srv/www/loveistheanswer.to; mkdir releases/$id; tar -x -C releases/$id; test -f releases/$id/index.html; ln -sfn releases/$id next; mv -Tf next current"
```

The new version goes live in one step, and only if the upload worked.

## Roll back

```bash
ssh soul "cd /srv/www/loveistheanswer.to && ls releases"
ssh soul "cd /srv/www/loveistheanswer.to && ln -sfn releases/<older one> next && mv -Tf next current"
```
