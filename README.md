![Animated Termfolio header for Piyush Singh](./termfolio.svg)

# Piyush Singh

**Backend developer · Android engineer · B.Tech CSE '27, JUET**

At Spark Cloud Studio, I built backend tooling for an AI media product and automated AWS maintenance. On Android, I build tools that keep useful work on the device, from document search to transaction tracking. I'm open to junior backend roles.

## Production experience

**Software Developer Intern · Spark Cloud Studio · Mar–Nov 2026**

- Built backend services for pricing image and video generation models, integrating REST APIs with cloud infrastructure.
- Wrote Python automation for AWS monitoring, unused Docker image cleanup, and resource tagging. Maintained infrastructure with Ansible.
- Shipped features for a NestJS admin portal and a Dockerized Flask status page for customer-facing uptime and performance reporting.

## Selected projects

### DocBot · offline-first document finder
An Android app for finding documents by meaning rather than filename. Combines keyword and semantic ranking and surfaces a matching snippet with its PDF page. I'm testing how uploads and results recover when the phone disconnects, including saving the result locally before acknowledging it to the server. **In development; source is private.**

### [Vault](https://github.com/piyushs-05/Vault) · personal finance on Android
A Room-backed ledger with transfers, refunds, category breakdowns, and CSV import with duplicate warnings. In the debug build, SMS-assisted capture creates drafts for review instead of silently adding transactions. **Prototype.**

### [Querry](https://github.com/piyushs-05/on_device_android) · on-device document Q&A
PDF/DOCX ingestion → overlapping text chunks → MiniLM embeddings via ONNX → top‑K retrieval in ObjectBox. Supports local inference with a Gemini fallback. The linked repo includes a pipeline diagram and setup instructions.

### [Diffraction Visualizer](https://github.com/piyushs-05/DiffractionVisualizer) · JUET Physics Department
Built an interactive teaching tool used by **400+ students**. Changing wavelength, slit width, or screen distance redraws the single-, double-, and N-slit diffraction patterns in real time.

## Open source

- **[Mifos Mobile #3094](https://github.com/openMF/mifos-mobile/pull/3094):** proposed a Kotlin change for attachment file-size formatting and unique filenames. Linked for the code and review discussion, not as a merged contribution.

**Tools:** TypeScript, NestJS, Python, Flask, Kotlin, Jetpack Compose, SQL, Docker, AWS, and Ansible.
