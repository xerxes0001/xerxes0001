# Indraneel Rananaware

Second-year B.Tech Computer Engineering student in Pune. I build security tooling that keeps its data on the machine that produced it: Python for the analysis, Kotlin and C# when it has to run on a device.

## Merged upstream: OWASP legacy2mcp

[legacy2mcp](https://github.com/OWASP/legacy2mcp) turns legacy enterprise systems into MCP servers. Two of my pull requests are in `main`.

**[#242](https://github.com/OWASP/legacy2mcp/pull/242), the Salesforce connection guide.** [docs/connecting/salesforce.md](https://github.com/OWASP/legacy2mcp/blob/main/docs/connecting/salesforce.md), 402 lines. Salesforce is awkward for this project in three ways: the SOAP WSDL is generated per org, the REST API publishes no OpenAPI document, and the service address moves after login. The guide says what the code does with each one, tested against a Developer Edition org (Winter '27, API v62.0) with legacy2mcp 0.8.0, and says plainly what was not tested. The maintainer who merged it called it "the most honest connection guide we have". Its two gaps are filed as [#240](https://github.com/OWASP/legacy2mcp/issues/240) (no way to set the SOAP service address) and [#241](https://github.com/OWASP/legacy2mcp/issues/241) (`allow_write_operations: false` leaves nine state-changing SOAP operations exposed, `sendEmail` among them).

**[#244](https://github.com/OWASP/legacy2mcp/pull/244), Next.js server actions in `analyze`.** `analyze` only saw route files, so every server action was missing from the report. A module whose first statement is `"use server"` now yields one POST entry point per exported async function, with `path` left unset instead of inventing a URL, because a server action has none. [#247](https://github.com/OWASP/legacy2mcp/pull/247) is open with the two fixes the reviewer flagged as non-blocking: tools named after the action instead of `create` / `create_2`, and a refusal note that stops saying the method isn't concrete.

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

## Also in review upstream

Fixes open in other people's projects: DefectDojo (three importers: a malformed XML report answering 400 instead of 500, CyberWatch CVEs imported with their affected products, a reimport's occurrence count), IntelOwl (Spamhaus_DROP range matching, and a `docker/.env.start.test` export the compose file never saw), fastify (SharedArrayBuffer-backed TypedArrays sent as binary), Hypothesis (explain-phase monitoring not torn down when the last tracer exits), and mandiant capa-rules (a regex that read PNG IDAT chunks as IDA references). One issue in OWASP Nest: `/api/v0/projects/` returning 500 for projects with no source timestamps.

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white) ![C%23](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

Python (FastAPI, scapy, onnxruntime, numpy, pandas), JavaScript with React and Vite, Kotlin and Jetpack Compose, C# and WPF, Node.

## Reach me

Open an issue on any repo above, or comment on one of those pull requests.
