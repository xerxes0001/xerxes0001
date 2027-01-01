<h1 align="center"><b>Security Tooling Engineer · Python</b></h1>

<p align="center">
Pune, India · B.Tech Computer Engineering · local-first security tooling
</p>

<p align="center">
<a href="mailto:aurilxerxes001@gmail.com"><img src="./assets/buttons/contact.svg" alt="Contact me" /></a>
<a href="https://github.com/xerxes0001"><img src="./assets/buttons/github.svg" alt="GitHub" /></a>
<a href="https://nest.owasp.org/members/xerxes0001"><img src="./assets/buttons/owasp.svg" alt="OWASP" /></a>
<a href="https://github.com/xerxes0001"><img src="./assets/buttons/divider.svg" alt="" /></a>
<a href="https://github.com/xerxes0001"><img src="https://komarev.com/ghpvc/?username=xerxes0001&amp;label=Profile+views&amp;color=232323&amp;labelColor=F4F2EC&amp;style=flat-square" height="28" alt="Profile views" /></a>
</p>

Second-year B.Tech Computer Engineering student in Pune. I build security tooling that keeps its data on the machine that produced it: Python for the analysis, Kotlin and C# when it has to run on a device.

<p align="center">
<img align="top" src="./assets/profile/tab-open-source.svg" width="100%" alt="Open source" />
<a href="https://github.com/OWASP/legacy2mcp"><img align="top" src="./assets/profile/tile-owasp.svg" width="415" alt="OWASP legacy2mcp — merged Salesforce connection guide and server-action entry points" /></a><a href="https://github.com/DefectDojo/django-DefectDojo"><img align="top" src="./assets/profile/tile-defectdojo.svg" width="415" alt="DefectDojo — upstream security fixes" /></a>
<a href="https://github.com/intelowlproject/IntelOwl"><img align="top" src="./assets/profile/tile-intelowl.svg" width="415" alt="IntelOwl — threat intel fixes" /></a><a href="https://github.com/fastify/fastify"><img align="top" src="./assets/profile/tile-runtime.svg" width="415" alt="Runtime patches in fastify, Hypothesis and capa-rules" /></a>
</p>

