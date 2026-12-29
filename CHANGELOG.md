# Changelog

All notable changes to camt053.com are documented here. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- The Cloudflare Workers say what they are: `camt053` is now `camt053-site` and
  `camt053-preview` is now `camt053-site-preview`. The route and the site are
  unchanged.

## [0.0.2]

### Added

- The camt053.com product site, built with ssg 0.0.77 on the Statement
  theme (`themes/statement`, derived from the pain001.com theme; the
  site's product copy is in page front matter): a home page, Get started,
  Features, What is camt.053?, the suite, Documentation, Security,
  Accessibility and Privacy pages, and a 404 page served with a 404
  status.
- Hosting on Cloudflare Workers static assets: `camt053-preview` on
  workers.dev for feature branches and `camt053` on `camt053.com/*` from
  `main`, held back until `CAMT053_APEX_CUTOVER` is `true` so the apex
  keeps serving the library's documentation until it has moved to
  docs.camt053.com.
- Build checks: colour-token contrast, ssg's quality gate and audit,
  fragment and SRI checks, and canonical URL checks; CodeQL and
  Dependabot for the workflows' actions.

## [0.0.1]

### Added

- The repository: README, licences and VERSION.
