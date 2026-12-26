# Security hardening (soul-pathways.com)

The site is a static export on GitHub Pages, which cannot set custom HTTP
response headers or DNS records. What lives in the repo vs. what must be done
at DNS / a CDN:

## In the repo
- `public/.well-known/security.txt` – vulnerability contact (renew `Expires` yearly).
- Leaflet (unpkg) is loaded with Subresource Integrity hashes in `pages/index.js`.
- `pages/index.js` emits a CSP `<meta>` (production only) and a `referrer` meta.
  Note `frame-ancestors` is ignored in a meta tag.
- `public/_headers` holds the full header set. GitHub Pages ignores it; it is used
  as-is if the site moves to Cloudflare Pages / Netlify.

## DNS (set at your DNS provider)
GitHub Pages issues certificates via Let's Encrypt.
```
CAA    @        0 issue "letsencrypt.org"
CAA    @        0 issuewild ";"
TXT    _dmarc   "v=DMARC1; p=quarantine; rua=mailto:yonina@soul-pathways.com"
```
Check the rua reports for a couple of weeks, then move to `p=reject`.

## HTTP headers (X-Frame-Options, HSTS, COOP, Permissions-Policy, nosniff, real CSP)
GitHub Pages cannot send these. Put Cloudflare (free) in front of the domain and
add them as a Transform Rule (Modify Response Header) using `public/_headers` as
the source, or host on Cloudflare Pages/Netlify where `_headers` works natively.
GitHub Pages always sends `Access-Control-Allow-Origin: *`; it is harmless here
because the site is fully public and has no user-specific content. Override/remove
it in the same Cloudflare rule if you want the scanner finding gone.

## Google Fonts and SRI
The Google Fonts stylesheet is dynamic (varies per browser), so a fixed SRI hash
would break it. To clear that finding, self-host the fonts under `public/`.
