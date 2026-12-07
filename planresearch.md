# Field Technician App (EX "Field Persona"): Phase 2 & Phase 3 Build Research

**Bottom line:** For a lean ~10-person Indian team, the best Phase 2–3 route is mostly "integrate and orchestrate, don't build platforms". Use India-hosted speech AI (Sarvam) behind a provider-abstraction layer, with open-source fallbacks (AI4Bharat IndicConformer, Bhashini). Do photo checks on-device using permissive-licence code (OpenCV/pHash, not AGPL YOLO). Use a managed WebRTC SDK for video (100ms or LiveKit). Use Apache-licensed solvers (Timefold or OR-Tools with OSRM) for scheduling. Treat AR as a partner deep-link, never a build. Spend most engineering effort on ERP connectors, the contractor portal and industry templates, because these win Indian enterprise deals.

## TL;DR
- **Build cheaply what makes you different. Buy commodity pieces. Never build AR or video infrastructure.** Sarvam speech at ₹30/hour of audio and the Google Route Optimization India price list ($2.40 per 1,000 fleet-routed shipments on Google's India list, with 7,000 free per month) mean AI and routing cost at 5,000 technicians is in the low lakhs of rupees per month, not crores. Your real cost is engineering time on connectors and templates.
- **Low-end Android rules out on-device LLMs for most technicians.** Google's on-device Prompt API (Gemini Nano) works best on Pixel 10-class phones. Apple's Foundation Models need Apple Intelligence-capable iPhones. So voice form filling must be "capture offline, process in the cloud/India region when connected". On-device speech (IndicConformer int8, ~130–140 MB per language) is a premium option for PSUs and air-gapped sites only.
- **Make five Phase 1 decisions now:** a canonical work-order/asset/part data model, a local outbox with idempotent event sync, a content-addressed evidence store with hashes recorded at capture, a pluggable AI-provider interface with per-tenant data-residency policy, and a connector SPI. Without these, every Phase 2–3 feature becomes a rewrite. Also design for DPDP Rules core obligations from 13 May 2027 and the OSH Code contractor rules in force since 21 Nov 2025.

## Summary table — every Phase 2 & 3 feature

| # | Feature | Recommended option | Top open-source alternative | Top buy option | Verdict | Effort (person-weeks) | Priority |
|---|---|---|---|---|---|---|---|
| P2.1 | Voice input & AI form filling | Offline audio capture → Sarvam Saaras (India-hosted STT) → schema-constrained LLM extraction → technician confirms | AI4Bharat IndicConformer (MIT) via sherpa-onnx/ONNX Runtime; self-hosted Sarvam 30B (Apache 2.0) or Qwen/Llama for extraction | Sarvam API; Google Chirp / Azure Speech for global clients | Integrate + build orchestration | 10–14 (cloud); +6–8 on-device | **High** |
| P2.2 | AI photo checks & duplicates | On-device blur (Laplacian variance) + perceptual hash (pHash/dHash) + EXIF/GPS checks; server-side near-duplicate index | OpenCV (Apache 2.0), imagehash (BSD), RT-DETR/MobileNet classifiers (Apache) | Google Cloud Vision / AWS Rekognition / Azure AI Vision for "wrong subject" classification | Build | 4–6 core; +4 classifier | **High** |
| P2.3 | Live video expert assist | 100ms (Indian, native iOS/Android SDKs) or LiveKit Cloud; self-host LiveKit for PSUs | LiveKit server (Apache 2.0), Jitsi (Apache 2.0) | 100ms, Agora, Daily, Zoom Video SDK | Integrate | 4–6 | Medium |
| P2.4 | Contractor portal & onboarding | Web portal + DigiLocker/PAN/GST via a KYC aggregator + OSH Code compliance records | Keycloak (Apache 2.0) for identity; self-built document workflow | IDfy / HyperVerge / Signzy / Surepass-type KYC APIs; Aadhaar eSign ESP | Build portal + buy KYC | 8–12 | **High** |
| P2.5 | More ERP connectors | Own connector SPI + per-system adapters (SAP OData/BAPI, Oracle REST, ServiceNow REST/IntegrationHub, Maximo REST/OSLC) | Apache Camel (Apache 2.0), Debezium/Kafka (Apache 2.0) | SAP Integration Suite, Oracle Integration Cloud, MuleSoft, Boomi, Workato | Build adapters; use client iPaaS where it exists | 6–10 per system | **High** |
| P2.6 | Full reverse logistics | Return-order state machine in your app, synced to ERP RMA/returns; courier APIs for parcel legs | Odoo Community (LGPLv3) or OpenBoxes as reference/light WMS | SAP returns/RMA in client ERP; Shiprocket/Delhivery APIs | Build on ERP | 6–8 | Medium |
| P3.1 | Scheduling optimisation | Timefold Solver Community (Apache 2.0) + self-hosted OSRM/Valhalla on OSM India data | Google OR-Tools, VROOM, GraphHopper | Google Route Optimization API; Timefold Field Service Routing API; Mappls | Build on OSS; buy API for small tenants | 8–12 | Medium |
| P3.2 | Predictive parts kits | Rules + association mining → LightGBM per job type/asset; human-approved kit list | LightGBM/XGBoost (MIT/Apache), mlxtend, lifelines (survival) | Aquant-type service AI; cloud AutoML (Vertex/SageMaker/Azure ML) | Build (after 6–12 months data) | 6–10 | Low–Medium |
| P3.3 | Bluetooth instruments & IoT | Native BLE layer (CoreBluetooth / Nordic Android BLE library) + per-device adapters; MQTT for fixed assets | Kable/RxAndroidBle (Apache 2.0), Mosquitto, ThingsBoard CE | Honeywell Safety Suite SDK, Dräger Gas Detection Connect, Fluke Connect; AWS IoT / Azure IoT Hub | Build framework + integrate vendors | 3–5 + 2–4 per device family | Medium (High for O&G gas) |
| P3.4 | AR partner integration | Deep-link/handoff to TeamViewer Assist AR / Frontline with work-order context; ServiceMax Zinc for PTC shops | ARCore/ARKit annotations on your own video call (light) | TeamViewer Frontline, ServiceMax Zinc, Librestream Onsight, RealWear devices | Integrate only | 2–4 | Low |
| P3.5 | Industry templates | Versioned JSON template packs (forms, checklists, permits, KPIs) per vertical, mapped to Indian rules | JSON Schema + your form engine | — (consulting content) | Build | 2–3 per vertical | **High** (sales) |

## Phase 1 context (decided — only the architecture choices that affect Phase 2–3)

Phase 1 is settled: native Swift/Kotlin app; one ERP connector; offline execution; GPS/time-stamped photos; geofence; signature/OTP; hard-block safety checklists; SOS; serial scan with stock variance; tutorials; basic admin and KPIs. **Lock in these decisions now:**

1. **Canonical data model.** Use your own `WorkOrder`, `Operation`, `Asset/Equipment`, `FunctionalLocation`, `Part/Material`, `SerialItem`, `StockMovement`, `Evidence`, `FormSubmission`, `Party` (employee/contractor) entities, with ERP IDs stored as external references (`source_system`, `source_id`). Every connector maps to this model, never to app screens.
2. **Local outbox + event sync.** On device, use SQLite (Room on Android, GRDB/SQLite or SwiftData on iOS). Every action is an append-only event with a client UUID, so the server side is idempotent. Server: an outbox table relayed to a queue (Kafka, RabbitMQ, or cloud equivalent). This one decision makes AI drafts, reverse-logistics states and contractor actions sync cleanly offline.
3. **Evidence store.** Media should be content-addressed (SHA-256 at capture). Store pHash/dHash, EXIF, GPS, device ID and a server receipt timestamp in metadata. Use S3-compatible storage (AWS S3, Azure Blob via an adapter, GCS, or MinIO on-prem). Computing hashes at capture is what makes duplicate detection possible later.
4. **Media pipeline.** Upload in chunks with resume (tus protocol or S3 multipart), compress on device, and queue background work (WorkManager / BGTaskScheduler). Voice notes and video snapshots use the same pipeline.
5. **AI provider abstraction.** Use one internal interface (`transcribe()`, `extract(schema)`, `classifyImage()`, `embed()`) with routing driven by a per-tenant policy: `cloud-global | india-region | self-hosted | on-device-only`. See the dedicated section below.
6. **Connector SPI + template engine.** Connectors and industry templates are both "configuration over code". Build the JSON-Schema-driven form/checklist engine in Phase 1 so templates and AI form-filling target the same schema.
7. **Backend stack (any).** The existing EX backend is .NET, and that is fine for the core. Python (FastAPI) suits the AI/ML and optimisation services. The JVM (Kotlin/Java) is natural for Timefold and Camel. Deploy everything as containers on Kubernetes (EKS/AKS/GKE/OpenShift/on-prem k3s) so one artefact works on every cloud and in PSU data centres. Cloud-specific services (Cognito, Azure AD B2C, Firebase) are flagged where used. Keep Keycloak as the portable identity option.

## PHASE 1 (MVP) — feature options

*Added section. It follows the same format as Phase 2 and Phase 3: recommended option on top, then open-source, buy and third-party options for each feature. Sources for this section are listed at the end under "Phase 1 section sources" as [P1-n]. Prices were checked in late 2026; re-check before quoting clients.*

### Phase 1 summary table

| # | Feature | Recommended option | Top open-source alternative | Top buy option | Verdict | Effort (person-weeks) |
|---|---|---|---|---|---|---|
| P1.1 | Native Android & iOS field app | Native UI (Jetpack Compose + SwiftUI); optional Kotlin Multiplatform (KMP) shared core for data model, sync and form rules | Compose, SwiftUI, KMP, SQLDelight/Room, GRDB | MDM: Microsoft Intune, Workspace ONE, Scalefusion; Android Enterprise (free) | Build | 8–12 (both shells) |
| P1.2 | Jobs from one ERP connector, found by job ID | Connector SPI + first adapter for the pilot client's system (SAP OData/BAPI most likely); local job index searchable by job ID; CSV/API import as pilot fallback | Apache Camel, Debezium/Kafka | Client's own SAP Integration Suite / OIC / IntegrationHub | Build | 6–10 |
| P1.3 | Offline execution | Own SQLite outbox sync (Room/GRDB or SQLDelight) with server-authoritative API | PowerSync Open Edition (service FSL, SDKs Apache 2.0); Couchbase Lite CE | PowerSync Cloud/Enterprise; Couchbase Enterprise; Ditto (peer-to-peer) | Build (or PowerSync if backend DB fits) | 6–8 |
| P1.4 | Photo evidence (time + GPS) | Custom in-app camera (CameraX / AVFoundation), watermark copy, SHA-256 + pHash at capture, device-key signature + Play Integrity / App Attest | C2PA Android library + c2pa-rs (Content Credentials) | Truepic Lens SDK (C2PA secure capture) | Build; buy Truepic only for high-assurance clients | 4–5 |
| P1.5 | Geofenced check-in | On-tap location fix + accuracy-aware distance check + mock-location and integrity checks; QR/NFC site tag fallback | OS APIs (Fused Location, Core Location), RootBeer | Radar (geofencing + Fraud), Mappls geofence APIs | Build; Radar optional | 2–3 |
| P1.6 | Customer signature & OTP | Drawn signature in a hashed PDF report + OTP to the customer's registered number via WhatsApp authentication template, SMS fallback | android-signaturepad, PencilKit/Canvas, PDFsharp/QuestPDF | MSG91, Gupshup, Message Central, Kaleyra, Exotel; Meta WhatsApp Cloud API or a BSP | Build + buy messaging | 3–4 |
| P1.7 | Safety checklists (hard block) | Own JSON-Schema form engine with native renderers; job state machine blocks "Start work" until checklist passes | ODK Collect/JavaRosa + XLSForm (Apache 2.0) as reference; SurveyJS Form Library (MIT) for web builder | Integrate client permit systems (e.g. Prometheus ePAS) where they exist | Build | 6–8 |
| P1.8 | SOS | Long-press SOS → backend escalation (push, SMS, auto voice call) + timed check-ins watched by the server; SMS composer and call fallback when offline | — | Exotel/Twilio voice; SHEQSY (SafetyCulture), Blackline devices for high-risk sites | Build + buy voice/SMS | 3–4 |
| P1.9 | Serial scan: issue, install, return | Google ML Kit barcode + text recognition (free, on-device); custody ledger with variance | ZXing (Apache 2.0) | Scandit, Scanbot (Apryse), Dynamsoft | Build on ML Kit; buy SDK only for hard labels | 6–8 (scan + ledger) |
| P1.10 | Tutorials (guides & videos) | Reuse EX learning module; short HLS/MP4 clips downloaded on Wi-Fi, linked to asset/job step | ffmpeg + S3/MinIO + CDN; Media3 ExoPlayer | Gumlet, VdoCipher (Indian), Mux, Cloudflare Stream, Bunny Stream | Build on storage; buy video platform if no EX module | 3–4 |
| P1.11 | Basic admin panel & KPIs | Admin in the EX web stack + KPIs computed in backend; Apache Superset embedded for analytics | Apache Superset (Apache 2.0), React-admin/Refine (MIT), MapLibre | Power BI Embedded (Microsoft clients), Preset, Metabase Pro | Build | 6–8 |

**Phase 1 total:** roughly 53–75 person-weeks. With 6–7 engineers in parallel, that fits the 3–4 month MVP window in your blueprint.

### P1.1 Native Android and iOS field app

**What it should do.** A separate technician app (not a tab inside the office EX app), built in Kotlin and Swift. Must-haves for Indian technicians: runs on low-end Android (2–3 GB RAM, Android 8+), small download (Android App Bundle, on-demand language and video packs), Indian-language UI chosen at OTP login, large touch targets, high-contrast "sunlight" theme, one-handed use, and the home-screen widget from the blueprint (next job, punch-in, SOS, pending returns). It must also work on company devices managed by MDM and on personal phones (BYOD) with an Android work profile.

**Recommended option (top): native UI on each platform (Jetpack Compose on Android, SwiftUI on iOS), with an optional Kotlin Multiplatform (KMP) shared core.** Keep the screens fully native, as with your EX app. Put the parts that must behave identically on both platforms into one shared Kotlin module: the canonical data model, the sync outbox, form/checklist rules and validation. KMP compiles to a normal iOS framework, so Swift developers call it like any other library. Sync vendors are moving the same way: the PowerSync Swift SDK is built on its KMP SDK [P1-2], and Ditto rewrote its Android SDK in KMP in v5 [P1-6]. If the iOS team prefers pure Swift, keep two codebases but drive both from the same JSON schemas so behaviour cannot drift.

**Open-source.** Jetpack Compose and SwiftUI (platform); Kotlin Multiplatform (Apache 2.0); SQLDelight (Apache 2.0) or Room (Android) and GRDB (MIT) on iOS; Hilt/Koin for dependency injection.

**Buy / third-party.** MDM for company devices: Android Enterprise (free from Google), Microsoft Intune, VMware/Omnissa Workspace ONE, Scalefusion (Indian MDM vendor). Crash reporting: Firebase Crashlytics (free) or Sentry. Push: FCM and APNs (free).

**Verdict/effort/risks.** Build. 4–6 person-weeks per platform for the app shell, navigation, login, i18n, widget and design system. Risks: aggressive battery management on Xiaomi/Oppo/Vivo/Realme phones that kills background sync (test on the 5–6 most common low-end models and guide users to whitelist the app); app size creep from bundled videos and ML models (download them on demand).

### P1.2 Jobs from one ERP connector, found by job ID

**What it should do.** Pull assigned jobs from one client system (SAP, Oracle or ServiceNow) into the app, keyed to the ERP's own job/work-order number. The technician can search by job ID (typed, or by scanning a barcode/QR on the job sheet). Write back status, time, readings, parts used and evidence links. When a job ID is not on the device yet, the app fetches it on demand if online.

**Recommended option (top): build the connector SPI now (see Phase 1 decision 6) and the first adapter for the pilot client's system.** For most Indian enterprises this will be SAP: OData services (e.g. maintenance order APIs) on S/4HANA, or BAPIs/RFC via SAP Cloud Connector for ECC on-prem. The interface table under P2.5 applies here too. On the device, keep a local job index (SQLite with full-text search) so search by job ID works offline. For pilots where API access is slow to arrive, accept a CSV/Excel or simple REST import of the day's jobs so field testing can start.

**Open-source.** Apache Camel (Apache 2.0) for SAP/Salesforce/ServiceNow components; Debezium + Kafka (Apache 2.0) where only database access exists.

**Buy.** Use the client's own integration platform if they have one (SAP Integration Suite, Oracle Integration Cloud, ServiceNow IntegrationHub, MuleSoft, Boomi). Your canonical APIs become their mapping target, so your cost is lower.

**Verdict/effort/risks.** Build. 6–10 person-weeks for the first production system. Risks: test-system access delays (write them into the SOW), client custom fields, and SAP licensing for third-party writes (let the client's SAP team confirm).

### P1.3 Offline execution

**What it should do.** A technician can open, run and close a whole job with no signal: checklists, photos, readings, signatures, parts scans. Every change is saved on the phone first, shown as "Saved on phone ✓", and sent when the network returns, with a visible sync status. Sync must survive app kills and phone restarts, never lose data, and resolve conflicts by the blueprint rules (technician owns execution fields, server owns assignment; evidence and stock movements are append-only).

**Recommended option (top): your own SQLite outbox sync.** Room (Android) / GRDB (iOS), or SQLDelight inside a KMP core. Each action is an append-only event with a client UUID; the server applies it idempotently and returns the authoritative state. Background upload via WorkManager (Android) and BGTaskScheduler / background URLSession (iOS). This matches Phase 1 decision 2, has no licence cost, and runs the same on every cloud and on-prem.

**Alternatives (all options).**

| Option | Licence / price | Native Swift & Kotlin | Fit |
|---|---|---|---|
| **PowerSync** | Client SDKs Apache 2.0; PowerSync Service under the Functional Source License (source-available) in the free self-hosted Open Edition; paid Cloud and Enterprise Self-Hosted editions [P1-1][P1-3] | Swift and Kotlin SDKs both listed as GA [P1-2] | Strong if your backend database is Postgres, MongoDB, MySQL or SQL Server. Server-authoritative writes suit enterprise jobs. Saves 3–4 weeks of sync engineering. |
| **Couchbase Lite + Sync Gateway** | Community Edition free under Couchbase's own community licence; it may not be used for a workload also supported by a paid Couchbase offering [P1-5]. Enterprise adds database encryption and peer-to-peer sync [P1-4] | Native iOS and Android | Mature document sync. Needs Couchbase on the server side; licence terms need care for a resold product. |
| **Ditto** | Commercial; free cloud tier of 10 device connections, enterprise pricing on request [P1-7] | Swift 6 SDK and a Kotlin Multiplatform Android SDK (v5) [P1-6] | Unique peer-to-peer sync over Bluetooth/Wi-Fi between nearby phones. Useful for crews underground or in plants with no network at all. |
| **ObjectBox Sync** | Commercial | Native | Fast on-device database with paid sync. |
| **MongoDB Atlas Device Sync (Realm)** | Device Sync reached end-of-life on 30 Sept 2025 (see blueprint §9.1) | — | Avoid. |

**Verdict/effort/risks.** Build (6–8 person-weeks), or use PowerSync if the backend database fits and you want to save time. Risks: OEM battery killers delaying background sync; large photo queues on slow links (upload metadata first, media after); clock tampering (record device time, boot time and server receipt time).

### P1.4 Photo evidence (before/after, time and GPS stamped)

**What it should do.** Required before/after photos per step, taken only with the in-app camera (no gallery). Each photo carries time, GPS, accuracy, job ID and device ID, burned onto a visible copy while the original and EXIF are kept. A SHA-256 hash is computed at capture and stored with the queued record so the server can check it later. Photos are compressed for low-end phones and slow links.

**Recommended option (top): build a custom capture pipeline.** CameraX (Android) and AVFoundation (iOS). At capture: compute SHA-256 and pHash/dHash (Phase 1 decision 3); sign the hash with a device-bound key (Android Keystore/StrongBox, iOS Secure Enclave); attach a Play Integrity token (Android) or App Attest assertion (iOS) so the server knows the app and device are genuine; record device time plus time since boot. Compress to WebP/HEIC at about 300–500 KB. This gives tamper-evident evidence at no licence cost and feeds P2.2 duplicate detection directly.

**Premium option: C2PA Content Credentials.** C2PA is the open standard for signed media provenance. **Truepic Lens SDK** replaces the native camera in your app, signs C2PA Content Credentials on the device straight after capture, works online and offline, and has native Android and iOS support [P1-8]. Price is quote-based. The open-source route is the C2PA Android library: the c2pa-android-example app shows CameraX capture, location fetch and on-device signing [P1-9]. Google's Pixel 10 camera now adds Content Credentials to photos [P1-10], but that only helps on flagship Pixels, not on the low-end phones most technicians carry.

**Open-source.** CameraX, AVFoundation, OpenCV (Apache 2.0) for later checks, C2PA Android library and c2pa-rs (check licence per release).

**Buy.** Truepic Lens (C2PA secure capture). Storage: AWS S3, Azure Blob, Google Cloud Storage, or MinIO on-prem.

**Verdict/effort/risks.** Build (4–5 person-weeks). Offer Truepic/C2PA as an upgrade for clients who need court-grade evidence (insurance, regulators). Risks: GPS is weak indoors (store accuracy, and allow a site QR/NFC tag as a second proof); photos of screens defeat EXIF (use in-app camera only plus P2.2 checks).

### P1.5 Geofenced check-in

**What it should do.** Check-in works only when the technician is actually at the site. It records time, location, accuracy and how location was obtained, and blocks or flags spoofed locations. Location is collected only during duty hours and for job purposes (DPDP).

**Recommended option (top): an on-tap location check, not OS geofence monitoring.** When the technician taps "Check in", request a fresh high-accuracy fix (Fused Location Provider on Android, Core Location on iOS), compute distance to the site coordinates, and pass if it is within the site radius plus the fix's accuracy. Reject if the location is mocked (Android `Location.isMock()`), and attach a Play Integrity / App Attest token. Use OS geofences only to prompt "You have arrived" for the next few sites, because the platforms limit them: Android allows 100 geofences per app and needs "Allow all the time" background location on Android 10+, and Google recommends a radius of at least 100 m [P1-11]; iOS monitors at most 20 regions or conditions at once, including with the newer CLMonitor [P1-12]. Fallbacks for basements and plants with no GPS: scan a QR/NFC tag fixed at the site, match a known Wi-Fi network, or supervisor override with a reason (all logged).

**Open-source.** Platform location APIs; RootBeer (Apache 2.0) for root detection; OpenStreetMap/Nominatim for geocoding (ODbL data).

**Buy.** **Radar**: geofencing and location-tracking SDKs start at $0.02 per monthly tracked user, and fraud prevention (location verification) at $0.04 per monthly tracked user [P1-13]. Its Fraud feature, on the Enterprise plan, exposes a `mocked` flag and detects GPS spoofing, VPN/proxy use and device tampering [P1-14]. **Mappls (MapmyIndia)** for Indian address geocoding and geofence APIs; Google Maps Platform for geocoding.

**Verdict/effort/risks.** Build (2–3 person-weeks); Radar is optional if spoofing is a major problem for a client. Risks: poor site coordinates in ERP master data (capture a GPS pin on the first verified visit and reuse it); rooted phones that hide mock locations (combine integrity verdicts, cell/Wi-Fi consistency and impossible-travel checks, as in blueprint §3.2).

### P1.6 Customer signature and OTP

**What it should do.** At job close, the customer reviews a short service report in their language, then signs on screen, or confirms with a one-time code sent to their registered mobile number (from the ERP, never typed in by the technician). The signed report is a hashed PDF sent by WhatsApp/SMS/email. Per blueprint §3.3, a drawn signature is evidence, not a Section 3A electronic signature; Aadhaar eSign comes later for high-value documents.

**Recommended option (top): drawn signature + OTP through WhatsApp first, SMS fallback.** Capture the signature as vector strokes plus PNG, embed it in the PDF report with job ID, time, GPS and hash. Send the OTP as a WhatsApp authentication template; in India the list rate for authentication messages is ₹0.1150 per delivered message, falling by up to 30% with monthly volume [P1-16]. Note that Meta charges a much higher "authentication-international" rate for India in some cases, so send from an Indian business entity [P1-17]. If WhatsApp fails, fall back to SMS OTP. SMS OTP in India costs about ₹0.10–₹0.45 per delivered message in 2026, depending on route and provider [P1-19]; MSG91 lists ₹0.25 per SMS at 5,000 falling to ₹0.16 at its top slab, plus 18% GST [P1-18]. Every SMS sender needs DLT registration first [P1-20]. **When the technician has no signal**, mark the job "pending customer confirmation": the server sends the OTP or a confirmation link as soon as the job syncs, with a deadline.

**Open-source.** android-signaturepad (Apache 2.0) or a Compose Canvas; PencilKit or a simple drawing view on iOS; PDF generation on device with Android `PdfDocument` and iOS PDFKit, or on the server with PDFsharp (MIT) or QuestPDF (.NET; free community licence below a revenue threshold, so check it). Avoid iText for a closed product unless you buy its commercial licence (AGPL).

**Buy.** SMS: MSG91, Gupshup, Message Central, Kaleyra, Exotel; Twilio costs more for India ($0.0832 per SMS [P1-20]). WhatsApp: Meta Cloud API directly, or a BSP (Gupshup, Interakt, AiSensy, Wati). Aadhaar eSign ESP in Phase 2.

**Verdict/effort/risks.** Build + buy messaging. 3–4 person-weeks. **Cost:** 5,000 technicians × 5 jobs × 26 days ≈ 650,000 OTPs/month ≈ ₹75,000/month on the WhatsApp list rate before volume discounts, or about ₹1.04 lakh + GST on SMS at ₹0.16. Risks: wrong customer phone numbers in ERP (let the supervisor correct them, with an audit trail); DLT template approval delays (register early).

### P1.7 Safety checklists (hard block)

**What it should do.** Before "Start work" is enabled, the technician must complete the safety checklist for that job type and site: PPE, isolation/LOTO, gas test, permit number, toolbox talk. Rules: required photos on some items, numeric readings with go/no-go limits, a "stop work" answer that escalates to a supervisor, second-person verification where needed, and a full audit trail. Checklists are versioned templates that client HSE teams can edit.

**Recommended option (top): your own JSON-Schema form engine (Phase 1 decision 6) with native renderers in Compose and SwiftUI.** The job state machine refuses the "Started" transition until the checklist submission is "Passed", both on the device (offline) and again on the server. Build a simple web builder for client HSE teams, and allow import from Excel so they can start from their existing paper checklists. The same engine later carries industry templates (P3.5) and AI form filling (P2.1).

**Open-source references.** ODK (XForms/XLSForm standard; ODK Collect and the JavaRosa form engine for Android, Apache 2.0): XLSForm authoring in Excel suits HSE teams, and it is a proven model for offline forms with skip logic and constraints. SurveyJS Form Library (MIT; its visual Creator is commercial) or JSON Forms (MIT) for the web builder.

**Buy / integrate.** Where a client already runs a permit-to-work system, integrate rather than duplicate: for example Prometheus ePAS, which covers risk assessments, work-permit planning and approval, and isolation verification online and offline [P1-32]. Check the permit's status by API and show it as one checklist item.

**Verdict/effort/risks.** Build. 6–8 person-weeks (engine, two renderers, web builder). Risks: checklists so long that technicians tick everything without reading (keep them short, require photos on critical items, review "always yes" patterns in KPIs); template changes mid-job (pin the version at job start).

### P1.8 SOS for lone or remote workers

**What it should do.** One action (long-press for 3 seconds on the widget or app button) raises an alarm with the technician's location, job, battery level and time. A supervisor chain is alerted until someone acknowledges. Timed check-ins ("I'm OK" every N minutes in confined spaces or remote sites) raise an alarm when missed. It must still work with weak or no data.

**Recommended option (top): app SOS + server-side escalation + offline fallbacks.**
- Online: the app sends the SOS event over data. The backend escalates by push, SMS and an automated voice call (Exotel or Twilio) to the supervisor chain, repeating until acknowledged.
- Timed check-ins are watched by the server, so a missed check-in raises an alarm even if the phone is broken or switched off.
- No data: open a pre-filled SMS to the supervisor (Android SMS intent, iOS `MFMessageComposeViewController`; the technician taps Send), plus one-tap calls to the supervisor and 112.
- Do not plan on silent automatic SMS from the app: Google Play only lets apps request SMS permissions if they are the default SMS, phone or assistant handler, apart from listed exceptions that need Play review [P1-15]. iOS does not allow silent SMS either.
- Fall detection (accelerometer) can come in Phase 2.
- Note that the power-sector template (P3.5) forbids lone working, so SOS there complements the buddy rule rather than replacing it.

**Buy / third-party.** Voice/SMS escalation: Exotel, Twilio, MSG91. Ready-made lone-worker apps such as SHEQSY (by SafetyCulture; premium plan listed at $10/user/month) [P1-33], StaySafe or Ok Alone, if a client already uses one. Dedicated devices for high-risk sites: Blackline Safety wearables with built-in SOS and gas detection (see P3.3).

**Verdict/effort/risks.** Build + buy voice/SMS. 3–4 person-weeks. Risks: false alarms (add a countdown and cancel step); supervisors not answering (escalation chain with time limits); the DPDP purpose limit on location (collect continuous location only while SOS or check-in mode is on).

### P1.9 Serial scan for issue, install and return

**What it should do.** Scan barcodes/QR/serial plates when parts are issued to the technician, installed at a job, removed (old/faulty) or returned. The app enforces custody rules: a job can't close until every part used is scanned from the technician's own stock, and you can't install a serial you don't hold. End of day or week: Issued − Installed − Returned − Transferred = Variance, with tasks and alerts for any gap (blueprint §4.1).

**Recommended option (top): Google ML Kit barcode scanning + text recognition, plus your own custody ledger.** ML Kit runs fully on-device on Android and iOS and is free, though it is not open source [P1-23]. It comes with no scanning UI and no dedicated enterprise support [P1-22]. Add ML Kit text recognition (OCR) for serial numbers printed without a barcode. On iOS, Apple VisionKit's data scanner is an alternative. On rugged Zebra/Honeywell devices, receive scans from the hardware scanner (e.g. Zebra DataWedge intents). Store stock movements as ledger entries, never as overwritten balances.

**Open-source.** ZXing (Apache 2.0; zxing-android-embedded, ZXingObjC). Fine for clean QR/Code 128 labels; weaker on damaged labels.

**Buy.** Scandit, Scanbot SDK (now owned by Apryse) and Dynamsoft. Commercial SDKs usually use annual licences priced on devices, scan volume or app usage [P1-21]; Scanbot sells unlimited scanning for a flat annual fee [P1-22]. Buy one only if a client's labels are damaged, tiny or curved, need batch scanning, or use formats ML Kit reads poorly (for example, Scanbot reports a retailer that could not read GS1 DataBar codes with ML Kit [P1-22]).

**Verdict/effort/risks.** Build on ML Kit. 3–4 person-weeks for scanning + 3–4 for the custody ledger and variance reports. Risks: serials missing from ERP master data (allow "unknown serial" with photo and supervisor approval); shared stock between crew members (support transfers between technicians with scan + OTP).

### P1.10 Tutorials (short how-to guides and videos)

**What it should do.** 30–90 second videos and step-by-step picture guides in local languages, linked to the asset type and the checklist/job step where they are needed. They are downloaded on Wi-Fi and play offline. Viewing is tracked as learning records in the EX platform (useful for contractor induction in P2.4).

**Recommended option (top): reuse the EX platform's learning module if it has one; otherwise store videos yourself.** Transcode each clip with ffmpeg to small 360p/480p HLS or MP4 renditions for low-end phones; store them in S3/Blob/GCS/MinIO behind a CDN; download for offline use with Media3 ExoPlayer's download manager (Android) and AVAssetDownloadURLSession (iOS). Picture guides reuse the form engine (one step, one image, one instruction). No DRM is needed for most internal training. Use DRM only if an OEM's manuals are confidential.

**Open-source.** ffmpeg (LGPL/GPL depending on build), Media3 ExoPlayer (Apache 2.0), MinIO, PeerTube (self-hosted video, AGPL; hosting only).

**Buy.** Video platforms with mobile SDKs and offline download:
- **Gumlet** (Indian-founded): new pricing in May 2026, with DRM unbundled into a $99/month add-on [P1-24][P1-25].
- **VdoCipher** (Indian): includes DRM, watermarking and mobile SDKs with offline DRM download on every plan from $149/year [P1-26].
- **Cloudflare Stream**: about $5 per 1,000 minutes stored and $1 per 1,000 minutes delivered [P1-27].
- **Bunny Stream**: storage at $0.01/GB [P1-27].
- **Mux**: per-minute pricing.

**Verdict/effort/risks.** Build on storage + CDN (3–4 person-weeks); buy a video platform only if there is no EX learning module and the client wants analytics. Risks: content production is the real bottleneck (record clips with the anchor client's best technicians, in Hindi + one regional language first); storage on 32 GB phones (let users remove downloaded packs).

### P1.11 Basic admin panel and KPIs

**What it should do.** A web panel for supervisors and dispatchers: today's jobs on a list and a map; job detail with evidence, checklist answers, signatures and sync status; exceptions (blocked jobs, SOS, failed check-ins, stock variance); and core KPIs from blueprint §5.1 (first-time fix, repeat visits, SLA compliance, evidence completeness, inventory variance, safety compliance, wrench vs travel time). Strict role and tenant separation.

**Recommended option (top): build the admin in your EX web stack, compute KPIs in the backend, and embed Apache Superset for analytics.** Compute KPIs as SQL views or scheduled jobs from the event store, so the same numbers feed the panel, exports and client reports. Superset is Apache 2.0 licensed, so you can run it and embed it in your product without licence fees, using its embedded SDK and guest tokens [P1-31][P1-28]. Maps: MapLibre GL or Leaflet with OSM or Mappls tiles.

**Open-source.** Apache Superset (Apache 2.0); React-admin or Refine (MIT) for CRUD screens; MapLibre GL (BSD) and Leaflet (BSD-2). **Licence warning:** Metabase is AGPL. Its free Embedding License requires keeping the "Powered by Metabase" logo; removing it needs a paid licence [P1-29]. SSO and embedding sit on Metabase Pro, about $575 base + $12/user [P1-30]. Grafana is AGPL too.

**Buy.** Power BI Embedded (for Microsoft-centric clients); Preset (hosted Superset), with embedded dashboard viewer licences from $500/month for 50 viewers [P1-28]; Metabase Pro; Retool for internal tools.

**Verdict/effort/risks.** Build. 6–8 person-weeks for the panel + 2–3 for embedded analytics. Risks: KPI definitions disputed by clients (agree on definitions in the SOW, e.g. FTFR on a 30-day window); multi-tenant data leaks in embedded dashboards (enforce row-level security per tenant and test it).

## Sequencing & dependencies

**Phase 2 order:**
1. **P2.5 ERP connector #2** (unlocks new logos, reuses the Phase 1 SPI).
2. **P2.2 photo checks** (cheap, on-device, immediate audit value; needs the evidence hashes from Phase 1).
3. **P2.1 voice + AI form filling** (needs the form engine + AI abstraction; pilot in Hindi + one regional language).
4. **P2.4 contractor portal** (needs Party model and RBAC; strongly tied to OSH Code compliance selling).
5. **P2.6 reverse logistics** (needs serial/stock events from Phase 1 and connectors).
6. **P2.3 video assist** (independent; slot in whenever a client asks; 4–6 weeks).

**Phase 3 order:** P3.5 templates first (sales accelerator, runs in parallel) → P3.3 BLE (gas detectors for O&G/mining) → P3.1 scheduling (needs clean skills/location data and 2–3 months of job history) → P3.2 predictive kits (needs 6–12 months of parts-consumption data from P2.6) → P3.4 AR (only on client demand).

## Cross-cutting: AI provider abstraction

Every AI call goes through one gateway service. The gateway reads the tenant's **data-residency policy** and routes to an allowed provider. It also logs prompts and outputs for audit (stored in-region) and strips personal data (names, phone numbers, Aadhaar numbers) before any call to a global provider.

| Client constraint | Typical clients | Speech-to-text | Form extraction (LLM) | Vision | Video |
|---|---|---|---|---|---|
| **A. Global cloud OK** (contractual DPA, no residency clause) | Industrial OEMs, telecom, pest-control MNCs | Sarvam, Google Chirp, Azure Speech, AWS Transcribe, OpenAI | OpenAI, Anthropic, Gemini, Azure OpenAI | Google Cloud Vision, Rekognition, Azure AI Vision | 100ms, Agora, Daily, Zoom |
| **B. India-hosted required** | Most large Indian enterprises, many PSU subsidiaries | Sarvam (Indian), Bhashini, Azure/Google/AWS India regions (verify model availability per region) | Sarvam 105B/30B API; Azure OpenAI / Bedrock / Vertex in Indian regions where the model is offered | Cloud vision in India regions; self-hosted | 100ms (Indian company; confirm media-server region), LiveKit Cloud with region pinning |
| **C. Self-hosted / on-prem / air-gapped** | HPCL/BPCL-type PSUs, NTPC-type, defence-adjacent mining | IndicConformer (MIT) on GPU/CPU; whisper.cpp; Vosk (offline, lighter) | Sarvam 30B (Apache 2.0), Qwen, Llama, Gemma via vLLM/Ollama on client GPUs | OpenCV + permissive models (RT-DETR, MobileNet) | Self-hosted LiveKit or Jitsi |
| **D. On-device only** | Lone-worker/no-network sites; strict PSUs | IndicConformer int8 via sherpa-onnx; Android ML Kit GenAI speech (basic mode, API 31+); Apple Speech framework | Apple Foundation Models (iOS 26, Apple Intelligence devices); ML Kit Prompt API / Gemini Nano (best on Pixel 10); otherwise rules/regex templates | ML Kit, Apple Vision/Core ML, LiteRT | Not applicable |

**DPDP Act 2023 / DPDP Rules 2025 implications.** The Rules were notified on 13 Nov 2025 (G.S.R. 846(E)) with phased commencement.[1][2] The Data Protection Board took effect immediately. The Consent Manager framework comes after ~12 months (Nov 2026).[3] Core Data Fiduciary duties (notice, consent, security safeguards, breach intimation, retention, rights) apply from **13 May 2027**.[4][5][6][3] A MeitY consultation in January 2026 proposed bringing this forward to 12 months, but that was not confirmed by gazette notification, so plan for the earlier date as a buffer.[1] Cross-border transfer works on a **blacklist model**: transfers are allowed unless the government restricts a country.[6] So global AI APIs are not illegal, but enterprise contracts and sectoral rules often are stricter. In practice your client is the Data Fiduciary and you are a Data Processor. Voice recordings, face-in-photo, GPS trails and Aadhaar data are personal data. You need purpose-limited retention (e.g., auto-delete raw audio after transcript confirmation), in-region logs, breach-notification runbooks (DPDP Rules 2025 Rule 7(2) requires a first notice to the Board "without delay" and a detailed report within 72 hours of becoming aware of the breach, unless the Board allows longer), and per-tenant routing. If a client is designated a Significant Data Fiduciary, expect DPIA/audit demands to flow down to you.

## PHASE 2

### P2.1 Voice input and AI form filling

**What it should do.** The technician taps a mic (or takes a photo of a nameplate, meter or handwritten sheet) and speaks naturally in Hindi, Tamil, Marathi, Bengali, Telugu, Kannada, etc., often mixed with English technical words ("compressor ka pressure 7 bar hai, gasket replace kiya"). The app records audio offline and queues it. When connected, it transcribes, extracts values into the job's JSON-Schema form (readings, parts used, failure code, remarks) and shows a **draft with each field highlighted**. The technician confirms or edits every AI-filled field before submit. Must-haves: push-to-talk with a noise-robust setting; keyword biasing for asset names, part numbers and failure codes; units normalisation; numbers spoken in Indian styles ("saadhe saat"); a confidence score per field; never auto-submit; keep audio until confirmed, then delete according to the retention policy; work on 2–3 GB RAM Android phones.

**Competitors.** SAP Service and Asset Manager 2511.2 added "AI-assisted job completion": the app converts speech to text and uses AI to generate job-completion and notification details. It also adds Joule (equipment history, document lookup, work-order summaries).[7] Salesforce Field Service offers Agentforce Pre-Work Brief (read aloud) and Post-Work Summary in an offline-first app, as an add-on at **$125/user/month** (Agentforce for Field Service).[8] IBM Maximo 9.1 added a watsonx-based AI assistant in Manage, but the mobile assistant **works online only**.[9] None of these is strong on code-mixed Indian languages, and that is your opening.

**Recommended option (top): Hybrid "capture offline → India-hosted STT → constrained LLM extraction".**
- STT: **Sarvam Saaras V4** (launched Sept 2026). It covers 22 Indian languages + English, auto language detection, code-mix output modes, keyterm biasing up to 50 terms, and claimed <150 ms streaming latency.[10][11] Pricing on Sarvam's page is **₹30/hour** (₹45 with diarisation), billed per second.[12][10] Saaras V4 is API-only today; Sarvam's self-hosting documentation covers v3.[11] Saarika v2.5 is now deprecated. In an independent Bangla benchmark (Sept 2026), Sarvam's saarika:v2.5 had the best accuracy among those tested (6.9% CER).[13]
- Extraction: send the transcript + form schema to an LLM with **structured/JSON-schema output**. Defaults: Sarvam 105B API (INR-billed) for India-hosted tenants; a small open model (Sarvam 30B, Qwen) via vLLM for self-hosted tenants; GPT/Claude/Gemini for global tenants.
- Why: best Indian-language accuracy per rupee, INR billing, an Indian company (residency story), and it works on any phone because the phone only records audio.

**Open-source alternatives.**

| Component | Licence | Maturity | iOS/Android | Offline? |
|---|---|---|---|---|
| AI4Bharat IndicConformer-600M multilingual (22 languages, hybrid CTC/RNNT) | MIT (training data IndicVoices CC-BY-4.0, credit it)[14][15] | Active, government-backed (also listed on India's AIKosh)[16] | Via ONNX: int8 single-language CTC packs are ~131–138 MB in community builds using sherpa-onnx / onnxruntime-android[14][17] | Yes, on-device or on-prem |
| sherpa-onnx (runtime) | Apache 2.0 | Mature, active | Native Kotlin and Swift APIs | Yes |
| whisper.cpp / OpenAI Whisper; IndicWhisper fine-tunes | MIT | Very mature | Swift/Kotlin bindings exist | Yes, but weak on Indian code-mix and heavy on low-end phones |
| Vosk | Apache 2.0 | Mature, slower development | Android/iOS libraries | Yes, small models, limited Indic accuracy |
| Bhashini (government ASR/MT/TTS APIs; ULCA codebase MIT) | Free API with usage limits; separate commercial track | Government platform, variable SLA | REST only | No (cloud)[18] |
| LLMs for extraction: Sarvam 30B/105B (Apache 2.0, open-sourced Feb 2026), Qwen (Apache 2.0), Llama (community licence, check limits), Gemma (Gemma terms), Phi (MIT)[19] | Varies | Mature | Server; tiny variants possible on-device | Self-hosted yes |

**Buy options.** Sarvam API (₹30/hr STT; LLM tokens in INR; startup programme with 6–12 months of credits launched March 2026, so apply).[10][19] Google Speech-to-Text/Chirp, Azure Speech, AWS Transcribe: AssemblyAI's 2026 comparison lists Google Chirp 3 at $0.96/hour standard, AWS Transcribe at $0.36/hour batch and $0.60/hour streaming, and Azure at $1.00/hour real-time or $0.18/hour batch; other 2026 roundups list AWS standard tier 1 at $1.44/hour, so the gap with Sarvam depends heavily on mode and tier. Gnani.ai and Reverie are Indian enterprise speech vendors, quote-based. Deepgram Nova-3 covers only 11 of the 22 scheduled Indian languages.[11]

**On-device AI frameworks.** Android ML Kit GenAI Prompt API (Gemini Nano) supports typed structured output, but Google says it performs best on Pixel 10.[20][21] ML Kit GenAI Speech Recognition "basic mode" runs on most Android API 31+ devices, while "advanced mode" is Pixel 10 only.[22] Apple's Foundation Models framework (~3B parameters, iOS 26, Apple Intelligence devices only) offers guided generation into Swift structs.[23] Excellent on iPhones and flagships, **absent on the ₹8–12k Android phones most contract technicians carry.**

**Build/buy verdict.** Integrate STT and LLM; build the orchestration, schema prompts, confirmation UI, keyword lists per tenant and evaluation harness. **Effort:** 10–14 person-weeks for the cloud path (2 mobile, 1 backend/ML, 1 QA). Add 6–8 weeks for an optional on-device IndicConformer pack for 1–2 languages. **Key risks:** hallucinated values (mitigate with schema constraints, "only extract what was said", per-field confirmation, numeric range validation); dialect/noise accuracy (build a 200-clip test set per language from real sites before choosing a vendor); vendor model churn (Saarika deprecated within ~a year, so keep the abstraction).

**Native fit & offline.** Android: `AudioRecord` at 16 kHz mono, Opus/AAC compression, WorkManager upload. iOS: `AVAudioEngine`, BGTaskScheduler. Offline: the job stays "draft pending AI". The technician can fill fields manually any time. On-device mode uses sherpa-onnx with a downloadable language pack (Wi-Fi only, about 140 MB).

**Cost at scale.** Assume 1 minute of speech per job, 5 jobs/day, 26 days. 500 technicians ≈ 1,083 hours/month ≈ **₹32,500/month** STT. 5,000 technicians ≈ **₹3.25 lakh/month**. LLM extraction on short transcripts adds a small fraction of that. Self-hosting IndicConformer on one GPU node becomes cheaper only at several thousand active technicians, or when residency forces it.

### P2.2 AI photo checks and duplicate detection

**What it should do.** At capture time (offline): reject or warn on **blurry** photos (Laplacian variance below a calibrated threshold), too dark or overexposed images, and photos lacking GPS or far from the job geofence. Detect **reused photos**: the same image or a near-duplicate already attached to this or another job (perceptual hash Hamming distance), and gallery uploads where camera-only capture is required. Server-side: a cross-job, cross-technician near-duplicate index; "wrong photo" checks (expected subject: meter, panel, trap, splice tray, nameplate) via a classifier; optional OCR of meter or serial numbers to cross-check typed values. Show the reason in plain local language ("Photo dhundhli hai — dobara lein").

**Competitors.** The big FSM suites rely on photo attachments and generic AI; dedicated photo-fraud detection is mostly custom or done by niche vendors. This is a cheap differentiator for evidence-completeness KPIs.

**Recommended option (top): build on-device checks + server near-duplicate service.** Laplacian variance (OpenCV) + dHash/pHash computed at capture (already stored in the Phase 1 evidence metadata). On the server, a BK-tree or vector index (pgvector/FAISS) over hashes and CLIP-style embeddings for near-duplicates across jobs. Add a small fine-tuned classifier (MobileNet/EfficientNet-Lite via LiteRT/Core ML) per template for "expected subject". Use ML Kit text recognition (on-device) for meter/serial OCR.

**Open-source.** OpenCV (Apache 2.0; Android/iOS SDKs); imagehash (BSD-2, Python server side; port dHash to Kotlin/Swift in ~100 lines each); LiteRT/TensorFlow Lite (Apache 2.0); Core ML; FAISS (MIT); pgvector (PostgreSQL licence); CLIP/OpenCLIP (MIT) server-side embeddings. **Licence warning:** Ultralytics YOLO (v5/v8/11/26) is **AGPL-3.0**.[24] Ultralytics states that trained/fine-tuned models are AGPL by default, and closed-source apps, SaaS and internal tools need its paid Enterprise Licence.[25][26] YOLOv10 is also AGPL, and YOLO-NAS pretrained weights bar commercial use.[27][26] Use Apache-licensed detectors (Baidu's original RT-DETR, DAMO-YOLO, MobileNet-SSD) or buy the Ultralytics licence.[26][28]

**Buy options.** Google ML Kit (free, on-device, both platforms). Google Cloud Vision, AWS Rekognition, Azure AI Vision for label detection and moderation at per-image rates (India regions available on all three; check feature availability per region). Apple Vision (free, on-device, iOS).

**Verdict/effort/risks.** Build. 4–6 person-weeks for blur/exposure/hash/geofence checks on both platforms + server duplicate index. +4 weeks for per-template classifiers. Risks: false positives annoy technicians (start in "warn" mode and calibrate thresholds per device class); legitimate repeated scenes (same panel every month) need a per-asset whitelist; screenshots of photos defeat EXIF (use hash + camera-only capture intent + capture-time signing).

**Native/offline/cost.** Everything critical runs on-device in under 100 ms on low-end phones (Laplacian on a downscaled 512 px frame). The server cost is negligible: hash lookups. Cloud vision is only for the classifier fallback; at 5,000 technicians × 10 photos/day, prefer on-device models to avoid per-image fees.

### P2.3 Live video expert assist

**What it should do.** One-tap call from a job to a skill-matched expert (in-house or OEM). Rear-camera-first; adaptive bitrate down to 2G/3G-grade links; audio-only fallback; freeze-frame + draw annotations; torch control; snapshot to evidence; optional recording with consent (DPDP); call log on the work order; expert web console. Nice-to-have: live transcription/translation.

**Competitors.** Salesforce sells Visual Remote Assistant at $50/user/month.[8] Microsoft Dynamics 365 Remote Assist is **retired 31 Dec 2026**: no longer sold since 1 Nov 2025, and the apps stop functioning.[29][30] Microsoft points to Teams Mobile spatial annotation.[31] PTC moved Vuforia Chalk users to ServiceMax Zinc after Chalk's 31 Oct 2025 shutdown.[32] These exits are a selling point for an embedded, vendor-neutral call inside your app.

**Recommended option (top): 100ms SDK (Indian, Bengaluru-headquartered) for most tenants; self-hosted LiveKit for PSUs/on-prem.** 100ms has native iOS/Android SDKs, **$0.004 per participant-minute** after 10,000 free minutes/month, recording ~$0.0135/min, and 75% off audio-only.[33][34] LiveKit is Apache-2.0 open source with native Swift/Kotlin SDKs and the same SDK against self-hosted or Cloud. LiveKit Cloud lists ~$0.0004–$0.0005 per participant-minute plus a $50–$500 monthly tier.[35][36]

**Open-source.** LiveKit server (Apache 2.0, very active, Swift/Kotlin SDKs); Jitsi Meet (Apache 2.0, mobile SDKs, heavier to embed natively); mediasoup (ISC, server-only, you build clients); coturn (BSD) for TURN relays (essential behind PSU firewalls).

**Buy options (2026 list prices).**

| Vendor | Price | Notes |
|---|---|---|
| 100ms | $0.004/participant-min; 10k free[37] | Indian company; native SDKs[37] |
| Daily | $0.004 video; $0.00099 audio; 10k free[33] | Good developer experience |
| Agora | $3.99 per 1,000 HD min[35] | Strong in weak networks; China-origin, which some PSUs scrutinise |
| Zoom Video SDK | ~$0.0035 effective (credit plans)[36] | Familiar brand |
| Amazon Chime SDK | ~$0.0017[36] | AWS-only |
| LiveKit Cloud | ~$0.0004–0.0005 + tier[35] | Cheapest managed option |
| Vonage / Twilio Video Groups | ~$0.004 | Check product roadmap stability |

**Verdict/effort/risks.** Integrate. 4–6 person-weeks (both apps + expert web console + annotations via data channel). Risks: TURN/firewall at PSU sites; bandwidth at remote sites (offer "send 10-second clip + photos" async mode); recording consent/retention.

**Cost at scale.** If 10% of 5,000 technicians make one 15-minute two-party call daily: ~390k participant-minutes/month ≈ **$1,560/month on 100ms** or **~$200/month on LiveKit Cloud**, plus recording. At 500 technicians, 100ms's free tier covers much of it.

### P2.4 Contractor portal and onboarding

**What it should do.** A web portal for subcontractor firms: company KYB (PAN, GSTIN, Udyam, incorporation), labour licence/registration records, insurance and ESIC/EPF proofs. The firm then invites its technicians, who self-onboard on the app: DigiLocker-based ID (Aadhaar masked/offline XML, driving licence), photo liveness, skills/certifications (electrical permit holders, fumigation accreditation, gas-testing competence), and safety induction videos with a quiz (reuse Phase 1 tutorials). The client approves. Expiry tracking blocks job assignment when a licence, medical or certification lapses. Job dispatch to the contractor company, contractor-side dispatcher, rate cards and job-completion invoices. Strict data segregation (a contractor sees only its jobs).

**Why it matters in India now.** The **OSH Code 2020 came into force on 21 Nov 2025** and repealed the Contract Labour (Regulation and Abolition) Act 1970.[38][39][40] Contractor licensing now applies at **50 or more contract workers** (s.47), the licence lasts five years, and an all-India licence is available.[41][42] Under **s.54**, engaging contract labour through an unlicensed contractor is deemed a contravention by the *principal employer*.[39] State rules under the old Act continue where states have not finalised Code rules.[38][40][43] Clients need a system of record for contractor licences, worker lists and welfare compliance, so this is a compliance sale, not just convenience. SAP SSAM 2511 introduced a "Field Service Technician (External)" persona via FSM/crowd service, which confirms the direction.[44]

**Recommended option (top): build the portal; buy verification via one KYC aggregator.** DigiLocker: private organisations registered in India can apply as requesters through the API Setu partner portal (committee-reviewed; no published fee).[45] Aggregators already onboarded charge per pull: Eko's DigiLocker API starts at ₹2.50 per document (excl. GST) and eKYCNow (Message Central) charges ₹10 per document fetch with no setup fee, plus PAN/GST checks at a few rupees each. Choose an aggregator for speed and apply for direct requester status in parallel. Use an Aadhaar eSign ESP (via the same aggregators) for contractor agreements and digitally signed attendance/wage acknowledgements.

**Open-source.** Keycloak (Apache 2.0) for multi-tenant identity and contractor org hierarchies; Camunda 7 CE / Flowable (Apache 2.0) or a simple state machine for approval workflows; your form engine for induction quizzes.

**Buy.** IDfy, HyperVerge, Signzy, Karza (Perfios), Surepass, Sandbox.co.in, Deepvue: DigiLocker, PAN, GST, bank-account penny-drop, face match, court-record/background checks. Native iOS/Android SDKs are common (check per vendor). All are India-hosted. Pricing is volume-tiered; some impose monthly minimums (e.g., ₹3,000/month in one 2026 quote set).[46]

**Verdict/effort/risks.** Build + buy. 8–12 person-weeks. Risks: Aadhaar handling (never store full Aadhaar numbers; use masked/offline XML; UIDAI rules apply); DPDP consent for contractor workers' data; state-by-state variation in Code rules (keep compliance documents configurable per state).

**Cost.** ~₹20–50 per onboarded worker one-time for KYC. At 5,000 technicians with 30% annual churn, that is roughly ₹0.3–0.75 lakh/year, which is trivial.

### P2.5 More ERP connectors

**What it should do.** Two-way sync of work orders/operations, notifications, equipment/functional locations, materials/serials, time confirmations, goods issues/returns, measurement documents and attachments. Support delta pulls, push-back with retries, conflict rules, and mapping configuration per tenant.

**Target systems and interfaces.**

| System | Primary interface | Notes |
|---|---|---|
| SAP S/4HANA / ECC PM-CS | OData v2/v4 (API_MAINTENANCEORDER etc.), BAPIs/RFC via SAP Cloud Connector or SAP Integration Suite | PSUs often run ECC on-prem: expect RFC/IDoc and a VPN; SAP SSAM is your incumbent competitor |
| Oracle Fusion Field Service (ex-TOA) | REST APIs, Oracle Integration Cloud | Activity/resource model differs from SAP |
| ServiceNow FSM | Table/Scripted REST, IntegrationHub spokes | Easy auth (OAuth); rate limits |
| IBM Maximo (MAS 9.x) | REST/JSON API (OSLC object structures), Maximo Integration Framework | Maximo Mobile is offline-first; the AI assistant is online-only[9][47] |
| Salesforce Field Service | REST/Bulk/Pub-Sub APIs | Agentforce add-ons are priced per user |
| Microsoft Dynamics 365 Field Service | Dataverse Web API | Clients losing Remote Assist/Guides (31 Dec 2026) may want alternatives[48] |
| IFS Cloud | REST (OData) projections | Common in energy/utilities |

**Recommended option (top): your own connector SPI + adapters, deployed as a containerised "edge connector" that can run inside the client network.** This is crucial for PSUs, which will not open inbound ports. Use Apache Camel (Apache 2.0, has SAP, Salesforce, ServiceNow, Kafka components) where it saves time. When the client already owns SAP Integration Suite, MuleSoft, Boomi or OIC, publish your canonical APIs and let their team map, so your cost goes to zero.

**Open-source.** Apache Camel, Debezium + Kafka (CDC from on-prem databases where APIs are poor; Apache 2.0), n8n (fair-code "Sustainable Use" licence: not OSI open source, so do not embed it in a resold product without a commercial licence), Airbyte (mixed ELv2/MIT; mainly analytics ingestion, not transactional write-back).

**Buy.** SAP Integration Suite/BTP, Oracle Integration Cloud, ServiceNow IntegrationHub, MuleSoft, Boomi, Workato. All are quote/consumption-based and usually bought by the client.

**Verdict/effort/risks.** Build. 6–10 person-weeks per system for the first production tenant, 2–4 per subsequent tenant on the same system. Risks: client-specific customisation (Z-fields, user exits), test-system access delays (often the critical path: write it into SOWs), SAP licensing ("indirect access"/digital access documents: let the client's SAP team confirm licensing for third-party writes).

### P2.6 Full reverse logistics

**What it should do.** Capture a faulty or returned part at the job (scan serial, reason code, photo, fault notes from voice). Create a return line linked to the work order and the ERP return/RMA document. Track the chain of custody: technician → van/stores → regional warehouse → repair vendor/OEM → scrap or refurbished stock. Handover by QR/OTP at each hop. Courier legs via logistics APIs. Show "parts in transit with technician" ageing, core-return deadlines and warranty claim status. Feed outcomes (no-fault-found, repaired, scrapped) back into the predictive-kits data (P3.2). SAP SSAM 2511.2 added Outbound Delivery and Remote Kitting, so incumbents are moving here too.[7]

**Recommended option (top): build the return state machine in your platform; post to the client ERP's returns/RMA objects; integrate couriers only for parcel legs.** This reuses Phase 1 serial-scan and stock-variance events.

**Open-source.** Odoo Community (LGPLv3; inventory and RMA modules) as a light WMS for clients with no ERP warehouse module (rare in your segment) or as design reference; OpenBoxes (EPL; built for supply chains in health) for simple multi-site stock.

**Buy/integrate.** SAP returns (customer returns, returnable packaging, refurbishment orders), Oracle/ServiceNow/Maximo inventory transfers; Shiprocket and Delhivery APIs for pickups and tracking (per-shipment rates, India-only).

**Verdict/effort/risks.** Build. 6–8 person-weeks. Risks: ERP stock-posting mismatches (reconcile nightly), technicians hoarding faulty parts (ageing alerts + KPI), courier API variability.

## PHASE 3

### P3.1 Scheduling optimisation

**What it should do.** Assign jobs to technicians and sequence routes, respecting skills/certifications (including contractor licence validity from P2.4), SLA windows, shift and OSH-Code working-hour limits, parts on van, multi-technician jobs, priority/emergency insertion, and travel time on Indian roads. Replan intra-day. Explain why a job went to someone. Keep a dispatcher override.

**Competitors.** SAP Field Service and Asset Management (renamed from SAP FSM) release 2605 added AI-assisted dispatching with natural-language filtering and route-aware travel times. A Joule Field Service Dispatcher agent is part of SAP's agent line-up.[49][50] Salesforce's Scheduling Console uses Agentforce to surface the nearest qualified technicians.[51] Maximo 9.1 added travel-time calculation between service addresses.[52]

**Recommended option (top): Timefold Solver Community (Apache 2.0; continuation of OptaPlanner, Java/Kotlin, also Python) + self-hosted OSRM or Valhalla on OpenStreetMap India extracts for travel-time matrices.**[53][54][55] No per-solve fees, runs on-prem for PSUs, and the Kotlin-friendly API suits your Android developers. The Enterprise Edition (paid) adds multi-threading/nearby selection for large datasets.[56][57] Timefold also sells a hosted **Field Service Routing API** with 50+ pre-configured constraints and real-time replanning if you would rather buy.[54]

**Open-source.** Google OR-Tools (Apache 2.0; C++/Python/Java; strong VRP), VROOM (BSD-2; fast VRP with OSRM), OSRM (BSD-2), Valhalla (MIT), GraphHopper (Apache 2.0 core), openrouteservice (GPL-3.0: self-host fine, beware modifications distributed in a product).

**Buy.** Google Route Optimization API: fleet routing is tiered on the global list ($30 per 1,000 shipments after the first 1,000, falling to $14 after 100K, $6 after 500K and $2.40 after 1M), but a flat **$2.40 per 1,000** on Google's India price list (updated 11 Aug 2026) with 7,000 free per month. Every re-optimisation is billed again. The Routes API matrix cap is 625 elements.[58] Others: Mappls (MapmyIndia) for Indian addresses/geocoding and routing; NextBillion.ai; HERE; Mapbox. Mappls is strong on Indian address quality, which often matters more than the solver.

**Verdict/effort/risks.** Build on open source; offer the Google API as a quick-start for small tenants. 8–12 person-weeks. Risks: dirty master data (skills, addresses, shift calendars) wrecks the optimiser, so start with a "recommend, dispatcher approves" mode; Indian address geocoding (capture a GPS pin at first visit and reuse it).

**Cost.** 5,000 technicians × 5 jobs × 26 days ≈ 650k shipments/month: ~$1,540/month on the India list per full solve, but roughly $9,500 on the tiered global list, and replans multiply both. Self-hosted Timefold + OSRM: one or two mid-size VMs (OSRM India extract needs a fair amount of RAM to preprocess).

### P3.2 Predictive parts kits

**What it should do.** Before dispatch, suggest the parts list ("kit") for a job based on asset model, failure symptom (from the call/voice notes), job type, history at that site, season and technician feedback. Show a confidence score and reason. Reserve stock. Measure lift in first-time fix and van-stock turns.

**Recommended option (top): staged ML you own.**
1. Rules + frequency tables per (asset model × job type).
2. Association rules (Apriori/FP-Growth) to find co-consumed parts.
3. Multi-label LightGBM/XGBoost per part family, using features from ERP history + P2.6 return outcomes.
4. Survival models (lifelines; Cox/Weibull) for wear parts in preventive maintenance.

You need **6–12 months of clean consumption data** per client. Phase 1 serial scanning and P2.6 provide it.

**Open-source.** LightGBM (MIT), XGBoost (Apache 2.0), scikit-learn (BSD), mlxtend (BSD; Apriori), lifelines (MIT), MLflow (Apache 2.0) for model tracking.

**Buy.** Aquant-type service-AI platforms (quote-based, premium, US-hosted by default). Cloud AutoML (Vertex AI, SageMaker Autopilot, Azure ML) per training-hour. SAP's Asset and Service Assistant (GA planned Q3 2026) and Salesforce Agentforce inventory features are converging on this; your edge is cross-ERP data.[50]

**Verdict/effort/risks.** Build. 6–10 person-weeks after data exists. Risks: cold start (ship rules first), data leakage across tenants (per-tenant models only unless a client opts in), over-kitting raises van inventory (optimise for a balance of first-time fix and stock cost).

### P3.3 Bluetooth instruments and IoT

**What it should do.** Pair once, then auto-fill readings from multimeters, insulation testers, clamp meters, pressure gauges, thermal cameras, OTDR/power meters (telecom), and **gas detectors** (pre-entry gas tests for confined spaces in O&G/mining). Readings are stamped with device serial, calibration date and time. Flag out-of-calibration instruments. For gas, a live alarm can trigger the Phase 1 SOS flow. For fixed assets, pull the latest telemetry from the client's IoT platform into the job.

**Vendor landscape.** Honeywell BW Connect is a clip-on BLE adapter that turns existing BW MicroClip XL/X3 and Max XT II detectors into smartphone-connected devices.[59][60] Honeywell BW Solo has built-in BLE.[61] Honeywell Safety Suite 2.0 offers an SDK for third-party integration.[62] Dräger X-am 2800 connects via Bluetooth with live monitoring through Gas Detection Connect. MSA ALTAIR io 4 ships with cellular and needs an MSA Grid account. Blackline G8 runs on a service plan.[63] Connected-gas software is a monthly per-device subscription: MSA's Connected Work Platform lists Starter $22, Standard $35 and Complete $48 per device/month (minimum 20 detectors), and Blackline G8 now lists $43 Standard and $58 Pro per device/month with the device included on a 4-year upfront term. Fluke Connect, Megger and Testo have BLE instruments; SDK access is usually partner-agreement-based.

**Recommended option (top): a native BLE abstraction in each app + per-instrument adapters, starting with the 2–3 gas detector and multimeter models your first O&G/mining client already owns; integrate vendor cloud SDKs (Honeywell Safety Suite) for fleet/calibration data.**

**Open-source.** Android: Nordic Android-BLE-Library (BSD-3), RxAndroidBle (Apache 2.0), Kable (Apache 2.0, Kotlin Multiplatform, so you could share BLE logic with iOS). iOS: CoreBluetooth (native). IoT back end: Mosquitto (EPL/EDL), HiveMQ CE (Apache 2.0), EMQX (note: recent versions moved to the Business Source Licence, so check before embedding), ThingsBoard CE (Apache 2.0).

**Buy.** AWS IoT Core, Azure IoT Hub (cloud-specific, flag per tenant); HiveMQ/EMQX enterprise; vendor clouds (Honeywell, Dräger, MSA Grid, Blackline, Fluke Connect).

**Verdict/effort/risks.** Build framework + integrate. 3–5 person-weeks for the framework + 2–4 per device family. Risks: proprietary GATT profiles (need vendor NDAs/SDKs); intrinsic-safety rules (phones in hazardous zones need ATEX/IECEx-rated devices; BYOD phones may be banned in Zone 1 areas at refineries, so plan for rugged intrinsically safe Android devices on those clients); Android BLE fragmentation on cheap phones (test on 5–6 popular low-end models).

### P3.4 AR partner integration

**What it should do.** Launch an AR session (remote expert annotations anchored in 3D, step-by-step AR work instructions, smart-glasses hands-free) from a work order. Pass job/asset context. Get back session summary, snapshots and duration as evidence.

**Market reality (decisive).** AR vendors exit often: **Microsoft Dynamics 365 Remote Assist and Guides retire 31 Dec 2026** (unsold since 1 Nov 2025; apps stop working).[29][64] **PTC retired Vuforia Chalk on 31 Oct 2025** and moved customers to ServiceMax Zinc.[65][32] Never make AR a core dependency.

**Recommended option (top): TeamViewer Assist AR / Frontline as the default partner via deep-link/URL handoff + session-result webhook; offer ServiceMax Zinc for PTC/ServiceMax clients.** TeamViewer is widely deployed in Indian enterprises. Assist AR Professional lists at about **€588 per device/year** (Lite ~€310.80) via resellers.[66] Frontline (workflows, vision picking, smart glasses, SAP/Dynamics integrations) is quote-based with a 14-day trial, and supports on-prem Command Center, which still needs a connection to TeamViewer's licence server.[67] In June 2026 TeamViewer added on-device video super-resolution for weak links.[68] Alternatives: Librestream Onsight (strong in O&G/utilities, intrinsically-safe device support), RealWear (hardware, runs partner apps), Salesforce VRA ($50/user/month), Zoho Lens (low-cost, Indian vendor), and specialists such as SightCall, TechSee, CareAR, Help Lightning.

**Open-source / light build.** ARCore (Android) and ARKit (iOS) for simple anchored arrows on top of your P2.3 video call. This is a nice-to-have; anchoring degrades on low-end phones.

**Verdict/effort/risks.** Integrate only. 2–4 person-weeks per partner. Risks: vendor exits (keep the integration thin), licence cost per device, smart-glasses procurement cycles.

### P3.5 Industry templates

**What it should do.** Ready-to-deploy packs per vertical. Each contains forms, safety checklists/permits (as Phase 1 hard blocks), evidence rules (which photos, which readings), KPIs, failure-code lists, AI keyword lists (for P2.1) and photo classifiers (for P2.2), and report formats regulators or clients expect. Templates are versioned JSON packs that tenants clone and customise, with an audit trail.

**Vertical requirements (Indian rules to encode).**

| Vertical | Key rules & standards | Template content |
|---|---|---|
| **Pest control / facility** | Insecticides Act 1968 & Insecticides Rules 1971: Rule 10(3A) requires a pest-control-operator licence for operations using aluminium phosphide, methyl bromide etc. (₹1,000 per place of operation).[69] The licence covers stocking and use for commercial pest control.[70] Fumigation needs **special permission from the Plant Protection Adviser** (Rule 10(3A)(iv)).[71] Products must be CIB&RC-registered (s.9). Licensees keep prescribed registers open to Insecticide Inspectors.[72] Fumigation accreditation by NPPO India: NSPM-11/NSPM-12 (methyl bromide) and NSPM-22 (ALP); ISPM-15 for wood packaging.[73][74] A draft **Pesticides Management Bill 2025** (released 7 Jan 2026) would repeal the 1968 Act; it was not enacted as of our check[75][76][77] | Chemical used (CIB&RC registration no., batch, dilution, quantity), area treated, trap/bait station scans (QR per station), fumigation certificate data, re-entry time, customer acknowledgement |
| **Oil & gas (HPCL/BPCL-type)** | **OISD-STD-105 Work Permit System** (current edition Aug 2023; OISD describes it as statutory via the Petroleum Rules 2002). Permit types: cold work, hot work, electrical isolation & energisation, with confined-space entry paired with hot/cold work. Owner–in-charge concept; permit at site; closure on completion; issuer/receiver training every two years. OISD-GDN-206 (safety management system), OISD-GDN-207 (contractor safety), OISD-STD-178 (management of change). **Petroleum Rules 2002 (PESO)**: no hot work on tanks/containers that held petroleum until cleaned, vapour-freed and certified in writing with an approved vapour tester | Digital permit-to-work with isolation steps, gas-test readings (P3.3), contractor competence check (P2.4), photo evidence of isolation/lockout, closure sign-off |
| **Power (NTPC / discom-type)** | **CEA (Measures relating to Safety and Electric Supply) Regulations 2023** (notified 8 Jun 2023, replacing 2010). Reg 3: only certificate-of-competency/permit holders may be designated persons, with a register (Reg 4) produced to the Electrical Inspector. Reg 21(3) + Schedule: a Permit-To-Work for work on lines/apparatus, permits from the substations at both ends of a line, **no lone working**. Reg 31: licensed electrical contractor and supervised work | PTW with both-end isolation confirmation, earthing photos, designated-person check, two-person rule (conflicts with lone-worker SOS assumptions, so the template must enforce a buddy) |
| **Mining** | **OSH Code 2020 in force 21 Nov 2025; Mines Act 1952 repealed** (DGMS confirms). Existing regulations and DGMS circulars continue until replaced: **Coal Mines Regulations 2017**, **Metalliferous Mines Regulations 1961** (a draft OSH (Metalliferous Mines) Regulations 2026 is pending, and no "MMR 2023" is in force), Oil Mines Regulations 2017, Explosives Rules 2008 (shot-firing) | Gas-testing records, shot-firer competence, statutory inspection checklists, equipment pre-use checks, contractor worker registers[78] |
| **Telecom / broadband (FTTH)** | **Telecommunications Act 2023 + Telecommunications (Right of Way) Rules 2024** (G.S.R. 576(E), in force 1 Jan 2025; portal-based permissions; Rule 13 requires up-to-date digital records of underground networks). TEC Generic Requirements for FTTH materials (e.g., GR/OFC-19 G.657A drop fibre, TEC/GR/TX/FTB-002 fibre termination box, aerial drop cable GR). No TRAI or BIS installation-practice standard was found; TRAI rules mostly cover quality of service | Splice-loss/OTDR readings (P3.3), ONT serial install/return (P2.6), drop-cable route photos with GPS for RoW digital records, customer activation OTP |
| **Equipment makers / OEMs** | Warranty and service-contract terms, CE/BIS product certification, OSH Code for contractor crews | Installation & commissioning checklists, warranty claim evidence, parts return (P2.6) |

**Verdict/effort/risks.** Build. 2–3 person-weeks per vertical once the template engine exists, ideally co-designed with one anchor client per vertical. Risks: regulation drift (OSH Code state rules, the pesticides bill, the draft mining regulations), so assign a template owner and review quarterly. Verify exact clause numbers (e.g., CEA earthing regulation numbers, Petroleum Rules rule numbers) against the gazette text before marketing "compliance".

## Risks & caveats

- **Vendor lock-in / exits.** AR (D365 Remote Assist/Guides 31 Dec 2026; Vuforia Chalk 31 Oct 2025) and AI models (Sarvam Saarika v2.5 deprecated) change quickly. Mitigate with the AI gateway, thin AR handoffs, and video behind an interface (100ms ↔ LiveKit).
- **Licences.** AGPL-3.0 (Ultralytics YOLO, including your trained weights) is unsafe for a closed product without the Enterprise Licence. GPL-3.0 (openrouteservice) and BSL (newer EMQX) need care. n8n is not OSI open source. Llama/Gemma have custom terms. MIT/Apache/BSD (IndicConformer, sherpa-onnx, Timefold CE, OR-Tools, LiveKit, OpenCV, LightGBM) are safe. Keep a software bill of materials and credit CC-BY datasets.
- **Pricing volatility.** Sarvam moved its marketing pricing to per-minute on 15 Oct 2026 (~₹29.40/hour pay-as-you-go), while its docs still say ₹30/hour. Sarvam cut Sarvam 105B pricing in October 2026 from ₹29.28 input / ₹73.20 output to ₹15 input / ₹5 cached / ₹60 output per million tokens (per its docs changelog). Google's India and global Maps price lists differ ~12x. Re-check every price before quoting clients. USD prices here are 2026 list prices; convert at the current rate (one Sept 2026 benchmark used ₹95.96/$).
- **Data residency/DPDP.** Core obligations from 13 May 2027 (possible acceleration was proposed, not confirmed).[4] Blacklist cross-border model, but contracts and PSU security policies are stricter. Retention limits on audio/video/photos with faces; consent for contractor KYC; breach runbooks.
- **Labour Codes.** In force since 21 Nov 2025; contractor licence at ≥50 workers; principal-employer liability for unlicensed contractors; one source cites an establishment registration filing due 8 Nov 2026 for already-registered establishments.[39][42][79] State rules are still catching up, so keep compliance documents configurable per state.
- **Device reality.** On-device LLMs (Gemini Nano Prompt API, Apple Foundation Models) are flagship-only. Gemini Nano's Prompt API was still alpha/beta through 2026. Design for "low-end phone = capture device, server = brain", with on-device AI as a progressive enhancement.
- **Hazardous areas.** Phones and BLE devices in classified zones need intrinsic-safety certification. Your app must support rugged IS Android devices, not just BYOD.
- **Unverified items.** Some secondary sources disagree on fine details (e.g., Sarvam diarisation pricing ₹35.40 vs ₹45/hour; exact CEA and Petroleum Rules clause numbers). These are flagged inline; confirm with primary documents before contracts.

## Recommendations (next 2 quarters)

1. **This sprint (Phase 1 hardening):** ship the canonical model, outbox sync, hashed evidence metadata, AI gateway interface (even if it only wraps one provider) and connector SPI.
2. **Q1 of Phase 2:** ERP connector #2 (pick the system of your next signed client) + photo checks (warn mode) + apply for the Sarvam Startup Program credits; build a 200-clip Hindi + one regional language test set from real sites.
3. **Q2 of Phase 2:** voice form filling pilot (cloud/India path) with one pest-control and one O&G client; contractor portal with one KYC aggregator; start capturing parts-return data (P2.6 lite).
4. **Phase 3 kickoff:** two industry template packs (pest control, O&G permit-to-work) as sales assets; BLE gas-detector adapter for the anchor O&G client; scheduling in "recommend" mode on Timefold + OSRM.
5. **Say no (for now)** to building AR, building your own video stack, and on-device LLMs on Android. Revisit when the flagship share of your technician fleet passes about 30%.

## Sources

1. [seclore](https://www.seclore.com/fundamentals/dpdp-rules-2025-compliance-guide/)
2. [namoid](https://namoid.in/blog/dpdp-rules-2025-notified)
3. [corpusjurislegal](https://www.corpusjurislegal.com/resources/legal-updates/dpdp-rules-notification-2026)
4. [vratex](https://www.vratex.com/dpdp-act/dpdp-rules-2025-timeline)
5. [kryptomindz](https://kryptomindz.com/blogs/dpdp-act-timeline-and-compliance-deadlines/)
6. [tcsa](https://www.tcsa.in/resources/dpdp-rules-2025-implementation-roadmap)
7. [sap](https://community.sap.com/t5/supply-chain-management-blog-posts-by-sap/sap-service-and-asset-manager-2511-2-now-available-what-s-new/ba-p/14458231)
8. [salesforce](https://www.salesforce.com/ap/service/field-service-management/ai/pricing/)
9. [themaximoguys](https://themaximoguys.ai/blog/mas-assist-current-capabilities-2026)
10. [aiproducts](https://aiproducts.in/blog/sarvam-ai-2026-what-indian-businesses-can-use/)
11. [marktechpost](https://www.marktechpost.com/2026/09/26/sarvam-ai-releases-saaras-v4-a-speech-to-text-model-for-all-22-indian-languages-and-global-english/)
12. [smallest](https://smallest.ai/blog/sarvam-ai-speech-to-text-pricing)
13. [riverborn](https://riverborn.com/research/bangla-speech-to-text-benchmark)
14. [github](https://github.com/aaronified/fluenough/issues/1004)
15. [huggingface](https://huggingface.co/ai4bharat/indic-conformer-600m-multilingual)
16. [indiaai](https://aikosh.indiaai.gov.in/home/models/details/aibharat_indicconformer.html)
17. [github](https://github.com/vimora-studio/voice-models/releases/tag/sherpa-onnx-indicconformer-kn-ctc-int8)
18. [indiafutureai](https://indiafutureai.com/blog/bhashini-is-developed-by-mwwgh4sr/)
19. [Wikipedia](https://en.wikipedia.org/wiki/Sarvam_AI)
20. [google](https://developers.google.com/ml-kit/genai/prompt/android)
21. [android](https://developer.android.com/blog/posts/ml-kit-s-prompt-api-unlock-custom-on-device-gemini-nano-experiences)
22. [googleblog](https://android-developers.googleblog.com/2026/07/android-on-device-inference.html)
23. [newly](https://newly.app/guides/on-device-ai-mobile-apps)
24. [eurokommerz](https://eurokommerz.at/blog/ultralytics-yolo-licence-agpl-enterprise/)
25. [ultralytics](https://www.ultralytics.com/blog/is-yolo-free-for-commercial-use)
26. [simuletic](https://simuletic.com/guides/yolo-licence-vs-dataset-licence)
27. [savant-ai](https://savant-ai.io/blog/yolo-commercial-licensing/)
28. [robotinaction](https://robotinaction.tech/yolo-license.html)
29. [dynamicssquare](https://www.dynamicssquare.com/products/microsoft-dynamics-365/mixed-reality/)
30. [uctoday](https://uctoday.com/what-do-this-weeks-xr-moves-mean-for-workplace-buyers)
31. [licensingschool](https://www.licensingschool.co.uk/licensing-blog/2025/11/17/dynamics-365-guides-and-dynamics-365-remote-assist-retirement/)
32. [vsight](https://vsight.io/vuforia-chalk-alternative/)
33. [forasoft](https://www.forasoft.com/learn/ai-for-video-engineering/articles-ai/webrtc-ai-apis-100ms-video-sdk-conferencing)
34. [videosdk](https://www.videosdk.live/blog/100ms-alternative)
35. [forasoft](https://www.forasoft.com/blog/article/video-conferencing-app-cost)
36. [videosdk](https://www.videosdk.live/blog/blog/10-best-video-calling-apis)
37. [apis](https://apis.io/providers/100ms-live/)
38. [incorpx](https://www.incorpx.io/clra-labour-license)
39. [ninerole](https://ninerole.com/resources/clra-compliance-osh-code)
40. [factohr](https://factohr.com/occupational-safety-health-and-working-conditions-code/)
41. [khanals](https://khanals.in/guides/contract-labour-registration-and-licence/)
42. [akinolabs](https://akinolabs.com/resources/learn/contract-labour-compliance-india)
43. [veritect](https://veritect.ai/osh-whs-law/osh-code-2020-framework-phased-rollout)
44. [rizing](https://www.rizing.com/blogs/sap-service-asset-manager-ssam-modern-workforce)
45. [didit](https://didit.me/blog/digilocker-api/)
46. [scribd](https://www.scribd.com/document/1029880599/KYC-Vendor-Pricing-Report)
47. [maximo-users](https://www.maximo-users.net/articles/ibm-maximo-mobile-field-technicians-2026/)
48. [vsight](https://vsight.io/dynamics-365-remote-assist-alternative/)
49. [sapinsider](https://sapinsider.org/blogs/accrete-sap-field-service-asset-management/)
50. [arkyn](https://www.arkyn.io/blog/sap-autonomous-enterprise-explained)
51. [salesforce](https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/release-notes/summer26-release-in-a-box.pdf)
52. [maximosecrets](https://maximosecrets.com/2025/07/06/new-features-in-mas-90-and-91/)
53. [timefold](https://timefold.ai/solver)
54. [timefold](https://timefold.ai/blog/new-open-source-solver-python)
55. [github](https://github.com/timefoldai/timefold-solver)
56. [timefold](https://timefold.ai/blog?74030560_page=8)
57. [timefold](https://docs.timefold.ai/timefold-solver/latest/frequently-asked-questions)
58. [idealogic](https://idealogic.io/blog/ai-route-optimization)
59. [honeywell](https://honeywell.com/us/en/press/2018/06/connected-worker-honeywell-improves-safety-performance-by-making-it-fast-and-easy-to-connect-portable-multi-gas-detectors)
60. [electrogasmonitors](https://www.electrogasmonitors.com/project/honeywell-bw-connect/)
61. [honeywell](https://automation.honeywell.com/us/en/products/gas-and-flame-detection/portables/single-gas/honeywell-bw-solo-single-gas-detector)
62. [honeywell](https://www.honeywell.com/us/en/solutions/measurement-and-control/gas-detection/portable-gas-detection)
63. [reliamag](https://reliamag.com/topics/guides/best-portable-gas-detectors)
64. [windowsforum](https://windowsforum.com/news/enterprise-xr-in-2026-dynamics-365-app-shutdown-smart-glasses-risks-and-training-advances.453906/)
65. [ptc](https://community.ptc.com/vuforia-chalk-220)
66. [vr-expert](https://vr-expert.com/software/teamviewer-assist-ar/)
67. [thegeeksclub](https://www.thegeeksclub.com/platforms/teamviewer-frontline/)
68. [forasoft](https://www.forasoft.com/blog/article/remote-visual-assistance-software)
69. [legitquest](https://www.legitquest.com/act/insecticides-rules-1971/9717)
70. [indiankanoon](https://indiankanoon.org/doc/146814531/)
71. [advocatekhoj](https://www.advocatekhoj.com/library/rules/insecticides/10.php)
72. [keralaagriculture](https://keralaagriculture.gov.in/wp-content/uploads/2021/04/Forms-Fertilisers.pdf)
73. [indiamart](https://www.indiamart.com/pestmortem-india/about-us.html)
74. [gogreen](https://gogreen.ind.in/Specialized_Service/Fumigation_Services)
75. [business-standard](https://www.business-standard.com/industry/agriculture/pesticides-management-bill-should-not-foster-license-raj-stifle-research-industry-125120400942_1.html)
76. [downtoearth](https://www.downtoearth.org.in/environment/pesticides-management-bill-2025-revised-draft-but-old-gaps-remain)
77. [vajiramandravi](https://vajiramandravi.com/current-affairs/pesticides-management-bill/)
78. [Wikipedia](https://en.wikipedia.org/wiki/Occupational_Safety,_Health_and_Working_Conditions_Code,_2020)
79. [astraviseservices](https://astraviseservices.com/insights/contract-labour-on-the-factory-floor-thresholds-principal-employer-liability-and-what-the-osh-and-industrial-relations-codes-actually-changed/)

### Phase 1 section sources

- P1-1. [PowerSync — Licensing & Terms Overview](https://www.powersync.com/legal/overview)
- P1-2. [PowerSync — Feature status (Swift and Kotlin SDKs GA)](https://docs.powersync.com/resources/feature-status.md)
- P1-3. [PowerSync — Pricing](https://powersync.com/pricing)
- P1-4. [Couchbase Mobile — Editions compared](https://www.couchbase.com/products/editions/mobile/)
- P1-5. [Couchbase — Community Edition License Agreement](https://www.couchbase.com/community-license-agreement)
- P1-6. [Ditto — SDK v5 announcement](https://ditto.com/blog/ditto-sdk-v5)
- P1-7. [Ditto — Cloud sync pricing](https://ditto.com/pricing/cloud-sync)
- P1-8. [Truepic — Capture (Lens SDK)](https://truepic.com/capture)
- P1-9. [Content Authenticity Initiative — C2PA Android example app](https://opensource.contentauthenticity.org/docs/sdk-repos/c2pa-android-example/)
- P1-10. [Google — Pixel and Android C2PA Content Credentials](https://blog.google/security/pixel-android-trusted-images-c2pa-content-credentials/)
- P1-11. [Android Developers — Create and monitor geofences](https://developer.android.com/training/location/geofencing)
- P1-12. [Apple Developer Forums — CLMonitor condition limit](https://developer.apple.com/forums/thread/731294)
- P1-13. [Radar — Pricing](https://radar.com/pricing)
- P1-14. [Radar — Fraud detection docs](https://docs.radar.com/geofencing/fraud)
- P1-15. [Google Play — SMS and Call Log permissions policy](https://support.google.com/googleplay/android-developer/answer/16558241)
- P1-16. [WhatsApp template pricing in India (Meta rate card, Oct 2026)](https://www.useinvent.com/whatsapp-pricing/india)
- P1-17. [Meta — Authentication-international rates](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/authentication-international-rates)
- P1-18. [eChai — MSG91 pricing (checked Nov 2026)](https://echai.ventures/explore/tools/msg91)
- P1-19. [Message Central — SMS OTP pricing in India 2026](https://www.messagecentral.com/blog/sms-otp-pricing-india)
- P1-20. [eChai — SMS marketing in India (DLT, Twilio price)](https://echai.ventures/explore/sms-marketing)
- P1-21. [Scandit — Barcode scanning](https://www.scandit.com/jp/products/barcode-scanning/)
- P1-22. [Scanbot — Scanbot SDK vs ML Kit](https://scanbot.io/scanbot-sdk-vs-ml-kit-barcode-scanner/)
- P1-23. [DEV — Best barcode scanners for your app](https://dev.to/patty-1984/2025-the-best-barcode-scanners-for-your-app-30hk)
- P1-24. [Gumlet — Pricing update 2026](https://www.gumlet.com/blog/gumlet-pricing-update-2026/)
- P1-25. [Gumlet — Gumlet vs VdoCipher](https://www.gumlet.com/learn/gumlet-vs-vdocipher/)
- P1-26. [VdoCipher — Gumlet alternative (plans and features)](https://www.vdocipher.com/gumlet-alternative/)
- P1-27. [Gumlet — Video hosting pricing models (Bunny, Cloudflare Stream)](https://www.gumlet.com/learn/scalable-storage-video-hosting-wistia-alternatives/)
- P1-28. [Metabase — Metabase vs Superset for embedded analytics](https://www.metabase.com/articles/metabase-vs-superset-embedded-analytics)
- P1-29. [Metabase — License](https://metabase.com/license)
- P1-30. [DEV — Metabase pricing teardown 2026](https://dev.to/beton/metabase-pricing-teardown-2026-59a7)
- P1-31. [WZ-IT — Open-source Power BI alternatives (licences)](https://wz-it.com/en/blog/power-bi-alternative-open-source/)
- P1-32. [Prometheus Group — Mobile EAM (ePAS)](https://www.prometheusgroup.com/mobile)
- P1-33. [SafetyCulture — Remote worker apps (SHEQSY pricing)](https://safetyculture.com/apps/remote-worker-app)
