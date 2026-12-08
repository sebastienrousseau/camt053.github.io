---
title: "Security: untrusted XML and signed releases | camt053"
description: "How camt053 handles untrusted bank XML, how its releases are signed and attested, how it is fuzzed, and how to report a vulnerability in it."
keywords: "camt053 security, defusedxml, XXE, signed releases, SLSA provenance, SBOM, vulnerability report"
author: "Sebastien Rousseau"
date: "2026-12-08"
layout: "page"
language: "en-GB"
hreflang: "en"
locale: "en_GB"
url: "https://camt053.com/security/"
permalink: "https://camt053.com/security/"
name: "camt053"
short_name: "camt053"
schema: "page"
changefreq: "monthly"
news_publication_date: "2026-12-08"
eyebrow: "Security"
headline: "Security: untrusted XML and signed releases"
subtitle: "Untrusted XML in, signed and attested releases out."
last_reviewed: "2026-12-08"
banner_alt: "camt053 logo"
item_pub_date: "Tue, 08 Dec 2026 08:00:00 +0000"
last_build_date: "Tue, 08 Dec 2026 08:00:00 +0000"
robots: "index, follow"
brand_name: 'camt053'
site_origin: 'https://camt053.com'
social_image: 'https://cloudcdn.pro/camt053/v1/logos/camt053.png'
social_image_alt: 'camt053 logo'
icon_url: 'https://cloudcdn.pro/camt053/v1/logos/camt053.svg'
touch_icon_url: 'https://cloudcdn.pro/camt053/v1/logos/camt053.png'
publisher_type: 'Person'
publisher_name: 'Sebastien Rousseau'
publisher_url: 'https://sebastienrousseau.com/'
app_id: 'camt053'
app_description: 'Python library, CLI and REST API that read ISO 20022 camt.052, camt.053 and camt.054 bank statements, find entries by return reason code and generate reversing entries validated against the official ISO 20022 XSD.'
app_language: 'Python'
app_license: '["https://www.apache.org/licenses/LICENSE-2.0", "https://opensource.org/licenses/MIT"]'
repo_url: 'https://github.com/sebastienrousseau/camt053'
package_url: 'https://pypi.org/project/camt053/'
package_label: 'PyPI'
repo_label: 'GitHub'
footer_status: 'Open source · Apache-2.0 or MIT'
copyright_year: '2026'
copyright_url: 'https://sebastienrousseau.com/'
copyright_holder: 'Sebastien Rousseau'
licence_note: 'Dual-licensed Apache-2.0 / MIT.'
bookmark_key: 'camt053:bookmarks'
---
## Untrusted input

camt053 is the entry point for untrusted XML from banks for every member
of the suite. Parsing uses `defusedxml`, which neutralises XXE and
billion-laughs attacks. A pre-flight guard enforces a byte cap and refuses
inline DOCTYPE and ENTITY declarations, the REST API caps request bodies,
and output paths are traversal-checked. The optional `lxml` fast path uses
a hardened parser: no entity expansion, no DTD loading, no network.

## Releases

Releases are published to PyPI by Trusted Publishing from a signed tag,
with SLSA build provenance, PEP 740 attestations, sigstore signatures, and
CycloneDX and SPDX SBOMs.

## Testing

The parser is fuzzed by ClusterFuzzLite on every code change. The test
suite holds 100% line and branch coverage, and the code is type-checked
with mypy in strict mode. The project holds the
[OpenSSF Best Practices](https://www.bestpractices.dev/projects/13373)
passing badge.

## Reporting a vulnerability

Report a vulnerability privately through
[GitHub security advisories](https://github.com/sebastienrousseau/camt053/security/advisories/new),
as described in the project's
[security policy](https://github.com/sebastienrousseau/camt053/security/policy).
