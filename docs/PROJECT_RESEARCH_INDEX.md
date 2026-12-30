# Project research and evidence index

Last reviewed: 30 December 2026

This is the detailed companion to the six-project Setlist in the profile README. Projects are ordered for resume value and engineering diversity, not commit volume or technology count. Repository READMEs, release gates and commit history remain authoritative. For team projects, claim only work supported by your own commits/PRs.

## Six featured projects

### 1. JIIT Youth Club 128 — official campus platform
**Story:** a real stakeholder-facing platform for the JIIT 128 campus ecosystem.

- **Engineering:** React 19, Vite, React Router, Supabase Cloud, PostgreSQL/RLS, Edge Functions, WebGL/OGL, GSAP/Motion, Sharp media derivatives, route-shell pre-rendering, PWA caching and accessibility.
- **Evidence:** [repository](https://github.com/kaustubhdua/JYC-Website2) · [README](https://github.com/kaustubhdua/JYC-Website2/blob/main/README.md)
- **Attribution/status:** official internal platform maintained by the authorized technical team; repository is closed to outside contributions. The README credits Aanya Goel and Kaustubh Dua. Attribute only personal modules and changes supported by your commit history. Do not claim sole authorship.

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

### 6. JIIT Toppers — a student workspace with database-enforced privacy
**Story:** one live place for classes, attendance, exams, notes and campus life, where the database itself refuses to show one student another's records.

- **Engineering:** Next.js 16, React 19, TypeScript, Prisma/PostgreSQL with Row Level Security through a restricted role, Neon Auth, Zod, idempotent writes, browser add-on, Android app, optional on-device model, Playwright end-to-end tests.
- **Evidence:** [repository](https://github.com/Jiit-toppers/web) · [security posture](https://github.com/Jiit-toppers/web/blob/main/docs/security-posture.md) · [per-student access](https://github.com/Jiit-toppers/web/blob/main/lib/db/as-student.ts) · [CI](https://github.com/Jiit-toppers/web/actions)
- **Attribution/status:** project owner and lead developer; three other students contributed. Independent project, not an official JIIT service. No user numbers are published. The source is readable but proprietary.

## Display rules

- Keep six featured cards and a concise stack summary; put deep implementation detail in this index and the repositories.
- Preserve monochrome art, responsive two-column layout and lazy-loaded below-the-fold assets.
- Preserve team/fork attribution and prototype labels.
- Never turn synthetic benchmarks, sample records, model outputs or CI checks into real-world impact claims.
- Keep the project selection stable until another project has stronger implementation and verification evidence than one of the six featured builds.
