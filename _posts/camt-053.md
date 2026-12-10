---
title: "What is camt.053? ISO 20022 statements | camt053"
description: "camt.053 is the ISO 20022 Bank To Customer Statement. The messages camt053 reads (camt.052, camt.053, camt.054) and the versions it supports."
keywords: "what is camt.053, camt.052, camt.054, ISO 20022 bank to customer statement, BkToCstmrStmt"
author: "Sebastien Rousseau"
date: "2026-12-08"
layout: "page"
language: "en-GB"
hreflang: "en"
locale: "en_GB"
url: "https://camt053.com/camt-053/"
permalink: "https://camt053.com/camt-053/"
name: "camt053"
short_name: "camt053"
schema: "page"
changefreq: "monthly"
news_publication_date: "2026-12-08"
eyebrow: "ISO 20022"
headline: "What is camt.053? ISO 20022 statements"
subtitle: "The Bank-to-Customer messages, and what camt053 does with each."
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
## Bank-to-Customer cash management

ISO 20022 defines three messages a bank sends its customer about an
account. camt053 reads all three:

| Message type | Name | camt053 |
| :--- | :--- | :--- |
| `camt.052.001.14` | Bank To Customer Account Report | read |
| `camt.053.001.14` | Bank To Customer Statement | read and reverse |
| `camt.054.001.14` | Bank To Customer Debit Credit Notification | read |

The parser reads every ISO version of these messages; the official XSDs
for `.001.01` to `.001.14` ship with the package.

## The shape of a statement

A camt.053 document holds a group header (`GrpHdr`) and one or more
statements (`Stmt`). Each statement names the account (`Acct`), carries
its balances (`Bal`) and lists its entries (`Ntry`): an amount, a
credit/debit indicator, a status such as `BOOK`, and transaction details.
A returned payment carries its return reason in `RtrInf`, for example
`AC04` (closed account).

## From return to reversal

When a credit is booked and then returned, the books need the opposite
entry. camt053 finds the entries with the return reason you name and
writes the reversing entry as a `camt.053.001.14` document, with the
credit/debit indicator flipped and `RvslInd` set, then validates it
against the official schema before returning it.
