---
title: "Get started with camt053 | camt053"
description: "Install camt053 from PyPI, parse a camt.053 statement, select the AC04 returns and generate the validated reversing entry in Python or the CLI."
keywords: "install camt053, camt053 quickstart, parse camt.053 python, generate reversing entry"
author: "Sebastien Rousseau"
date: "2026-12-08"
layout: "page"
language: "en-GB"
hreflang: "en"
locale: "en_GB"
url: "https://camt053.com/getting-started/"
permalink: "https://camt053.com/getting-started/"
name: "camt053"
short_name: "camt053"
schema: "page"
changefreq: "monthly"
news_publication_date: "2026-12-08"
eyebrow: "Get started"
headline: "Get started with camt053"
subtitle: "Install the package, parse a statement, generate a reversal."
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
## Install

camt053 needs Python 3.11 or newer. CI tests it on 3.11, 3.12, 3.13 and
3.14 on Linux, macOS and Windows. It needs no system libraries.

```sh
python -m pip install camt053
```

Three optional extras:

```sh
python -m pip install "camt053[api]"         # the REST API: FastAPI, uvicorn
python -m pip install "camt053[fast]"        # lxml for faster XSD validation
python -m pip install "camt053[telemetry]"   # OpenTelemetry API for spans and metrics
```

The base install parses, validates and generates without the web stack.
`fast` only changes speed: a document `lxml` accepts is one the pure-Python
validator accepts too.

## Parse a statement and reverse a return

```python
from camt053 import parse_statement, services

# statement_xml holds an incoming camt.053 document.
statement = parse_statement(statement_xml)
print(statement.account.identifier())
print(len(statement.entries))

# The entries returned AC04 (closed account).
ac04 = statement.entries_with_reason("AC04")

# The validated reversing entry: the original CRDT becomes DBIT.
reversal_xml = services.generate_reversal(statement_xml, reason_code="AC04")
```

## The same from the command line

```sh
camt053 entries -i statement.xml -r AC04                  # the AC04 entries
camt053 reverse -i statement.xml -r AC04 -o reversal.xml  # the reversing entry
camt053 validate -i reversal.xml                          # against the ISO XSD
```

`parse`, `entries`, `reverse` and `validate` accept `-i -` to read from
stdin. The other commands are `reasons`, `classify`, `message-types`,
`validate-id` and `check-cbpr-readiness`.

## Next steps

- The [10-minute quickstart](https://github.com/sebastienrousseau/camt053/blob/main/docs/quickstart.md)
  walks install, validate, parse and reverse with real commands and output.
- Twenty-seven runnable [examples](https://github.com/sebastienrousseau/camt053/tree/main/examples)
  are executed in CI.
- The [documentation](/documentation/) holds the user manual and the API
  reference.
