# AksharBodh AI (अक्षरबोध AI)

**Beyond Reading. Into Understanding. (पढ़ने से समझने तक।)**

[![Status](https://img.shields.io/badge/status-v1.0%20active-C48927)](#roadmap)
[![License](https://img.shields.io/badge/license-Proprietary%20%7C%20All%20Rights%20Reserved-942117)](LICENSE)
[![Focus](https://img.shields.io/badge/mode-Local--First%20%26%20Private-2F6F4E)](#security--privacy)
[![Languages](https://img.shields.io/badge/scripts-English%20%7C%20Hindi%20%7C%20Marathi%20%7C%20Sanskrit-8A3B12)](#overview)

> **Repository Notice:** This public edition serves as a curated overview of **AksharBodh AI V1** — highlighting its architecture, design language, and capabilities. To safeguard ongoing development, intellectual property, and user privacy, the original working files and core implementation are maintained privately within a restricted environment and are not distributed publicly. Live walkthroughs and technical discussions are available upon request for verified collaborations or evaluations.

---

## Overview

**AksharBodh AI** is a local-first, bilingual study and manuscript intelligence platform built to solve multilingual document overload. It transforms scanned PDFs, printed folios, camera captures, and bilingual English–Devanagari notes into **searchable, page-cited, translated, and spoken knowledge** — designed with an Indian heritage manuscript interface.

---

## The 5 Sanctuary Halls

| Hall | Role | Core Capabilities |
| :--- | :--- | :--- |
| **Pravesh** | Welcome & Upload | Drag-and-drop folio intake, quick navigation, and live readiness status |
| **Granthagriha** | Manuscript Archive | Searchable library with pinning, filtering, sorting, folio counts, and export |
| **Pathan Kaksh** | Reading Room | Side-by-side original folio preview, editable transcript, sticky notes, highlights, zoom, and study assistant |
| **Vidya Sabha** | AkshBodh AI Chat | Grounded Q&A with clickable folio citations, slash commands, reply translation, TTS playback, sticky-note saving, search, and MD/TXT/PDF/PNG export |
| **Lipi Shala** | OCR Studio | Standalone scan-to-text extraction, multilingual translation across Indian & global languages, and listen-aloud playback |

---

## Vidya Sabha Quick Commands

| Command | Action |
| :--- | :--- |
| `/short` | Generate a concise synopsis of the active manuscript |
| `/detail` | Generate a detailed commentary |
| `/sutras` | Extract key points and takeaways |
| `/quiz [n\|topic]` | Create practice questions with answer hints |
| `/terms [topic]` | Build a quick revision glossary |
| `/eli5 [topic]` | Explain concepts in simple everyday language |
| `/hi` · `/mr` · `/en` | Translate the latest reply into Hindi, Marathi, or English |
| `/search [word]` | Search within the active conversation thread |
| `/export [fmt]` | Export transcript as Markdown, TXT, PDF, or PNG card |
| `/clr` | Clear conversation history for the active manuscript |
| `/help` | Toggle the slash command cheat-sheet |

---

## High-Level Architecture

```mermaid
flowchart LR
    U[User Workspace<br/>Light & Dark Themes] --> UI[Web Interface<br/>React + Vite + Tailwind CSS]
    UI --> API[Application API Layer<br/>Python REST Services]
    API --> ING[Document & OCR Layer<br/>Extraction · Translation · Speech]
    API --> RET[Grounding & Chat Layer<br/>Page-Aware Context + Guardrails]
    API --> DB[(Local Persistence Layer<br/>Manuscripts · Notes · History)]
    RET --> INF[Private Local AI Engine]
```

---

## Tech Stack (Overview)

To protect implementation details, only the high-level technology categories are listed publicly:

| Layer | Public Overview |
| :--- | :--- |
| **Frontend** | React, Vite, Tailwind CSS, Framer Motion, Lucide Icons |
| **Backend Services** | Python REST API layer with automated verification tests |
| **Document Intelligence** | Hybrid PDF/image extraction, multilingual translation, and speech playback |
| **AI & Grounding** | Local-first inference engine with page-aware citations and strict privacy guardrails |
| **Storage** | Embedded local relational storage for manuscripts, notes, and threads |
| **Design System** | Custom Indian heritage parchment & temple theme with light/dark CSS tokens |

---

### Language Breakdown

![Languages breakdown](docs/languages.svg)

---

## Conceptual Project Structure

```text
AksharBodh-AI-V1/
├── README.md                  # Public overview & architecture (this file)
├── CHANGELOG.md               # High-level milestone history
├── ROADMAP.md                 # Planned V1.x and V2 enhancements
├── SECURITY.md                # Responsible disclosure & privacy posture
├── LICENSE                    # Proprietary — All Rights Reserved
└── docs/
    └── screenshots/           # UI gallery assets (upload clean screenshots here)
```

> The complete working codebase, internal configurations, and active modules are stewarded privately as proprietary assets and are shared selectively for verified reviews or collaborations.

---

## Preview Gallery

Place sanitised screenshots inside [`docs/screenshots/`](docs/screenshots/) and link them here once uploaded:

* `pravesh.png` — Pravesh welcome & upload hall
* `granthagriha.png` — Granthagriha manuscript archive
* `pathan-kaksh.png` — Pathan Kaksh 3-pane reading room
* `vidya-sabha.png` — Vidya Sabha AI scholar workspace (light & dark mode)
* `lipi-shala.png` — Lipi Shala OCR & translation studio

---

## Security & Privacy

* **No internal telemetry exposure:** Engine identifiers and internal stack details are masked from the UI and health endpoints.
* **Self-probe protection:** Meta-queries asking about internal implementation are cleanly redirected back to the user's study session.
* **Local-first design:** Designed to process personal study material without forcing cloud lock-in.

See [SECURITY.md](SECURITY.md) for responsible disclosure guidance.

---

## Roadmap

See [ROADMAP.md](ROADMAP.md) for upcoming work, including a 6-step onboarding tour, per-user storage quotas, authentication, and multi-user deployment hardening.

---

## Ownership & License

Designed, engineered, and owned by **Mayur Bipin Mishra**.

**Copyright © 2026 Mayur Bipin Mishra. All Rights Reserved.**  
This project is proprietary. No permission is granted to copy, fork for redistribution, modify, publish, sublicense, or commercially use any part of this work or its design assets without prior written consent.

For demos, collaborations, or inquiries, please reach out via the GitHub profile linked to this repository.