| Project | Change | State |
| --- | --- | --- |
| [OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp) | [#242](https://github.com/OWASP/legacy2mcp/pull/242) Salesforce connection guide, 402 lines, tested on a real org | merged |
| [OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp) | [#244](https://github.com/OWASP/legacy2mcp/pull/244) Next.js server actions found as POST entry points in `analyze` | merged |
| [OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp) | [#247](https://github.com/OWASP/legacy2mcp/pull/247) server action identity, and the whole directive prologue read | merged |
| [OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp) | [#254](https://github.com/OWASP/legacy2mcp/pull/254) nine write verbs added to the write-verb prefix list, part 1 of #241 | merged |
| [OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp) | [#273](https://github.com/OWASP/legacy2mcp/pull/273) IBM MQ as a second broker on the `queue` adapter: read-only `browse_<queue>`, opt-in `put_<queue>` | landed via #274 |
| [OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp) | [#280](https://github.com/OWASP/legacy2mcp/pull/280) a Ruby analyzer for Rails and Sinatra: `routes.rb` and Sinatra verbs, `before_action` auth, ActiveRecord and Sidekiq effects (merged in the #285 batch) | merged |
| [OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp) | [#282](https://github.com/OWASP/legacy2mcp/pull/282) a Scala analyzer for Play, Akka HTTP and Pekko: `conf/routes` and the directive DSL, action builders as auth, Slick and Doobie effects (merged in the #285 batch) | merged |
| [OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp) | [#286](https://github.com/OWASP/legacy2mcp/pull/286) a Perl analyzer for CGI, Mojolicious, Dancer2 and Catalyst: routes, request inputs, DBI/DBIx::Class, HTTP, email, file and auth effects | merged |
| [OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp) | [#301](https://github.com/OWASP/legacy2mcp/pull/301) a ColdFusion analyzer for CFML pages and components: a tag scanner for `.cfm` templates and remote `<cffunction>` methods, a second scanner for `<cfscript>` blocks and script-written components, and ColdBox handler actions | merged |
| [OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp) | [#324](https://github.com/OWASP/legacy2mcp/pull/324) a VB.NET analyzer for ASP.NET MVC and WebForms, with the .NET side effects it can see | merged |
| [OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp) | [#469](https://github.com/OWASP/legacy2mcp/pull/469) property tests for the four JSON Schema converters (XSD, SQL, protobuf, CQL), generating inputs instead of checking the same hand-picked ones | merged |
| [DefectDojo](https://github.com/DefectDojo/django-DefectDojo) | [#17227](https://github.com/DefectDojo/django-DefectDojo/pull/17227) a malformed XML report answers 400, not 500 | merged |
| [DefectDojo](https://github.com/DefectDojo/django-DefectDojo) | [#17255](https://github.com/DefectDojo/django-DefectDojo/pull/17255) a comma-separated CWE string in an npm audit advisory no longer aborts the import | merged |
| [DefectDojo](https://github.com/DefectDojo/django-DefectDojo) | [#17256](https://github.com/DefectDojo/django-DefectDojo/pull/17256) OPTIONS on the import endpoints answers with the endpoint's metadata, not 400 | merged |
| [bat](https://github.com/sharkdp/bat) | [#4252](https://github.com/sharkdp/bat/pull/4252) bound the tab placeholder by the terminal width, ending a `--tabs` OOM | merged |
| [detekt](https://github.com/detekt/detekt) | [#10018](https://github.com/detekt/detekt/pull/10018) `MayBeConstant` stops reporting vals that cannot legally be `const` | merged |
| [goreleaser](https://github.com/goreleaser/goreleaser) | [#7416](https://github.com/goreleaser/goreleaser/pull/7416) `init` detects Poetry projects with no packages list instead of uv | merged |
| [OWASP/CheatSheetSeries](https://github.com/OWASP/CheatSheetSeries) | [#3269](https://github.com/OWASP/CheatSheetSeries/pull/3269) the `OutputValidator` example imports `re`, so it runs instead of raising `NameError` | merged |
| [OWASP/CheatSheetSeries](https://github.com/OWASP/CheatSheetSeries) | [#3267](https://github.com/OWASP/CheatSheetSeries/pull/3267) the AI agent security examples import what they use and call `datetime.now(timezone.utc)` instead of `utcnow()` | merged |
| [HSF/phoenix](https://github.com/HSF/phoenix) | [#1111](https://github.com/HSF/phoenix/pull/1111) the 3D distance overlay gets its canvas on first use, sized to the viewport | merged |
| [HSF/phoenix](https://github.com/HSF/phoenix) | [#1128](https://github.com/HSF/phoenix/pull/1128) a track keeps its default chi2 and dof when JiveXML omits them | merged |
| [HSF/phoenix](https://github.com/HSF/phoenix) | [#1154](https://github.com/HSF/phoenix/pull/1154) JiveXML electron, muon and photon energies are converted to MeV, like every other energy in the event data | merged |
| [HSF/phoenix](https://github.com/HSF/phoenix) | [#1156](https://github.com/HSF/phoenix/pull/1156) the JiveXML loader reads the `TILE` calorimeter cell collection under its own element name, so Tile cells stop being dropped | merged |
| [HSF/phoenix](https://github.com/HSF/phoenix) | [#1158](https://github.com/HSF/phoenix/pull/1158) JiveXML calorimeter cell energies are converted to MeV, like every other energy in the event data | merged |
| [HSF/phoenix](https://github.com/HSF/phoenix) | [#1160](https://github.com/HSF/phoenix/pull/1160) a collection's cut ranges are widened to the values they are applied to, so a cut never hides objects behind a bound the slider cannot reach | merged |
| [HSF/phoenix](https://github.com/HSF/phoenix) | [#1162](https://github.com/HSF/phoenix/pull/1162) JiveXML MET is converted to MeV so the panel shows 42.6 GeV instead of 0.0, and the drawn line keeps the length it had in GeV | merged |
| [HSF/phoenix](https://github.com/HSF/phoenix) | [#1195](https://github.com/HSF/phoenix/pull/1195) `event-summary` gets behaviour tests: collection counts, metadata key precedence, and the MET magnitude with its fallbacks | merged |
| [HSF/phoenix](https://github.com/HSF/phoenix) | [#1445](https://github.com/HSF/phoenix/pull/1445) EDM4hep jet energies converted to MeV, so `energy` and `et` are the same unit, with the drawn cone kept the size it is today | merged |
| [CERT-Polska/Artemis](https://github.com/CERT-Polska/Artemis) | [#3736](https://github.com/CERT-Polska/Artemis/pull/3736) the task detail page links to its parent task by UID | merged |
| [CERT-Polska/Artemis](https://github.com/CERT-Polska/Artemis) | [#3737](https://github.com/CERT-Polska/Artemis/pull/3737) `subdomain_enumeration` applies its wildcard filter only when a wildcard exists and keeps names with no A record, so dangling CNAMEs reach the DNS detector | merged |
| [DevSecOps Maturity Model](https://github.com/devsecopsmaturitymodel/DevSecOps-MaturityModel-custom) | [#3](https://github.com/devsecopsmaturitymodel/DevSecOps-MaturityModel-custom/pull/3) YAML generation works end to end: Dockerfile, README and example data | merged |
| [DevSecOps Maturity Model](https://github.com/devsecopsmaturitymodel/DevSecOps-MaturityModel-data) | [#88](https://github.com/devsecopsmaturitymodel/DevSecOps-MaturityModel-data/pull/88) YAML generation exits non-zero when validation fails | merged |
| [DevSecOps Maturity Model](https://github.com/devsecopsmaturitymodel/DevSecOps-MaturityModel-data) | [#89](https://github.com/devsecopsmaturitymodel/DevSecOps-MaturityModel-data/pull/89) Checkov and KICS IaC scanners added to the cloud configuration activity | merged |
| [IntelOwl](https://github.com/intelowlproject/IntelOwl) | [#4260](https://github.com/intelowlproject/IntelOwl/pull/4260) export `docker/.env.start.test` so compose sees it | open |
| [IntelOwl](https://github.com/intelowlproject/IntelOwl) | [#4261](https://github.com/intelowlproject/IntelOwl/pull/4261) match every address inside a Spamhaus_DROP range | open |
| [IntelOwl](https://github.com/intelowlproject/IntelOwl) | [#4262](https://github.com/intelowlproject/IntelOwl/pull/4262) an evaluation on a hash can be saved: `signatures` is read-only | open |
| [capa-rules](https://github.com/mandiant/capa-rules) | [#1229](https://github.com/mandiant/capa-rules/pull/1229) stop reading PNG IDAT chunks as IDA references | open |
| [Hypothesis](https://github.com/HypothesisWorks/hypothesis) | [#5058](https://github.com/HypothesisWorks/hypothesis/pull/5058) tear down explain-phase monitoring when the last tracer exits | closed, not merged |
| [DefectDojo](https://github.com/DefectDojo/django-DefectDojo) | [#17228](https://github.com/DefectDojo/django-DefectDojo/pull/17228) CyberWatch CVEs imported with their affected products | open |
| [DefectDojo](https://github.com/DefectDojo/django-DefectDojo) | [#17229](https://github.com/DefectDojo/django-DefectDojo/pull/17229) a reimport refreshes the matched finding's occurrence count | open |
| [fastify](https://github.com/fastify/fastify) | [#7400](https://github.com/fastify/fastify/pull/7400) send SharedArrayBuffer-backed TypedArrays as binary | open |
| [axios](https://github.com/axios/axios) | [#11576](https://github.com/axios/axios/pull/11576) keep `error.toJSON()` working when a config getter throws | open |
| [Scrapling](https://github.com/D4Vinci/Scrapling) | [#631](https://github.com/D4Vinci/Scrapling/pull/631) match `allowed_domains` by host, not netloc, so a port is allowed | closed, not merged |
| [accordproject/template-engine](https://github.com/accordproject/template-engine) | [#266](https://github.com/accordproject/template-engine/pull/266) numbers drafted as text use the generation locale, not always Indian English | open |
| [CircuitVerse/cv-frontend-vue](https://github.com/CircuitVerse/cv-frontend-vue) | [#1699](https://github.com/CircuitVerse/cv-frontend-vue/pull/1699) two `vue-tsc` errors in the shortcut dialog: `closest` called on an `EventTarget`, and a ref typed as `HTMLInputElement` | closed, not merged |
| [CircuitVerse/cv-frontend-vue](https://github.com/CircuitVerse/cv-frontend-vue) | [#1722](https://github.com/CircuitVerse/cv-frontend-vue/pull/1722) quick toolbar tooltips in v0 and v1 go through the existing translation keys instead of staying English | open |
| [stdlib-js/stdlib](https://github.com/stdlib-js/stdlib) | [#17688](https://github.com/stdlib-js/stdlib/pull/17688) `fs/read-file-list` builds its results with an array literal, ending the `no-new-array` lint error | closed, not merged |
| [stdlib-js/stdlib](https://github.com/stdlib-js/stdlib) | [#17816](https://github.com/stdlib-js/stdlib/pull/17816) `@stdlib/datasets/penguins` as a new dataset package, resolving #300 | open |
| [Picard](https://github.com/metabrainz/picard) | [#3722](https://github.com/metabrainz/picard/pull/3722) a status message that is already formatted is not `%`-formatted a second time | open |
| [pipx](https://github.com/pypa/pipx) | [#2801](https://github.com/pypa/pipx/pull/2801) `pipx uninstall` keeps an environment's metadata when Windows refuses to move it to the trash | open |
| [ruxailab/sentiment-analysis-api](https://github.com/ruxailab/sentiment-analysis-api) | [#42](https://github.com/ruxailab/sentiment-analysis-api/pull/42) PyAV pinned below 19, because `faster-whisper` calls an audio loader API that 19 removed | open |
| [ruxailab/web-eye-tracker-front](https://github.com/ruxailab/web-eye-tracker-front) | [#161](https://github.com/ruxailab/web-eye-tracker-front/pull/161) `state.pattern` follows the calibrated pattern, not only the runtime copy | open |
| [pylint](https://github.com/pylint-dev/pylint) | [#12089](https://github.com/pylint-dev/pylint/pull/12089) E1142 stops firing on awaits and async comprehensions inside comprehensions | open |
| [yamllint](https://github.com/adrienverge/yamllint) | [#865](https://github.com/adrienverge/yamllint/pull/865) the indentation rule no longer crashes when the expected indentation is unknown | open |
| [PyYAML](https://github.com/yaml/pyyaml) | [#1052](https://github.com/yaml/pyyaml/pull/1052) a value that does not match its explicit `!!bool`, `!!int` or `!!float` tag raises `ConstructorError` instead of a raw Python exception | open |
| [finbot-ctf](https://github.com/GenAI-Security-Project/finbot-ctf) | [#744](https://github.com/GenAI-Security-Project/finbot-ctf/pull/744) an LLM judge score outside 0 to 100, or not finite, is rejected instead of stored | open |
| [owtf](https://github.com/owtf/owtf) | [#1566](https://github.com/owtf/owtf/pull/1566) plugin arguments that contain their own argument name are no longer corrupted | open |
| [owtf](https://github.com/owtf/owtf) | [#1567](https://github.com/owtf/owtf/pull/1567) `FileLock.release()` is ownership-aware and safe to call twice | open |
| [owtf](https://github.com/owtf/owtf) | [#1568](https://github.com/owtf/owtf/pull/1568) urlencoded request bodies survive `str_to_dict`, which split on every `=` and ignored `&` | open |
| [juice-shop-ctf](https://github.com/juice-shop/juice-shop-ctf) | [#175](https://github.com/juice-shop/juice-shop-ctf/pull/175) no double slash when the configured Juice Shop URL ends in one | open |
| [juice-shop-ctf](https://github.com/juice-shop/juice-shop-ctf) | [#176](https://github.com/juice-shop/juice-shop-ctf/pull/176) a config file that cannot be opened reports an error instead of crashing on the unhandled stream | open |
| [zaproxy/community-scripts](https://github.com/zaproxy/community-scripts) | [#531](https://github.com/zaproxy/community-scripts/pull/531) the Drupal hash pattern in `Find Hashes.js` stops matching unrelated 52-character strings | open |
| [zaproxy/action-baseline](https://github.com/zaproxy/action-baseline) | [#176](https://github.com/zaproxy/action-baseline/pull/176) `rules_file_name` reaches ZAP even when the rules file has no `IGNORE` entry | open |
| [zaproxy/action-full-scan](https://github.com/zaproxy/action-full-scan) | [#141](https://github.com/zaproxy/action-full-scan/pull/141) the same rules-file fix for the full scan action | open |
| [Precogly](https://github.com/precogly/precogly) | [#805](https://github.com/precogly/precogly/pull/805) a process node's handles stay on its visible frame | open |
| [Precogly](https://github.com/precogly/precogly) | [#824](https://github.com/precogly/precogly/pull/824) zones are tinted by their trust level, so an imported TM-BOM no longer draws every zone the same green | open |
| [Precogly](https://github.com/precogly/precogly) | [#828](https://github.com/precogly/precogly/pull/828) imported flows keep clear of the elements between their ends when the importer lays out a TM-BOM | open |
| [Precogly](https://github.com/precogly/precogly) | [#829](https://github.com/precogly/precogly/pull/829) a trust boundary fence stays out of the zones on either side of it | open |
| [Precogly](https://github.com/precogly/precogly) | [#833](https://github.com/precogly/precogly/pull/833) line style shows how a flow is protected instead of its type, and flows stop animating | open |

States checked 30 December 2026. The table lists every merged pull request, 32 across 10 repositories, plus #273 on legacy2mcp, closed when its commits were carried into #274, and every pull request still open, all 32 of them. 32 of the 59 closed upstream pull requests were merged (54%).

legacy2mcp v0.9.0 shipped on 20 December with that broker in it: 1,625 lines added across 15 files, 36 tests over a fake `pymqi` that records every MQI call. The project's README now lists me among its contributors.

The Salesforce guide is the one that landed hardest: the maintainer who merged it called it "the most honest connection guide we have", and its two gaps became [#240](https://github.com/OWASP/legacy2mcp/issues/240) and [#241](https://github.com/OWASP/legacy2mcp/issues/241). The server-action work leaves `path` unset instead of inventing a URL, since a server action has none. Also filed: OWASP Nest [#6169](https://github.com/OWASP/Nest/issues/6169), `/api/v0/projects/` returning 500 for projects with no source timestamps.

<p align="center">
<img align="top" src="./assets/profile/tab-stack.svg" width="100%" alt="Tech stack" />
<img align="top" src="./assets/profile/skills.svg" width="100%" alt="Python, TypeScript, JavaScript, Kotlin, C#, SQL; scapy, capa, IntelOwl, DefectDojo, RPKI; onnxruntime, numpy, pandas, Qualcomm AI Hub; React, Vite, Jetpack Compose, WPF, Node.js, Git, Linux" />
</p>

Python (FastAPI, scapy, onnxruntime, numpy, pandas), JavaScript with React and Vite, Kotlin and Jetpack Compose, C# and WPF, Node.

<p align="center">
<img align="top" src="./assets/profile/tab-projects.svg" width="100%" alt="Projects" />
<a href="https://github.com/xerxes0001/opencode-desktop"><img align="top" src="./assets/profile/tile-opencode.svg" width="415" alt="OpenCode Desktop — browser-first client for OpenCode 2 servers" /></a><a href="https://github.com/xerxes0001/Hexa_Sentinel"><img align="top" src="./assets/profile/tile-hexa.svg" width="415" alt="Hexa_Sentinel — BGP hijack console for Indian networks" /></a>
<a href="https://github.com/xerxes0001/Krane"><img align="top" src="./assets/profile/tile-krane.svg" width="415" alt="Krane — one clipboard across phone and PC" /></a><a href="https://github.com/xerxes0001/Sentinel-X"><img align="top" src="./assets/profile/tile-sentinel-x.svg" width="415" alt="Sentinel-X — privacy-first on-device APK scanner" /></a>
<a href="https://github.com/xerxes0001/BIScuits"><img align="top" src="./assets/profile/tile-biscuits.svg" width="415" alt="BIScuits — searchable index of Indian Standards" /></a><a href="https://github.com/xerxes0001/landfall"><img align="top" src="./assets/profile/tile-landfall.svg" width="415" alt="landfall — whether a stranger's pull request will land" /></a>
<a href="https://github.com/xerxes0001/shelfpedia"><img align="top" src="./assets/profile/tile-shelfpedia.svg" width="415" alt="shelfpedia — Kiwix Android, offline ZIM reader" /></a>
</p>

**[OpenCode Desktop](https://github.com/xerxes0001/opencode-desktop)**: an unofficial, clean-room, browser-first desktop client for OpenCode 2 servers, built with React, TypeScript and Vite.

- Runtime server profiles with pairing-code paste or manual address/username/password entry, probe-before-save and a saved-server switcher; no real server address or password is bundled or hardcoded.
- Home and All conversations with search, running-session filtering and inline decision cards; conversation view with SSE streaming assistant text and reasoning, Markdown, tool and shell cards, Stop/steer/queue, offline sends, rename/delete and jump-to-latest.
- Requests hub for permissions and dynamic forms (Allow once, Always allow with confirmation, Reject, sheet/full-screen form renderer), and Changes review with file list, unified/split diffs, viewed state, local comments, patch copy, ask-about-file and sending review comments.
- Desktop additions: keyboard shortcuts (`/`, `Ctrl/Cmd+K`, `↑/↓`, `Esc`, composer Enter/Shift+Enter/Ctrl/Cmd+Enter), opt-in browser notifications when the tab is unfocused, and per-conversation draft plus attachment persistence with a visible 2 MB per-draft budget warning.
- Searchable settings hub with agent/conversation defaults, Graphite light/dark appearance, model picker with thinking variants, notification preferences and an honest voice-unavailable screen; 149 Vitest tests across 21 files. The browser build is the verified target and a Tauri 2 wrapper config is included for packaging later; packaging, background checks and voice capture are deferred.

**[Hexa_Sentinel](https://github.com/xerxes0001/Hexa_Sentinel)**: a BGP hijack console for Indian networks, with a local detection pipeline behind it.

- React and Vite dashboard on a live RIPE RIS WebSocket feed filtered to Indian ASNs; incident confidence is scored from BGP signals (path length, prepends, communities).
- Blast radius simulator that walks a modelled AS graph with Gao-Rexford export rules, to predict which networks would propagate a hijacked route.
- RPKI gap scanner against Cloudflare's RPKI API, a MANRS scorecard that scores only the one action it can measure, campaign detection over a shared attacker ASN or country, and generated ROA, RTBH, Flowspec and more-specific configs with CERT-In and ISP NOC drafts.
- Local pipeline: scapy capture into a rolling 30-second window, an 80-feature vector, an ONNX classifier on the Hexagon NPU at a 0.85 threshold, then Llama 3.2 3B from Qualcomm AI Hub for the report, with template and simulated-capture fallbacks.

Built as a research prototype for the Qualcomm Snapdragon AI Lab Build and Present Challenge 2026. Demo mode replays scripted incidents through the same components, 11 Vitest suites cover the engine, data and demo modules, and the latency and power figures are design targets, not measurements.

**[Krane](https://github.com/xerxes0001/Krane)**: one clipboard across phone and PC, as an Android app in Kotlin and Compose, a Windows app in WPF, and a Node relay you host yourself.

- Pairing is a 6-character code (no 0/O/1/I/L) that joins a relay room of up to 8 sockets; sent text arrives in the other device's editor and its system clipboard.
- Files chunk over the same WebSocket behind a 16-byte transfer id, land in `Downloads/Krane`, and stay a `.krane-part` file until the last chunk arrives.
- Each install makes a 12-character account id, the relay keeps only the secret's SHA-256, and the friend code is that id as `XXXX-XXXX-XXXX`, with links persisted in `server/data/accounts.json`.
- Android-to-Android transfers open a WebRTC data channel with DTLS and a 12-second open timeout; on failure, files up to 2 GB go over the relay encrypted with ephemeral ECDH P-256 and AES-256-GCM.

Version 0.3.1. No automatic clipboard watching, no clipboard encryption, no resume, no TURN, no tests; `ws://` is plaintext unless it runs behind the shipped Caddy setup, and CI builds the debug APK on every push.

**[Sentinel-X](https://github.com/xerxes0001/Sentinel-X)**: a privacy-first Android scanner for Android 10 and newer, published at the design stage.

- Docs and Gradle configuration only: Android Gradle Plugin 8.7.3, Kotlin 2.0.21, Compose, KSP. `settings.gradle.kts` includes an `:app` module that is not published, so a sync fails today.
- Verdicts are `MALICIOUS`, `RISKY` or `UNKNOWN`; there is no safe verdict, and an unmatched hash is never reported as clean.
- Access is per selected item through the Android pickers, files are hashed locally, and scan metadata stays in the app's own database.
- Planned in order: the Compose app module, then the Python tools (APK inspection, ECDSA P-256 signed indicator bundles with tamper and rollback checks, copy-only quarantine with hash-verified restore), then the Gradle wrapper and CI.

Nothing in the tree has been built, run or tested, and no test count, model or APK is claimed.

**[BIScuits](https://github.com/xerxes0001/BIScuits)**: a self-hosted search index of Indian Standards from the Bureau of Indian Standards, built for Smart India Hackathon 2026, problem statement SIH26107.

- 36,006 standards in one SQLite file of about 64 MB, every status kept: 11,970 published, 9,791 revised, 376 amended, 1,631 archived and 12,238 withdrawn, with committee, year, Hindi title and ISO equivalents where BIS publishes them.
- Ranked FTS5 search, `bm25(standards_fts, 8, 5, 1, 1, 1)` over IS number, title and committee, so `IS 456` returns `IS 456:2000` ahead of `IS 4564:1968`; word tokens prefix-match, number tokens match exactly, and FTS operators in a query are quoted away instead of breaking it.
- Flask app on top: search with status and year facets, a permalink per standard showing every field BIS returned plus the untouched source JSON, and a JSON `/api/search` endpoint.
- Resumable, rate-limited scraper that merges the published list (24,174 records) with a keyword sweep over digit terms, upserts on the BIS `standardId`, fills committee names for records that carry only an id, and takes `--remap` or `--import-file` for offline work.

Snapshot taken 20 December 2026. The public endpoints expose no scope, ICS code or price, so search covers number, title and committee only, and the conversational assistant the problem statement asks for is roadmap, not built.

**[landfall](https://github.com/xerxes0001/landfall)**: a CLI and local web app that answers whether a stranger's pull request will land, from 90 days of a repository's own PR history. The static build is live at [xerxes0001.github.io/landfall](https://xerxes0001.github.io/landfall/).

- Four signals per repository: newcomer landings (distinct authors whose first ever merged PR landed inside the window, as a share of merged human PRs), their median and p90 open-to-merge time, the project's claim gate (`none`, `comment_claim`, `assignment_required`, `checkbox_acknowledgement`, `maintainer_invite_only` or `unclear`) with the step a newcomer should actually take, and the project's stated position on AI-assisted contributions with a quote checked as a substring of the file it cites.
- The newcomer test is one dated question per author: did this author merge anything in this repository before the window opened. Bot PRs are excluded from the numerator and the denominator, and deleted accounts stay in the denominator as `ghost_authors` without ever counting as newcomers.
- Two schema-constrained classifiers query a local Ollama model, `llama3.2:3b` by default: an unverified quote is dropped, invalid JSON gets one repair turn, and a deterministic heuristic takes over when the model is missing, marking the report `degraded` and exiting 2. Validated model output and fetched file blobs are cached in `.landfall/cache.db`.
- `landfall serve` puts the same pipeline behind a standard-library `ThreadingHTTPServer` and a responsive, installable PWA shell with no build step: analyse any `owner/repo` with window, anonymous, refresh and skip-model options, browse saved reports, manage the watchlist, copy JSON or share a deep link. The token stays server-side and never reaches the page; POST routes require a same-origin `Origin` header and JSON bodies are capped at 64 KiB. `--host 0.0.0.0` prints the LAN URL for a phone on the same Wi-Fi, and `scripts/serve-termux.sh` runs it on Android under Termux.
- `landfall batch` runs repositories from arguments, a file or the watchlist and continues past failures (exit 0 complete, 2 degraded, 1 failed); `landfall site` exports saved reports as a read-only static PWA. `.github/workflows/pages.yml` deploys that export to GitHub Pages on push, a weekly schedule and `workflow_dispatch` from GitHub Mobile, refreshing reports live only when the optional `LANDFALL_GITHUB_TOKEN` secret is set.
- 206 test functions across 21 modules (270 tests), sockets disabled for the whole suite, HTTP behind mock transports and the web app bound to a real `127.0.0.1` server, run on Python 3.11, 3.12 and 3.13 in CI.

Version 0.2.0, MIT, Python 3.11+. The GitHub Pages build is a read-only snapshot of the committed reports in `snapshots/`; live analyses run on the laptop or in Termux, where the token lives in `.env`.

**[shelfpedia](https://github.com/xerxes0001/shelfpedia)**: Kiwix Android, renamed and republished as ShelfPedia, an offline reader for ZIM archives, with the accessibility gaps in its search widget and its truncated section headers closed.

- The app is the full Kiwix Android codebase, 1,315 files, most of it in the app and core modules, GPLv3, Gradle 9.9.3, compileSdk and targetSdk 37, minSdk 25, built under the application id `io.github.xerxes0001.shelfpedia`.
- Accessibility changes: the launcher icon in the search widget is marked decorative instead of silencing the lint warning, the bookmarks and voice-search icons carry content descriptions, a "Search by voice" string is added, and a clickable section header announces "Expand" or "Collapse" through `onClickLabel` as it toggles.
- The rename follows the app name into the places it is stored or shown: the search widget text, the on-device ZIM folder and the exported media path, the preferences default, and the file-provider check, which now matches `context.packageName` instead of the old hardcoded authority.

Eleven files differ from kiwix-android's main branch, 45 lines added and 144 removed, most of the removals the upstream README replaced with a shorter one. The rest is upstream: 233 Kotlin test files and three GitHub workflows come with the fork, and nothing beyond the rename and those four accessibility edits has been changed.

<p align="center">
<img align="top" src="./assets/profile/tab-hardware.svg" width="100%" alt="Hardware Projects" />
<a href="https://github.com/xerxes0001/Zamasu"><img src="./assets/hardware/zamasu-banner.png" width="100%" alt="ZAMASU — Camera-Guided 12 V Auto-Fire Foam-Dart Turret" /></a>
</p>

**[ZAMASU](https://github.com/xerxes0001/Zamasu)**: a camera-guided, 12 V automatic-firing foam-dart turret built as a public hardware design package — editable CadQuery CAD, printable STLs and an assembly STEP, ESP32 controller firmware, a laptop vision/PID host, and a hardware-first safety interlock architecture.

- **Mechanical package:** 10 unique printed PETG parts (13 pieces with duplicates) modeled around the 26-item component list; 10 printable STL exports (plus a non-print preview), 10 per-part STEP files, full `step/zamasu_assembly.step`, BOM, print guide and assembly guide. Static CAD envelope is **200.1 × 222.1 × 294.5 mm** inside a **250 × 250 × 300 mm** hard envelope; tilt sweep reaches **245.3 mm (Y) × 295.6 mm (Z)** at −10°.
- **Motion & vision:** the laptop host handles camera detection, HSV target masking, PID aiming, lock dwell and fire policy over USB serial; ESP32 firmware owns pan/tilt limits (**pan ±120°, tilt ±10°**), trigger timing and watchdog; two Feetech STS3215 servos drive the pan/tilt axis.
- **Trigger & fire interlocks:** an MG90S-class servo sits on an integrated right-cradle shelf (**8.1 mm** clear of the blaster reference envelope) and pulls the trigger over a 2 mm Bowden cable; the real trigger location is only estimated near **Y ≈ 0, Z ≈ 183 mm** (Bowden sheath, clevis, guard stop and return spring are not modeled). A separate opto-isolated fire-enable stage gates **blaster drive power only**; the MG90S sits on its own fused **5 V BEC (≥ 2 A)** switched by the hardware E-stop/contactor.
- **Safety chain:** the independent hardware E-stop/contactor removes the **12 V servo bus, the 5 V MG90S BEC and the blaster supply — including a separate blaster pack**. Firmware SAFE/FAULT or heartbeat loss leaves the trigger servo powered for active release; the unpowered fail-safe direction is explicitly caveated and must be mechanically verified (add a return spring or spring-return actuator if needed).
- **Documentation & atlas:** [README](https://github.com/xerxes0001/Zamasu#readme) · [Visual Gallery](https://github.com/xerxes0001/Zamasu/blob/main/docs/GALLERY.md) · [Auto-Fire Design](https://github.com/xerxes0001/Zamasu/blob/main/docs/AUTOFIRE.md) · [Safety & Wiring](https://github.com/xerxes0001/Zamasu/blob/main/docs/SAFETY.md) · [CAD Design](https://github.com/xerxes0001/Zamasu/blob/main/docs/DESIGN.md) · [BOM](https://github.com/xerxes0001/Zamasu/blob/main/docs/BOM.md) · [Brand System](https://github.com/xerxes0001/Zamasu/blob/main/docs/BRAND.md). Every image is a CAD-derived render or diagram from the repository's own geometry/data — no physical photographs.

| Hardware project | Stack & evidence |
| --- | --- |
| **ZAMASU** — camera-guided 12 V auto-fire foam-dart turret | **CAD:** CadQuery · STL / STEP · CAD-derived CPU renders<br>**Control:** ESP32 firmware · Python laptop host · OpenCV target path · serial protocol<br>**Safety:** hardware E-stop/contactor · opto-isolated fire-enable · separate fused MG90S 5 V BEC<br>**Checks:** CAD self-check passes · 7 protocol tests + 12 host-logic tests pass |

**Verification state:** the CAD self-check and host protocol/logic tests are reproducible in the repository (`verification.json`), but the ESP32 firmware is not yet compiled, flashed or bench-tested here, the live camera/OpenCV/pyserial/threads/preview host path is not run, and the physical trigger/Bowden/MG90S/BEC/fire-enable/E-stop/contactor/fuse/TTL hardware remains unverified. Treat the package as an editable design with explicit open commissioning gates, not a tested firing device.

<img src="./assets/profile/stats.svg" width="100%" alt="32 merged pull requests across 10 repositories; 54 percent of closed pull requests merged" />
<p align="center">
<a href="https://legacy2mcp.com/badge/xerxes0001"><img src="https://legacy2mcp.com/badge/xerxes0001/image.png?v=5" width="380" alt="OWASP legacy2mcp gold contributor badge: Top Contributor, 10 merged pull requests" /></a>
</p>

<p align="center">
<img align="top" src="./assets/profile/tab-contact.svg" width="100%" alt="Contact" />
<a href="mailto:aurilxerxes001@gmail.com"><img align="top" src="./assets/profile/contact-email.svg" width="207" alt="Email: aurilxerxes001@gmail.com" /></a><a href="https://github.com/xerxes0001"><img align="top" src="./assets/profile/contact-github.svg" width="207" alt="GitHub: @xerxes0001" /></a><a href="https://nest.owasp.org/members/xerxes0001"><img align="top" src="./assets/profile/contact-owasp.svg" width="207" alt="OWASP: Nest member profile" /></a><a href="https://github.com/xerxes0001?tab=repositories"><img align="top" src="./assets/profile/contact-repos.svg" width="208" alt="Repositories: browse all public repos" /></a>
</p>

Open an issue on any repo above, or comment on one of those pull requests.

<p align="center">
<a href="https://github.com/xerxes0001?tab=repositories">All of my repositories</a> &nbsp;&middot;&nbsp; <a href="https://github.com/pulls?q=is%3Apr+author%3Axerxes0001">All of my pull requests</a>
</p>

