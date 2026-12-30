# Project research and evidence index

Last reviewed: 30 December 2026

This is the detailed companion to the five-project Setlist in the profile README. Projects are ordered for resume value and engineering diversity, not commit volume or technology count. Repository READMEs, release gates and commit history remain authoritative. For team projects, claim only work supported by your own commits/PRs.

## Five featured projects

### 1. GenomeGuard — cumulative disclosure control for genomic data
**Story:** individually safe answers can combine to identify one person; this system remembers past answers and refuses the one that would.

- **Engineering:** Python/Starlette, a durable linear-measurement ledger assessed per organisation, relative-aware exposure estimates, attack simulator, expiring research permissions, PostgreSQL Row Level Security and a hash-chained audit log.
- **Evidence:** [README](https://github.com/kaustubhdua/GenomeGuard/blob/main/README.md) · [design](https://github.com/kaustubhdua/GenomeGuard/blob/main/docs/cumulative-disclosure.md) · [evaluation](https://github.com/kaustubhdua/GenomeGuard/blob/main/docs/cumulative-eval.md) · [threat model](https://github.com/kaustubhdua/GenomeGuard/blob/main/docs/threat-model.md)
- **Boundary:** research prototype. On 600 synthetic donors the ledger prevented every tested patient-differencing attack, while a 15-minute monitor prevented none once queries were 20 minutes apart. Attackers were scripted and benign traffic was assumed. Not for clinical use or real patient data.

### 2. RideForge — transactional bike-taxi booking and dispatch
**Story:** multi-role backend whose booking and driver-offer state lives in database transactions.

- **Engineering:** Supabase Auth, a TypeScript Edge Function API, PostgreSQL 17 transactional functions and migrations, Row Level Security, React/TypeScript workspaces, Leaflet, routing providers, durable 45-second driver offers, expiry and sequential redispatch. The original C++17 engine is kept as a tested baseline, not the active backend.
- **Evidence:** [repository](https://github.com/kaustubhdua/Smart_bike_taxi_platform) · [backend design](https://github.com/kaustubhdua/Smart_bike_taxi_platform/blob/main/docs/SUPABASE_BACKEND.md) · [completion status](https://github.com/kaustubhdua/Smart_bike_taxi_platform/blob/main/docs/COMPLETION_STATUS_2026-11-20.md) · [CI](https://github.com/kaustubhdua/Smart_bike_taxi_platform/actions)
- **Boundary:** deployed portfolio MVP with no real passengers, drivers or rides. Payments, identity/vehicle checks and real transport operations are outside current scope.

### 3. BharatSim — Android resilience testing
**Story:** searches combinations of device conditions for failures, then reduces them to minimal reproductions.

- **Engineering:** FastAPI, React/TypeScript/Vite, PostgreSQL, APK validation and SHA-256 fingerprints, lease-based worker queue, heartbeats, guarded ADB runner, Android Emulator/Appium fixture workflow, logcat signal analysis and evidence synthesis.
- **Evidence:** [repository](https://github.com/kaustubhdua/Bharat-Sim) · [failure discovery](https://github.com/kaustubhdua/Bharat-Sim/blob/main/docs/DISCOVERY_ENGINE.md) · [planner](https://github.com/kaustubhdua/Bharat-Sim/blob/main/docs/PLANNER.md) · [evidence synthesis](https://github.com/kaustubhdua/Bharat-Sim/blob/main/docs/EVIDENCE_SYNTHESIS.md) · [CI](https://github.com/kaustubhdua/Bharat-Sim/actions)
- **Boundary:** controlled-beta MVP. The one recorded discovery campaign ran on a single emulator against a deliberately fragile test app, so it is not a detection rate for real apps. Production APK execution remains gated on isolated worker infrastructure; production database/storage round trips are not yet accepted.

### 4. SATARK Sentinel — private scam checks and incident cases
**Story:** analysis that runs in the browser and separates observations, interpretation, uncertainty and human decisions.

- **Engineering:** Next.js/TypeScript checks for links, messages, QR codes, PDFs, images and files; safe parsing of malicious Python model files; FIRSTLIGHT cases with SHA-256 evidence, timelines and sealed reports; Python/FastAPI hosted mode; signed first-party Linux sensor; Kotlin Android file scanner; optional self-hosted Ollama summaries.
- **Evidence:** [repository](https://github.com/kaustubhdua/Satark) · [architecture](https://github.com/kaustubhdua/Satark/blob/main/docs/ARCHITECTURE.md) · [detection evaluation](https://github.com/kaustubhdua/Satark/blob/main/docs/DETECTION_EVALUATION.md) · [native endpoint sensor](https://github.com/kaustubhdua/Satark/blob/main/docs/NATIVE_ENDPOINT_SENSOR.md) · [CI/security](https://github.com/kaustubhdua/Satark/actions)
- **Boundary:** prototype, not antivirus, full EDR or certified forensics. Model scores come from public datasets and author-labelled scenarios. The audit chain shows casual changes but is not tamper-proof.

### 5. Saathi — local-first Hindi/Hinglish voice assistance
**Story:** multilingual assistant architecture with deterministic control, source provenance and replaceable provider adapters.

- **Engineering:** FastAPI/Python, Next.js/React/TypeScript, deterministic intent routing, local Vosk STT, eSpeak NG TTS, Tesseract OCR, optional Ollama, weather/mandi adapters, WebSockets and Exotel AgentStream.
- **Evidence:** [repository](https://github.com/kaustubhdua/Saathi) · [evaluation](https://github.com/kaustubhdua/Saathi/blob/main/docs/EVALUATION.md) · [voice runtime](https://github.com/kaustubhdua/Saathi/blob/main/docs/VOICE_RUNTIME.md) · [open-source architecture](https://github.com/kaustubhdua/Saathi/blob/main/docs/OPEN_SOURCE_FIRST.md)
- **Attribution/status:** multi-contributor MVP. Synthetic intent tests are not real-world speech accuracy; durable memory, provider-backed latency/accuracy and phone transport remain gates. Attribute your own work from commit history.

## More builds

- **Smart Waste:** telemetry, prioritisation, capacity-aware routes and dispatch. Engineering prototype on synthetic data; no municipal pilot or measured savings. [Repository](https://github.com/kaustubhdua/smart_waste_project)
- **PatchPilot:** explainable triage of pull-request diffs without running submitted code. Early MVP; precision and recall are not established. [Repository](https://github.com/kaustubhdua/PatchPilot)
- **NIRDHOOM:** field-first crop-residue coordination. Multi-contributor prototype with seeded records, not field-pilot results. The source is private.
- **Infracis:** sourced location research that shows its unknowns. MVP, not verified as production-ready; not a valuation or safety guarantee. [Repository](https://github.com/kaustubhdua/infracis)
- **Akash Chalak:** air-quality and formaldehyde hotspot maps from station, fire and wind data. Prototype; values between stations are estimates. [Repository](https://github.com/kaustubhdua/Akash-Chalak)
- **Adapt AI:** recommends a local AI model that fits the computer. Four-person team project; my main contribution is the experimental coding platform. [Repository](https://github.com/kaustubhdua/adapt-ai)

## Founder work

### JIIT Toppers — a student workspace with database-enforced privacy
**Story:** one live place for classes, attendance, exams, notes and campus life, where the database itself refuses to show one student another's records.

- **Engineering:** Next.js 16, React 19, TypeScript, Prisma/PostgreSQL with Row Level Security through a restricted role, Neon Auth, Zod, idempotent writes, browser add-on, Android app, optional on-device model, Playwright end-to-end tests.
- **Evidence:** [repository](https://github.com/Jiit-toppers/web) · [security posture](https://github.com/Jiit-toppers/web/blob/main/docs/security-posture.md) · [per-student access](https://github.com/Jiit-toppers/web/blob/main/lib/db/as-student.ts) · [CI](https://github.com/Jiit-toppers/web/actions)
- **Attribution/status:** project owner and lead developer; three other students contributed. Independent project, not an official JIIT service. No user numbers are published. The source is readable but proprietary.

### AtithiWorks — technology for food businesses

In development, with early prototypes on sample businesses and sample data. No clients are claimed, and the source is private.

## Display rules

- Keep five featured cards and a concise stack summary; put deep implementation detail in this index and the repositories.
- Preserve monochrome art, responsive two-column layout and lazy-loaded below-the-fold assets.
- Preserve team/fork attribution and prototype labels.
- Never turn synthetic benchmarks, sample records, model outputs or CI checks into real-world impact claims.
- Keep the project selection stable until another project has stronger implementation and verification evidence than one of the five featured builds.
