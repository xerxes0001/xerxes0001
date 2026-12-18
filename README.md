# Indraneel Rananaware

Second-year B.Tech Computer Engineering student in Pune. I build security tooling that keeps its data on the machine that produced it: Python for the analysis, Kotlin and C# when it has to run on a device.

## Open source

| Project | Change | State |
| --- | --- | --- |
| [OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp) | [#242](https://github.com/OWASP/legacy2mcp/pull/242) Salesforce connection guide, 402 lines, tested on a real org | merged |
| [OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp) | [#244](https://github.com/OWASP/legacy2mcp/pull/244) Next.js server actions found as POST entry points in `analyze` | merged |
| [OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp) | [#247](https://github.com/OWASP/legacy2mcp/pull/247) server action identity, and the whole directive prologue read | open |
| [DefectDojo](https://github.com/DefectDojo/django-DefectDojo) | [#17227](https://github.com/DefectDojo/django-DefectDojo/pull/17227) a malformed XML report answers 400, not 500 | open |
| [DefectDojo](https://github.com/DefectDojo/django-DefectDojo) | [#17228](https://github.com/DefectDojo/django-DefectDojo/pull/17228) CyberWatch CVEs imported with their affected products | open |
| [DefectDojo](https://github.com/DefectDojo/django-DefectDojo) | [#17229](https://github.com/DefectDojo/django-DefectDojo/pull/17229) a reimport refreshes the matched finding's occurrence count | open |
| [IntelOwl](https://github.com/intelowlproject/IntelOwl) | [#4260](https://github.com/intelowlproject/IntelOwl/pull/4260) export `docker/.env.start.test` so compose sees it | open |
| [IntelOwl](https://github.com/intelowlproject/IntelOwl) | [#4261](https://github.com/intelowlproject/IntelOwl/pull/4261) match every address inside a Spamhaus_DROP range | open |
| [fastify](https://github.com/fastify/fastify) | [#7400](https://github.com/fastify/fastify/pull/7400) send SharedArrayBuffer-backed TypedArrays as binary | open |
| [Hypothesis](https://github.com/HypothesisWorks/hypothesis) | [#5058](https://github.com/HypothesisWorks/hypothesis/pull/5058) tear down explain-phase monitoring when the last tracer exits | open |
| [capa-rules](https://github.com/mandiant/capa-rules) | [#1229](https://github.com/mandiant/capa-rules/pull/1229) stop reading PNG IDAT chunks as IDA references | open |

The Salesforce guide is the one that landed hardest: the maintainer who merged it called it "the most honest connection guide we have", and its two gaps became [#240](https://github.com/OWASP/legacy2mcp/issues/240) and [#241](https://github.com/OWASP/legacy2mcp/issues/241). The server-action work leaves `path` unset instead of inventing a URL, since a server action has none. Also filed: OWASP Nest [#6169](https://github.com/OWASP/Nest/issues/6169), `/api/v0/projects/` returning 500 for projects with no source timestamps.

## Projects

**[Hexa_Sentinel](https://github.com/xerxes0001/Hexa_Sentinel)**: a BGP hijack console for Indian networks, with a local detection pipeline behind it.

- React and Vite dashboard fed by live APNIC delegation data and RIPE RIS: incident feed, threat globe, attack heatmap, per-country history.
- Blast radius simulator that walks a modelled AS topology with Gao-Rexford export rules, to predict which networks would propagate a hijacked route.
- The preventive half: an RPKI gap scanner that audits monitored prefixes against live ROA coverage, a MANRS scorecard that scores only the one action it can actually measure, campaign detection across incidents, and generated countermeasures (ROA, RTBH, Flowspec, more-specific announcement) with CERT-In and ISP notification drafts.
- Local FastAPI service: scapy capture into a rolling 30-second window, an 80-feature vector, an ONNX classifier at a 0.85 threshold, then Llama 3.2 3B through Qualcomm AI Hub for the plain-language report. Falls back to a deterministic template, and to simulated capture, when the NPU, the model or Npcap is missing.
- Demo mode replays scripted incidents through the same components, so a stage demo does not depend on the venue wifi. 11 Vitest suites cover the engine, data and demo modules.

Built as a research prototype for the Qualcomm Snapdragon AI Lab Build and Present Challenge 2026. The latency and power numbers in its README are design targets, not measurements.

**[Krane](https://github.com/xerxes0001/Krane)**: one clipboard across phone and PC. Android app in Kotlin and Jetpack Compose, Windows app in WPF, and a small Node relay you host yourself. A six-character pair code joins the two, and text lands in the editor and the system clipboard on both ends. Since 0.1 it has picked up chunked file transfer over the same WebSocket, linked friends (a friend code per install, requests, direct text and file sends), and phone-to-phone transfers over a WebRTC data channel with DTLS, where the relay only carries the signaling and falls back to the encrypted relay path when a network blocks peer-to-peer. Automatic clipboard watching, real accounts and TLS are next.

**[Sentinel-X](https://github.com/xerxes0001/Sentinel-X)**: a privacy-first Android scanner, still at the design stage. The repo holds the docs and the Gradle scaffold for a Kotlin, Compose and Room app that reports MALICIOUS, RISKY or UNKNOWN instead of calling an unmatched file safe. The app source is not published yet.

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white) ![C%23](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

Python (FastAPI, scapy, onnxruntime, numpy, pandas), JavaScript with React and Vite, Kotlin and Jetpack Compose, C# and WPF, Node.

## Reach me

Open an issue on any repo above, or comment on one of those pull requests.
