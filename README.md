# Indraneel Rananaware

Second-year B.Tech Computer Engineering student in Pune. I build security tooling that keeps its data on the machine that produced it: Python for the analysis, Kotlin and C# when it has to run on a device.

## Projects

**[Hexa_Sentinel](https://github.com/xerxes0001/Hexa_Sentinel)**: a BGP hijack console for Indian networks, with a local detection pipeline behind it.

- React and Vite dashboard fed by live APNIC delegation data and RIPE RIS: incident feed, threat globe, attack heatmap, per-country history.
- Blast radius simulator that walks a modelled AS topology with Gao-Rexford export rules, to predict which networks would propagate a hijacked route.
- The preventive half: an RPKI gap scanner that audits monitored prefixes against live ROA coverage, a MANRS scorecard that scores only the one action it can actually measure, campaign detection across incidents, and generated countermeasures (ROA, RTBH, Flowspec, more-specific announcement) with CERT-In and ISP notification drafts.
- Local FastAPI service: scapy capture into a rolling 30-second window, an 80-feature vector, an ONNX classifier at a 0.85 threshold, then Llama 3.2 3B through Qualcomm AI Hub for the plain-language report. Falls back to a deterministic template, and to simulated capture, when the NPU, the model or Npcap is missing.
- Demo mode replays scripted incidents through the same components, so a stage demo does not depend on the venue wifi. 11 Vitest suites cover the engine, data and demo modules.

Built as a research prototype for the Qualcomm Snapdragon AI Lab Build and Present Challenge 2026. The latency and power numbers in its README are design targets, not measurements.

**[Krane](https://github.com/xerxes0001/Krane)**: one clipboard across phone and PC. Android app in Kotlin and Jetpack Compose, Windows app in WPF, and a small Node relay you host yourself. Text sync works end to end today; file transfer is in progress.

**[Sentinel-X](https://github.com/xerxes0001/Sentinel-X)**: a privacy-first Android scanner, still at the design stage. The repo holds the docs and the Gradle scaffold for a Kotlin, Compose and Room app that reports MALICIOUS, RISKY or UNKNOWN instead of calling an unmatched file safe. The app source is not published yet.

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white) ![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

Python (FastAPI, scapy, onnxruntime, numpy, pandas), JavaScript with React and Vite, Kotlin and Jetpack Compose, C# and WPF, Node.

## Open source

Bug fixes sent upstream, open as pull requests: DefectDojo (vulnerability import parsers and their error handling), IntelOwl (analyzer range matching, the docker start script), Hypothesis (a CPython tracing teardown bug), OWASP legacy2mcp (Next.js server action detection, Salesforce connector docs) and mandiant capa-rules (a regex that read PNG IDAT chunks as IDA Pro references).

## Reach me

Open an issue on any repo above, or comment on one of those pull requests.
