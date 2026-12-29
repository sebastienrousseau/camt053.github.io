<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# camt053.com Website Runbook

Domain: camt053.com · Repository: sebastienrousseau/camt053.github.io ·
Worker: camt053
Last verified: 2026-12-08

Part 2 of `WEBSITE-STANDARD.md` with the placeholders filled:
{{SITE}} camt053.com, {{OUTPUT_DIR}} `public`, {{CONTACT}}
<https://github.com/sebastienrousseau/camt053/security/advisories/new>,
{{POLICY_URL}} <https://github.com/sebastienrousseau/camt053/security/policy>,
{{RETIRED}} none on this site (see section 2). camt053.com served the
library's Sphinx manual from GitHub Pages until this site; the manual
moves to docs.camt053.com (Worker `camt053-docs`, from
sebastienrousseau/camt053) before this site takes the apex.

## 1. Hosting and deploy

- [x] Workers named by product and type
  (2026-12-29: `camt053` is now `camt053-site` and `camt053-preview` is now
  `camt053-site-preview`; earlier entries use the old names.)
- [x] wrangler config: preview and env.production, route camt053.com/*
  (2026-12-08: `wrangler.jsonc`, `camt053-preview` with workers_dev,
  `env.production` `camt053` with route `camt053.com/*`, zone
  `camt053.com`; `wrangler deploy --dry-run` for both returned
  "--dry-run: exiting now" with the ASSETS binding.)
- [x] not_found_handling 404-page; html_handling auto-trailing-slash
  (2026-12-08: `wrangler.jsonc`; `worker/notFound.js` answers /404 with
  404.)
- [x] Deploy workflow: preview on pull requests, production from main
  (2026-12-08: `deploy-cloudflare.yml`: dry run on pull requests, preview
  on `feat/**` pushes, production from `main` gated on the
  `CAMT053_APEX_CUTOVER` variable.)
- [ ] Deploy token created by the owner and stored as a secret.
  Pending: owner runs `/tmp/camt053.github.io/set-secrets.sh`.
- [x] GitHub Pages kept as fallback until one release has shipped.
  Not applicable: this repository never published to GitHub Pages; the
  previous apex origin is the library repository's Pages site, retired
  only after this site serves the apex from its Worker.

## 2. Cloudflare zone

- [ ] DNSSEC on, DS at registrar, AD returned. Pending: owner zone script.
- [ ] Apex and www proxied; verification records DNS-only. Pending: owner
  zone script. (2026-12-08: apex and www resolve to Cloudflare proxy
  addresses 104.21.2.46 and 172.67.152.133.)
- [ ] SPF -all, DMARC reject, null MX, empty DKIM. Pending: owner zone
  script.
- [ ] CAA. Pending: owner zone script.
- [ ] Full (strict), TLS >= 1.2, TLS 1.3, Always HTTPS, HTTPS rewrites.
  Pending: owner zone script.
- [ ] HSTS 12 months, includeSubDomains, preload; preload list submitted.
  Pending: owner zone script.
- [x] Redirect 1: retired paths, ordered first. Not applicable: no
  retired paths. The manual's old apex URLs (for example `/api.html`)
  now live on docs.camt053.com; whether to redirect them is the owner's
  decision, recorded in the log.
- [ ] Redirect 2: www to apex, one hop, both schemes. Pending: owner zone
  script.
- [ ] Redirect 3: /index.html to directory. Pending: owner zone script.
- [ ] Redirect 4: trailing slash. Pending: owner zone script.
- [ ] Security headers rule, CSP covering every third-party host (the
  pages use only cloudcdn.pro, for images). Pending: owner zone script.
- [ ] Cache rule for fingerprinted assets. Pending: owner zone script.
- [ ] WAF managed rules and the scanner/method block rule. Pending: owner
  zone script.
- [ ] Rate limit, log read after one week. Pending: owner zone script.
- [ ] Bot Fight Mode off, no AI-crawler block, Email Obfuscation off.
  Pending: owner zone script.
- [x] security.txt: Contact, Policy, Expires (2026-12-08: the build
  publishes `/.well-known/security.txt` and `/security.txt` with
  Contact, Expires 2027-12-31, Preferred-Languages, Canonical and
  Policy.)

## 3. Build

- [x] ssg at the latest release, pinned in mise (2026-12-08: latest
  release v0.0.77; `mise.toml` `"cargo:ssg" = "0.0.77"`; CI downloads
  the v0.0.77 musl archive and checks SHA-256
  4e2633b0eb55bdfeac9f585e1b1f32a8f5d4b12fcf6eaaa36593982db5a55452.)
- [x] Post-build script idempotent; drops unpublished outputs
  (2026-12-08: `scripts/post-build.py` and `scripts/prune-output.py`
  run from `make build` on a fresh `public/`; nested sitemaps, the news
  sitemap and the CNAME are removed.)
- [x] No development host in the output (2026-12-08: `check-seo.py`
  reported 0 problems; `grep -rl 127.0.0.1\|localhost public` found
  none.)

## 4. Pages and SEO

- [x] Canonical, og:url, hreflang, sitemap and links use /x/ (2026-12-08:
  `check-seo.py`: 0 problems.)
- [x] Titles <= 60, descriptions 110 to 160, unique (2026-12-08: checked
  for every indexable page when the pages were written.)
- [x] One h1 per page (2026-12-08: one `<h1` in each of the 10 built
  pages.)
- [x] noindex on 404, thank-you and retired pages; not in the sitemap
  (2026-12-08: `404.html` carries `noindex, follow`; the sitemap lists
  9 pages, not the 404.)
- [x] JSON-LD valid (2026-12-08: `ssg audit` jsonld gate OK.)
- [x] llms.txt (2026-12-08: written by `post-build.py` from the sitemap.)
- [ ] Every external link 200; forms post to real endpoints. Pending:
  docs.camt053.com links resolve once the docs Worker is live (no DNS
  record yet). The site has no forms.
- [x] Image alt, width and height; social cards (2026-12-08: the only
  images are the logo from cloudcdn.pro as favicon and social card;
  `ssg audit` images gate OK.)

## 5. Search consoles

- [ ] Google Search Console verified; sitemap submitted; old ones
  removed. Pending: owner, after the apex cutover.
- [ ] Bing Webmaster Tools verified; sitemap submitted. Pending: owner.
- [ ] Ahrefs Webmaster Tools verified; site audit run. Pending: owner.
- [ ] Fixed issues sent for validation after the release. Pending: owner.

## 6. Release

- [ ] feat/v0.0.2 pull request, preview checked, merged by the owner.
  Pending: the Cloudflare secrets (preview) and the docs move.

## 7. Verification (live domain, after deploy)

- [ ] Every check in WEBSITE-STANDARD.md section 7 passes. Pending: the
  apex cutover.

## Log

- 2026-12-08: repository created; site built with ssg 0.0.77 on the
  camt053 theme; `make build` passes locally (contrast CLEAN, quality
  gate 10/10, `ssg audit` no error, check-seo 0 problems). camt053.com
  still serves the library's Sphinx manual from GitHub Pages
  (`x-github-request-id` present). docs.camt053.com and doc.camt053.com
  have no DNS records.
