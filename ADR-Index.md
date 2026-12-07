# Architecture decisions

Every architecture decision is recorded as an ADR in a MADR-like format with the headings Status, Context, Decision and Consequences. Files are named `NNNN-kebab-case-title.md`; start from `template.md` in this directory. Decisions are never rewritten: a changed decision gets a new ADR that supersedes the old one. A test in `tools/repo-checks` enforces the structure.

| ADR | Title | Status |
| --- | --- | --- |
| [0001](ADR-0001-Openfga-For-Authorization) | OpenFGA instead of self-built authorization | Accepted |
| [0002](ADR-0002-Self-Built-Identity-Service) | Self-built Identity service in FastAPI instead of Keycloak or Zitadel | Accepted |
| [0003](ADR-0003-Sveltekit-For-The-Web-App) | SvelteKit for the web app | Accepted |
| [0004](ADR-0004-Monorepo-With-Uv-Workspace) | Monorepo with a uv workspace | Accepted |
| [0005](ADR-0005-Licensing) | AGPL-3.0 for services and apps, Apache-2.0 for libraries | Accepted |
| [0006](ADR-0006-Postgresql-For-All-Persistence) | PostgreSQL for all persistence, no SQLite | Accepted |
| [0007](ADR-0007-Nats-Jetstream-Event-Bus) | NATS JetStream as event bus | Accepted |
| [0008](ADR-0008-Traefik-As-Gateway) | Traefik as gateway | Accepted |
| [0009](ADR-0009-Command-And-Event-Envelopes) | Command and event envelopes, subject naming and de-duplication | Accepted |
| [0010](ADR-0010-Python-3-13) | Python 3.13 for all services and libraries | Accepted |
| [0011](ADR-0011-Gpl-Package-For-Pymammotion-Adapter) | Separate GPL-3.0 package for the PyMammotion adapter | Accepted |
| [0012](ADR-0012-Mower-Control-Interface-And-Safety-Rules) | Mower control interface and safety rules | Accepted |
| [0013](ADR-0013-Device-Gateway-Registry-And-Sharding) | Device-Gateway registry, sharding and per-mower concurrency | Accepted |
| [0014](ADR-0014-Authorization-Model-And-Tuple-Ownership) | Authorization model, tuple ownership and the mowdeck-authz client | Accepted |
| [0015](ADR-0015-Tokens-Sessions-And-Key-Rotation) | Tokens, sessions and key rotation | Accepted |
| [0016](ADR-0016-Fleet-Commands-And-Authorization-Per-Command-Kind) | Fleet commands and authorization per command kind | Accepted |
| [0017](ADR-0017-Telemetry-Storage-And-Retention) | Telemetry storage and retention | Accepted |
| [0018](ADR-0018-Realtime-Websocket-Protocol) | Realtime WebSocket protocol | Accepted |
| [0019](ADR-0019-Mammotion-Adapter-Transports) | Mammotion adapter transports, manual drive and secrets | Accepted |
| [0020](ADR-0020-Web-App-Architecture) | Web app architecture | Accepted |
| [0021](ADR-0021-Browser-Auth-Flow) | Browser authentication flow | Accepted |
| [0022](ADR-0022-Notifications-Rules-And-Delivery) | Notifications: rules, recipients and delivery | Accepted |
| [0023](ADR-0023-Map-Rendering-And-Projection) | Map rendering and projection | Accepted |
| [0024](ADR-0024-Scheduler-Recurrence-Rain-Pause-And-Command-Issuing) | Scheduler: recurrence, rain pause and command issuing | Accepted |
| [0025](ADR-0025-Home-Assistant-Integration-As-Api-Client) | Home Assistant integration as a pure API client | Accepted |
| [0026](ADR-0026-Manual-Drive-Channel) | Manual drive channel over the Realtime WebSocket | Accepted |
| [0027](ADR-0027-Health-History-And-Theft-Alarm) | Health history and theft alarm | Accepted |
| [0028](ADR-0028-Entitlements-Plans-And-Enforcement) | Entitlements: plans as data and enforcement | Accepted |
| [0029](ADR-0029-Helm-Chart-And-Release-Pipeline) | Helm chart and release pipeline | Accepted |
| [0030](ADR-0030-Mowing-Patterns-And-Planner) | Mowing patterns as plug-ins and the Planner | Accepted |
| [0031](ADR-0031-Billing-With-Stripe-Adapter) | Billing with a Stripe adapter | Accepted |
| [0032](ADR-0032-Live-Camera-Over-Agora) | Live camera over Agora, joined directly by the browser | Accepted |
| [0033](ADR-0033-Vision-Assisted-Recovery-With-Approval) | Vision-assisted recovery with human approval | Accepted |
| [0034](ADR-0034-Linked-Cloud-Accounts-And-Device-Discovery) | Linked cloud accounts and device discovery | Accepted |
| [0035](ADR-0035-Server-Side-Camera-Frames-And-Automatic-Analysis) | Server-side camera frames and automatic AI analysis on errors | Accepted |
| [0036](ADR-0036-Native-App-Shells-With-Capacitor) | Native app shells with Capacitor, loading the web app from the server | Accepted |
| [0037](ADR-0037-Camera-Panorama-Calibration) | Camera panorama calibration in the browser, with the AI supplying points only | Superseded |
| [0038](ADR-0038-Dual-Link-Per-Mower-And-Firmware-Updates) | Dual link per mower (cloud plus Bluetooth bridge) and firmware updates | Accepted |
| [0039](ADR-0039-Spot-Mowing-By-Mowdeck-Driven-Paths) | Spot mowing by MowDeck-driven paths | Accepted |
| [0040](ADR-0040-Link-Heartbeat-For-Online-Status) | Link heartbeat for online status | Accepted |
| [0041](ADR-0041-Spot-Runs-From-The-Dock-Undock-Transit-Return) | Spot runs from the dock: undock, transit and return | Accepted |
| [0042](ADR-0042-Drive-Calibration) | Drive calibration | Accepted |
| [0043](ADR-0043-Turn-Styles) | Turn styles | Accepted |
| [0044](ADR-0044-Drive-View-With-Camera) | Drive view with camera | Accepted |
| [0045](ADR-0045-Camera-Relay) | Camera relay | Accepted |
| [0046](ADR-0046-Device-Settings-As-Capabilities) | Device settings as capabilities | Accepted |
| [0047](ADR-0047-Rtk-Base-Station-As-A-Fleet-Device) | The RTK base station as a Fleet device | Accepted |
| [0048](ADR-0048-Maintenance-Commands) | Maintenance commands | Accepted |
| [0049](ADR-0049-Manual-Driving-Over-The-Mammotion-Cloud) | Manual driving over the Mammotion cloud | Accepted |
| [0050](ADR-0050-Passkeys-And-App-Login-Hand-Off) | Passkeys and the app login hand-off | Accepted |
| [0051](ADR-0051-Sign-In-With-Github) | Sign in with GitHub | Accepted |
| [0052](ADR-0052-Sign-In-With-Apple) | Sign in with Apple | Accepted |
| [0053](ADR-0053-Position-Retention-And-Downsampling) | Retention and downsampling of the position track | Accepted |
| [0054](ADR-0054-Aerial-Photo-Under-The-Map) | Aerial photo under the mower map | Accepted |
| [0055](ADR-0055-Deploy-Maintenance-Window) | Deploy maintenance window | Accepted |
| [0056](ADR-0056-Camera-Photo-In-Push-Notifications) | Camera photo in push notifications for errors and theft alarms | Accepted |
| [0057](ADR-0057-Step-Up-Reauthentication) | Step-up re-authentication for critical actions | Accepted |
| [0058](ADR-0058-Theft-Tracking-Mode) | Theft tracking mode | Accepted |
| [0059](ADR-0059-Ios-Widgets-And-Live-Activity) | iOS widgets and the mowing Live Activity | Accepted |
| [0060](ADR-0060-Apple-Watch-App) | Apple Watch app | Accepted |
| [0061](ADR-0061-Mowing-Angle-Rotation) | Mowing angle rotation | Accepted |
| [0062](ADR-0062-Setup-Tour) | Setup tour for new users | Accepted |
| [0063](ADR-0063-Matter-Server) | Matter server: mowers in Apple Home and Google Home | Accepted |
| [0064](ADR-0064-Personal-Access-Tokens-And-Public-Api-Docs) | Personal access tokens and the public API documentation | Accepted |
| [0065](ADR-0065-Security-Center-And-New-Login-Alerts) | Security center and new-login alerts | Accepted |
| [0066](ADR-0066-Cloud-Provider-Plugins-And-More-Vendors) | Cloud provider plugins and adapters for more vendors | Proposed |
| [0067](ADR-0067-Error-Code-Lexicon) | Error code lexicon, provider independent | Accepted |
| [0068](ADR-0068-Public-Demo-Mode) | Public demo mode | Proposed |
| [0069](ADR-0069-Provider-Conformance-Kit-And-Package-Template) | Provider conformance kit and provider package template | Proposed |
| [0070](ADR-0070-Virtual-Zones) | Virtual zones for mowers without a vendor map | Accepted |
| [0071](ADR-0071-Capability-Matrix) | Capability matrix generated from the adapters | Proposed |
| [0072](ADR-0072-Api-Explorer-In-The-Web-App) | API explorer in the web app, for the public demo | Accepted |
| [0073](ADR-0073-Guided-Tour) | Guided tour with coach marks | Accepted |
| [0074](ADR-0074-Nats-Authentication-And-Subject-Permissions) | NATS authentication and per-service subject permissions | Accepted |
| [0075](ADR-0075-Chat-Control-Assistant-Add-On) | Chat control as an optional assistant add-on | Accepted |
| [0076](ADR-0076-Demo-Sandboxes) | Demo sandboxes, one account per visitor | Accepted |
| [0077](ADR-0077-Liveness-Readiness-And-Routing) | Liveness, readiness and routing | Accepted |
| [0078](ADR-0078-Batched-State-Ingestion) | Batched state ingestion | Accepted |
| [0079](ADR-0079-Fast-Sandbox-Lifecycle) | Fast demo sandbox claim and release | Accepted |
| [0080](ADR-0080-Codespaces-Dev-Container) | GitHub Codespaces dev container with the full Compose stack | Accepted |
| [0081](ADR-0081-Explicit-Consent-Before-Cloud-Ai) | Explicit consent before camera pictures or text go to a cloud AI provider | Accepted |
| [0082](ADR-0082-Account-Deletion-Inside-The-App) | Deleting your own account inside the app | Accepted |
| [0083](ADR-0083-Payments-Ledger-And-Operator-Dashboard) | Payments ledger and operator dashboard | Accepted |
| [0084](ADR-0084-Area-Clear-Confirmation-On-Native-Surfaces) | Area-clear confirmation on the native surfaces | Accepted |

---

Mirrored from `docs/adr/README.md` at commit eee73e80af280fe20eefdace45e055a65a7acb65. Edit the file in the repository, not this wiki page.
