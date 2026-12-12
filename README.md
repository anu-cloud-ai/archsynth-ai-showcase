# ⚡ ArchSynth AI — AI-Powered Solution Architecture Assistant

> **From Business Requirements to Intelligent Architecture**
>
> **Showcase Repository**: The core implementation resides in a private production repository. This repository provides the technical architecture overview, system design patterns, and engineering specifications for technical recruiters, hiring managers, and cloud architects.

---

## 📸 Executive Overview & Interface Showcase

| View | Preview |
| :--- | :--- |
| **Studio & Target Architecture Flow** | ![ArchSynth AI Dashboard](./docs/screenshots/dashboard-preview.png) |
| **Requirements, Goals & Integration Breakdown** | ![ArchSynth AI Studio Breakdown](./docs/screenshots/dashboard-preview2.png) |
| **AWS Service Recommendations & Cost Tier** | ![Cloud Cost Calculator](./docs/screenshots/cost-calculator.png) |
| **Slide-Over BRD Q&A Assistant** | ![BRD Q&A Side Panel](./docs/screenshots/BRD-QnA-Chat.png) |

**ArchSynth AI** transforms static Business Requirement Documents (BRDs) into actionable, cloud-native technical blueprints in seconds.

By empowering architects, accelerating design, and delivering better solutions, ArchSynth AI automatically analyzes BRDs, extracts core requirements and integration points, isolates business goals, calculates cloud cost tiers, synthesizes end-to-end AWS architecture flowcharts, and provides grounded Q&A over uploaded BRDs.

---

## 🔄 How ArchSynth AI Works

1. **Business Requirements Document (BRD):** Analyzes raw BRD uploads (`.pdf`, `.docx`, `.txt`, `.md`).
2. **AI Requirement Analysis:** Extracts problem statements, core goals, business objectives, and integration points.
3. **High-Level Architecture Flow:** Generates an end-to-end visual solution flowchart via Mermaid.js.
4. **AWS Service Recommendations:** Suggests relevant AWS cloud services tailored to operational and functional needs.
5. **Estimated Cloud Cost Tier:** Provides a high-level cloud cost estimate categorized into **Low**, **Medium**, or **High** tiers.
6. **Grounded BRD Q&A Side Panel:** Lets architects ask follow-up questions against the indexed BRD context in a slide-over drawer.

---

## 🌟 What ArchSynth AI Does

- **Analyzes BRD:** Extracts key business requirements, integration points, and business goals.
- **Generates Architecture Flow:** Creates a high-level, end-to-end solution flow.
- **Recommends AWS Services:** Suggests the most relevant AWS services for your needs.
- **Provides Cloud Cost Tier:** Provides a high-level cloud cost estimate (**Low** / **Medium** / **High**).
- **Interactive BRD Q&A:** Answers contextual questions about SLAs, integrations, and migration gaps in a side panel.

---

## 🏗️ System Architecture & Technology Stack

### Core Stack & Technical Rationale

| Layer | Technology | Engineering Focus & Rationale |
| :--- | :--- | :--- |
| **Frontend Platform** | **Next.js (App Router)** | Server/Client Component isolation, type safety, low-latency client rendering |
| **Styling & Design System** | **Tailwind CSS & Lucide Icons** | Custom dark-mode design token system, responsive grid alignment, slide-over side panel UX |
| **Diagram Engine** | **Mermaid.js (Client-Side)** | Asynchronous SVG graph rendering, dynamic theme matching, client-side fallback handling |
| **AI Ingestion & Inference** | **Groq SDK (`openai/gpt-oss-120b`)** | High-throughput inference for BRD architecture synthesis and grounded BRD Q&A |
| **Document Processing** | **Mammoth.js & PDF-Parse** | Binary text extraction, formatting normalization, stream buffer processing |
| **Type Safety & Validation** | **TypeScript (Strict Mode)** | End-to-end interface contracts between API responses (`/api/analyze-brd`, `/api/brd-chat`) and UI layers |

---

## 🚀 Phase 2 Highlights & Roadmap

- **💬 Slide-Over BRD Q&A Assistant:** Ask contextual questions about the uploaded BRD with markdown formatting and one-click copy.
- **📊 Architecture Diagrams:** Auto-generate visual service flowcharts with re-render controls.
- **💡 Best Practices & Patterns:** Highlight architecture trade-offs, edge cases, and cloud considerations.
- **🧭 Solution Guidance:** Help evaluate options and make informed architectural decisions.
- **🛡️ Architecture Decision Insights:** Explain decisions and trade-offs with clarity.

---

## 👥 Empowering Architects

- **Accelerating Design**
- **Delivering Better Solutions**

---

## 📩 Contact & Code Review

The source code for this project is maintained in a private repository to protect underlying prompt structures and API configurations.

If you are a hiring manager or recruiter interested in a live demo, architecture walkthrough, or code review, please get in touch:

- **Email:** [anu.20d@mail.com](mailto:anu.20d@mail.com)
- **LinkedIn:** [linkedin.com/in/anushri-das](https://linkedin.com/in/anushri-das)