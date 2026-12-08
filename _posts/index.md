---
title: "camt053: ISO 20022 camt.053 statements in Python"
description: "Parse ISO 20022 camt.053, camt.052 and camt.054 bank statements, find entries by return reason code, and generate validated reversing entries."
keywords: "camt053, camt.053, ISO 20022, bank statement parser, reversing entry, AC04, camt.052, camt.054, Python"
author: "Sebastien Rousseau"
date: "2026-12-08"
layout: "index"
language: "en-GB"
hreflang: "en"
locale: "en_GB"
url: "https://camt053.com/"
permalink: "https://camt053.com/"
name: "camt053"
short_name: "camt053"
schema: "page"
changefreq: "weekly"
news_publication_date: "2026-12-08"
eyebrow: "ISO 20022 bank statements"
headline: "camt053: ISO 20022 camt.053 statements in Python"
subtitle: "Read camt.053 statements and reverse returned entries."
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
hero_eyebrow: 'ISO 20022 bank statements in Python'
hero_title: 'Read camt.053 statements.'
hero_title_muted: 'Reverse returned entries.'
hero_lead: 'camt053 parses ISO 20022 camt.053, camt.052 and camt.054 files, finds the entries returned with a given reason code such as AC04, and generates the reversing entry, validated against the official ISO 20022 schema.'
install_command: 'python -m pip install camt053'
spec_line: 'Python 3.11+ · Library · CLI · REST API · Apache-2.0 or MIT'
dev_eyebrow: 'From the command line'
dev_title: 'Find the return.'
dev_title_muted: 'Generate its reversal.'
dev_lead: 'The CLI and the Python API call the same <code>camt053.services</code> facade. <code>parse</code>, <code>entries</code>, <code>reverse</code> and <code>validate</code> also read from stdin with <code>-i -</code>.'
cmd1_name: 'entries'
cmd1_label: '# The entries returned AC04 (closed account)'
cmd1: '<span class="syn-variable">camt053</span> entries -i statement.xml -r <span class="syn-string">AC04</span>'
cmd2_name: 'reverse'
cmd2_label: '# The reversing entry for them'
cmd2: '<span class="syn-variable">camt053</span> reverse -i statement.xml -r <span class="syn-string">AC04</span> -o reversal.xml'
cmd3_name: 'validate'
cmd3_label: '# Checked against the ISO 20022 XSD'
cmd3: '<span class="syn-variable">camt053</span> validate -i reversal.xml'
cap_eyebrow: 'What it does'
cap_title: 'Parse, filter, reverse, validate.'
cap1_eyebrow: 'Parse'
cap1_title: 'Every camt.05x revision'
cap1_body: 'camt.052, camt.053 and camt.054, from <code>.001.01</code> to <code>.001.14</code>, read into a typed, JSON-serialisable model. Parsing is namespace-agnostic.'
cap2_eyebrow: 'Filter'
cap2_title: 'By reason, status, date and amount'
cap2_body: 'Select booked entries by ISO return reason code (AC04, AC06, MD07 and others), status, booking-date range and amount range, then export them as CSV or JSON.'
cap3_eyebrow: 'Reverse'
cap3_title: 'One call, validated output'
cap3_body: 'A <code>camt.053.001.14</code> reversing entry with the credit/debit indicator flipped, <code>RvslInd</code> set and the return reason carried. A reversal that does not validate is never returned.'
cap4_eyebrow: 'Validate'
cap4_title: 'Against the official XSDs'
cap4_body: 'Inbound and generated documents are checked against the ISO 20022 schemas bundled with the package, detected from the document&rsquo;s namespace.'
cap5_eyebrow: 'Readiness'
cap5_title: 'CBPR+ pre-flight'
cap5_body: '<code>check_cbpr_readiness</code> runs the CBPR+ November 2026 pre-flight on a statement, and opt-in SWIFT X charset cleansing transliterates the name and narrative fields of a reversal.'
cap6_eyebrow: 'Untrusted input'
cap6_title: 'Safe by default'
cap6_body: 'XML is parsed with <code>defusedxml</code>; a pre-flight guard caps the size and refuses inline DOCTYPE and ENTITY declarations; output paths are traversal-checked.'
suite_title: 'Six packages.'
suite_title_muted: 'One version.'
suite_lead: 'Every member calls the core&rsquo;s <code>camt053.services</code> facade and ships the core&rsquo;s version number.'
suite1_eyebrow: 'Core'
suite1_name: 'camt053'
suite1_body: 'The library, the Click CLI and the FastAPI REST API.'
suite1_url: 'https://pypi.org/project/camt053/'
suite1_link: 'camt053 on PyPI'
suite2_eyebrow: 'AI agents'
suite2_name: 'camt053-mcp'
suite2_body: 'A Model Context Protocol server exposing the library as agent tools.'
suite2_url: 'https://github.com/sebastienrousseau/camt053-mcp'
suite2_link: 'camt053-mcp on GitHub'
suite3_eyebrow: 'Editors'
suite3_name: 'camt053-lsp'
suite3_body: 'A Language Server Protocol server for reversing-entry data files.'
suite3_url: 'https://github.com/sebastienrousseau/camt053-lsp'
suite3_link: 'camt053-lsp on GitHub'
suite_cta: 'The MT940 and MT942 loaders and the Excel writer'
---
camt053 is an open-source Python library, CLI and REST API for ISO 20022
Bank-to-Customer cash management messages. It reads the statements a bank
sends (camt.053), the intraday reports (camt.052) and the debit and credit
notifications (camt.054), and it turns a returned payment into the
reversing entry your books need.

It is the core of a suite of six packages that release together at one
version, dual-licensed Apache-2.0 or MIT. For outbound payment files, use
its sibling [pain001](https://pain001.com/).
