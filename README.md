<div align="center">

# AksharBodh AI · अक्षरबोध AI

**Beyond Reading. Into Understanding.**  
*पढ़ने से समझने तक।*

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20App-C86D2D?style=for-the-badge)](https://aksharbodh-ai.vercel.app/?ref=github)
[![Status](https://img.shields.io/badge/Status-Active%20Development-2E7D32?style=for-the-badge)](#roadmap)
[![Architecture](https://img.shields.io/badge/Architecture-Local--First-5C4033?style=for-the-badge)](#system-architecture)
[![License](https://img.shields.io/badge/License-Proprietary-424242?style=for-the-badge)](#ownership--license)

A privacy-first multilingual study and manuscript intelligence platform transforming scanned PDFs, printed folios, camera captures, and English–Devanagari notes into searchable, page-cited, translated, and spoken knowledge.

[Live Demo](#live-demo) · [Sanctuary Halls](#the-five-sanctuary-halls) · [Quick Commands](#vidya-sabha-quick-commands) · [Architecture](#system-architecture) · [Security](#security--privacy)

</div>

> **Showcase Notice:** This public repository presents the architecture, interface design, and capabilities of **AksharBodh AI V1**. Core source code and deployment configurations are maintained privately to protect intellectual property and ongoing development. Technical walkthroughs are available on request for verified reviews or collaborations.

<p align="center">
  <a href="https://github.com/Mxyur05/AksharBodh-AI-V1/releases/tag/v1.0.0">
    <img src="docs/demo.webp" alt="AksharBodh AI Walkthrough" width="100%" />
  </a>
</p>

> 🔇 Inline preview is silent. [Watch full 1080p walkthrough with audio (v1.0.0)](https://github.com/Mxyur05/AksharBodh-AI-V1/releases/tag/v1.0.0)

---


## Live Demo

**[Open AksharBodh AI →](https://aksharbodh-ai.vercel.app/?ref=github)**

| Tier | Deployment Model | Availability |
| :--- | :--- | :--- |
| **Web Interface** | Static client deployed on a cloud edge hosting platform | Always online (instant page loads & link previews) |
| **Processing Backend** | Application services hosted on a cloud Linux virtual machine | On-demand (auto-sleeps after idle periods; active OCR, Q&A, translation, and speech features require the VM to be awake) |

*For a live guided walkthrough while the backend VM is asleep, please reach out via the GitHub profile below.*

---

## Overview

Modern study and archival workflows fragment across OCR tools, translation tabs, PDF viewers, and note apps. **AksharBodh AI** unifies the full pipeline inside an Indian heritage manuscript workspace:

* **Page-Cited Grounded Q&A:** Answers stay anchored to source folio numbers so claims can be checked instantly against the original scan.
* **English–Devanagari Core, Multilingual Reach:** Built around English and Devanagari manuscripts with OCR, translation, and voice synthesis spanning Indian and global languages.
* **Structured Study Tooling:** Convert dense readings into summaries, study notes, glossaries, practice quizzes, and exportable transcripts from one interface.
* **Privacy-First Design:** Engineered for local-first execution without mandatory cloud lock-in.

---

## The Five Sanctuary Halls

| Hall | Role | Core Capabilities |
| :--- | :--- | :--- |
| **Pravesh** | Welcome & Intake | Drag-and-drop folio upload, quick navigation, and live readiness status |
| **Granthagriha** | Manuscript Archive | Searchable library with pinning, filtering, sorting, folio counts, and export |
| **Pathan Kaksh** | Reading Room | Side-by-side folio preview, editable transcript, sticky notes, highlights, zoom, and study assistant |
| **Vidya Sabha** | AksharBodh AI Chat | Grounded Q&A with clickable folio citations, slash commands, reply translation, speech playback, note saving, search, and MD/TXT/PDF/PNG export |
| **Lipi Shala** | OCR Studio | Standalone scan-to-text extraction, multilingual translation across Indian & global languages, and listen-aloud playback |

---

## Vidya Sabha Quick Commands

| Command | Action |
| :--- | :--- |
| `/short` | Generate a concise synopsis of the active manuscript |
| `/detail` | Produce a structured, detailed commentary |
| `/sutras` | Extract core points and high-yield takeaways |
| `/quiz [n\|topic]` | Create practice questions with answer hints |
| `/terms [topic]` | Build a quick revision glossary |
| `/eli5 [topic]` | Explain complex passages in plain everyday language |
| `/hi` · `/mr` · `/en` | Translate the latest reply into Hindi, Marathi, or English |
| `/search [word]` | Search within the active conversation thread |
| `/export [fmt]` | Export transcript as Markdown, TXT, PDF, or PNG card |
| `/clr` | Clear conversation history for the active manuscript |
| `/help` | Toggle the inline slash-command reference |

---

## System Architecture

```text
User Browser (Web Client — Cloud Edge Hosting Platform)
        │
        ▼  HTTPS / Same-Origin API Routing
Application Service Layer (Cloud Linux Virtual Machine)
        ├── Document Intake & Hybrid OCR Pipeline
        ├── Retrieval & Page-Cited Grounding Engine
        ├── Translation & Speech Synthesis Services
        └── Embedded Relational Store (Manuscripts, Notes, Threads)
```

### Technology Overview

| Layer | Public Summary |
| :--- | :--- |
| **Frontend** | React, Vite, Tailwind CSS, Framer Motion, Lucide Icons |
| **Backend Services** | Python REST API service layer with automated verification tests |
| **Document Intelligence** | Hybrid PDF/image extraction, multilingual translation, and speech playback |
| **AI & Grounding** | Local-first inference pipeline with page-aware citations and strict prompt guardrails |
| **Storage** | Embedded local relational database for manuscripts, sticky notes, and chat threads |
| **Design System** | Custom Indian heritage parchment & temple theme with light/dark CSS tokens |

## Language Breakdown

> Source distribution reflects the private reference implementation (`AksharBodh-AI`); this public showcase repository contains documentation and visual assets.

![Language Breakdown](docs/language-breakdown.svg)

### Stack & tooling tags

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

---

## Visual Walkthrough

Sanitized workspace previews live in `docs/screenshots/` and highlight the five-hall experience across light and dark modes:

| Hall | Highlight |
| :--- | :--- |
| **Pravesh** | Landing showcase, manuscript intake, and live status |
| **Granthagriha** | Archive grid with search, pinning, sorting, and export |
| **Pathan Kaksh** | 3-pane reading room with editable transcripts and annotations |
| **Vidya Sabha** | Citation-backed Q&A workspace (light & dark themes) |
| **Lipi Shala** | Standalone OCR extraction, translation, and listen-aloud panel |

---

## Repository Layout

```text
AksharBodh-AI-V1/
├── README.md        # Architecture, capabilities, and showcase overview
├── CHANGELOG.md     # High-level milestone history
├── ROADMAP.md       # Planned V1.x and V2 enhancements
├── SECURITY.md      # Responsible disclosure & privacy posture
├── LICENSE          # Proprietary — All Rights Reserved
└── docs/            # Visual walkthrough assets & charts
```

---

## Security & Privacy

* **Masked runtime telemetry:** Model identifiers, server internals, and environment details are kept out of the live UI and public health responses.
* **Prompt self-probe guardrails:** Meta-queries attempting to inspect internal implementation are redirected cleanly back to the active study workflow.
* **Local-first posture:** Built to keep personal study material under user control rather than forcing third-party lock-in.

See [`SECURITY.md`](SECURITY.md) for responsible disclosure details.

---

## Roadmap

Upcoming milestones are tracked in [`ROADMAP.md`](ROADMAP.md), including a guided 6-step onboarding tour, per-user storage quotas, authentication, and hardened multi-user deployment.

---

## Ownership & License

Designed, engineered, and owned by **Mayur Bipin Mishra**.

Copyright © 2026 Mayur Bipin Mishra. **All Rights Reserved.**  
This project is proprietary. Copying, redistributing, modifying, publishing, sublicensing, or commercially using any part of this work or its design assets requires prior written consent.

For demos, evaluations, or collaboration inquiries, reach out via GitHub ([@Mxyur05](https://github.com/Mxyur05)).
