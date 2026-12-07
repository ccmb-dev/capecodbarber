# capecodbarber.com — Cape Cod Mobile Barbering

A simple static site, hosted free on GitHub Pages. Domain at Porkbun (~$11/yr).
Email (noah@capecodbarber.com) stays on Google Workspace and is NOT part of this repo.

## What goes in the GitHub repo

Upload these:

| File / folder | What it is |
|---|---|
| `index.html` | The whole site (one page) |
| `styles.css` | The styling |
| `images/` | Logo, favicon and the 5 web-sized photos |
| `about-me/`, `housecalls/`, `weddings/` | Tiny redirect pages so the old Squarespace links still work |
| `404.html` | "Page not found" — sends people back to the home page |

Do NOT upload: `website images/` (full-size originals — keep as your backup), `preview/`
(scratch copies, safe to delete), or `switch-day/` (see below).

## Step 1 — Publish and preview (any time)

1. New public repo on GitHub, e.g. `capecodbarber`. Upload the files above.
2. Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save.
3. Preview at `https://<your-username>.github.io/capecodbarber/`.
   (The 404 page's "home" link only works properly once the real domain is connected.)

## Step 2 — Move the domain to Porkbun (by mid-April 2027; it expires May 26, 2027)

1. BEFORE anything else: in Squarespace → Domains → capecodbarber.com → DNS,
   take a screenshot of every record. (Backup of the list below.)
2. Squarespace → Domains → capecodbarber.com: turn OFF Domain Lock, request the transfer code.
3. Porkbun → Transfer → enter capecodbarber.com + the code → pay (~$11, adds a year).
4. Wait for it to complete (can take up to ~15 days). Email keeps working meanwhile.

## Step 3 — Switch day (once the domain shows up in Porkbun)

In Porkbun → DNS for capecodbarber.com, delete Porkbun's default/parking records,
then add ALL of these. The email ones come first — they keep noah@capecodbarber.com working.

### Email (Google Workspace) — copied from the live settings on Dec 7, 2026

| Type | Host | Answer / value | Priority |
|---|---|---|---|
| MX | (blank) | aspmx.l.google.com | 1 |
| MX | (blank) | alt1.aspmx.l.google.com | 5 |
| MX | (blank) | alt2.aspmx.l.google.com | 5 |
| MX | (blank) | alt3.aspmx.l.google.com | 10 |
| MX | (blank) | alt4.aspmx.l.google.com | 10 |
| TXT | (blank) | `v=spf1 include:_spf.google.com ~all` | |
| TXT | (blank) | `google-site-verification=bCmGFaHz6H04aPxftq6Heribq_Mhlilk1KI6wcKO2Bc` | |
| TXT | (blank) | `google-site-verification=oFJHFwI6kJcllqpSx3UsaosdLZzo5UctxCXRgTS2XC0` | |
| TXT | google._domainkey | (DKIM key — see below) | |
| TXT | _dmarc | `v=DMARC1; p=none; rua=mailto:noah@capecodbarber.com` (new, optional, helps deliverability) | |

DKIM value (paste as one line, exactly):

```
v=DKIM1; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAvBbsbJfuHNg0Dvl+9AW3I4LqSERuBg87i3T++jyCyrqoc0XuJm2nRLyheN4t5ulBtjGOyJhD5rfIrn6P0/sFgIp6T4oavV0qYQhjv4pQ4FEUYJmzb1MkZH0Ptnwc1RuDniyD9f4sc4gbV8XNaTW9QCeETYvd+JVrP6F8jxjwmuxalirE4QKAQOHwvIaWn5AkI4lkEKWZ8K/UOVZU1eZHLGBgt+lLIzb+/jSqbY+DG4I6+1klPpARWBDBN/StFwt0gx9s2TMvHBLboe/im1EVcsLKql7rFq02tj8PjMLTpCMPw6ZQ+bTLN9RNXUE6l3ruVm+YL5LdTVPg0lrk7VoawwIDAQAB
```

(If this ever doesn't match, Google Admin → Apps → Gmail → Authenticate email shows the current key.)

### Website (GitHub Pages)

| Type | Host | Answer |
|---|---|---|
| A | (blank) | 185.199.108.153 |
| A | (blank) | 185.199.109.153 |
| A | (blank) | 185.199.110.153 |
| A | (blank) | 185.199.111.153 |
| CNAME | www | `<your-username>.github.io` |

Then:
1. Check the domain's nameservers in Porkbun. If they still show Squarespace/Google
   (ns-cloud-…googledomains.com), switch them to Porkbun's defaults NOW — after the records
   above are already entered, so email moves over with no gap.
2. Upload `switch-day/CNAME` to the ROOT of the repo (not in a folder). Or type
   `capecodbarber.com` under Settings → Pages → Custom domain — same effect.
3. Once GitHub says the DNS check passed, tick "Enforce HTTPS".
4. Test: send an email TO noah@capecodbarber.com from another account, and reply FROM it.
5. Only after the site and email both work: cancel the Squarespace *website* subscription.
   (Google Workspace is billed separately — cancelling the site does not touch it.)

## Later

- Workspace renews in June ($84/yr). Keep billing via Squarespace, or cancel it there to
  hand the same account to Google and set up billing with Google. Same inbox either way.
- capecodmobilebarbering.com: Porkbun → URL forwarding → https://capecodbarber.com (permanent),
  and remove that domain from the directory repo's Pages settings.
