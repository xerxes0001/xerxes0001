# Indraneel Rananaware

Security tooling and local-first software. Python for the analysis, Kotlin and C# when it has to run on a device.

Second-year B.Tech Computer Engineering student in Pune. Most of what I build keeps security data on the machine that produced it.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white) ![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

## Open pull requests

Eight open, none merged yet. This is the work in review right now, newest first.

**[DefectDojo](https://github.com/DefectDojo/django-DefectDojo)** - vulnerability management

- **[#17228](https://github.com/DefectDojo/django-DefectDojo/pull/17228)** `fix(cyberwatch)` - the Cyberwatch parser never imported a CVE that lists affected products: `collect_products_data()` writes `locations` but then adds to `p_data["endpoints"]`, so any CVE with `updates_assets` died with a `KeyError`. Also stops marking findings mitigated at import time when the CVE lists no products.
- **[#17227](https://github.com/DefectDojo/django-DefectDojo/pull/17227)** `fix(importers)` - a truncated XML report is user input, but `ParseError` is a `SyntaxError`, not a `ValueError`, so it escaped the importer and the import API answered 500. It now returns 400 with the parser's message.

**[IntelOwl](https://github.com/intelowlproject/IntelOwl)** - threat intelligence at scale

- **[#4261](https://github.com/intelowlproject/IntelOwl/pull/4261)** `fix(analyzers)` - `Spamhaus_DROP` only matched the first address of a listed range: `bisect_left` plus an early `break` skipped every network that starts before the IP. Switched to `bisect_right` so the whole candidate slice is scanned.
- **[#4260](https://github.com/intelowlproject/IntelOwl/pull/4260)** `fix(start)` - `docker/.env.start.test` was sourced without `set -a`, so `REPO_DOWNLOADER_ENABLED` never reached compose and `./start test build` stalled on network downloads. Wrapped the source in `set -a` / `set +a`.

**[Hypothesis](https://github.com/HypothesisWorks/hypothesis)** - property-based testing for Python

- **[#5058](https://github.com/HypothesisWorks/hypothesis/pull/5058)** - the explain phase left its local `LINE` events armed on every code object it touched, and on 3.12/3.13 CPython skips other tools' `INSTRUCTION` events at an instruction whose `LINE` callback returned `DISABLE`. A debugger or CrossHair could go deaf for the rest of the process. The events are now tracked in a `WeakSet` and torn down when the last tracer exits.

**[legacy2mcp](https://github.com/OWASP/legacy2mcp)** - turning legacy codebases into MCP servers

- **[#244](https://github.com/OWASP/legacy2mcp/pull/244)** `feat(analyze)` - a Next.js module whose first statement is `"use server"` is a server-action module, and `analyze` only knew about route files. It now emits a POST entry point per exported async function, so server actions stop being invisible to the report.
- **[#242](https://github.com/OWASP/legacy2mcp/pull/242)** `docs` - a guide for connecting Salesforce orgs through the existing SOAP and REST adapters: per-org WSDL, no OpenAPI document, and the service address that moves after login. Tested against a Winter '27 Developer Edition org.

**[capa-rules](https://github.com/mandiant/capa-rules)** - detection rules for capa

- **[#1229](https://github.com/mandiant/capa-rules/pull/1229)** - `/\bida[gqtuw]?(\.exe)?$/i` also matched the PNG `IDAT` chunk, so a PE with an embedded PNG resource was flagged as referencing IDA Pro. The four-character names are now exact strings and the regex keeps the `.exe` filenames.

## Projects

**[Hexa_Sentinel](https://github.com/xerxes0001/Hexa_Sentinel)** - network telemetry that stays on the machine. FastAPI backend, scapy and pyshark capture into a rolling 30-second window, an 80-feature vector scored by a quantized ONNX classifier, and a React dashboard for what it flags. Research prototype: the README's latency and accuracy figures are design targets, not measurements.

**[Krane](https://github.com/xerxes0001/Krane)** - one clipboard across phone and PC. Android app in Jetpack Compose, Windows app in WPF, and a small Node relay you host yourself. Text sync works end to end today; file transfer is in progress.

**[Sentinel-X](https://github.com/xerxes0001/Sentinel-X)** - a privacy-first Android security scanner in Kotlin, Compose and Room, with Python tools for APK inspection and signed threat-indicator bundles. The repo currently holds the design docs and the Gradle scaffold; the app source is not published yet.

## Stack

Python (FastAPI, scapy, pyshark, onnxruntime, pandas, numpy) · Kotlin and Jetpack Compose · C# and WPF · JavaScript, React, Node

## Reach me

Open an issue on any repo above, or comment on one of the pull requests. Both reach me.
