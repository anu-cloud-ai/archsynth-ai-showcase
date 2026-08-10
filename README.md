# ⚡ ArchSynth AI — AI-Powered Solution Architecture Assistant

> **From Business Requirements to Intelligent Architecture**
> 
> **Showcase Repository**: The core implementation resides in a private production repository. This repository provides the technical architecture overview, system design patterns, and engineering specifications for technical recruiters, hiring managers, and cloud architects.

---

## 📸 Executive Overview & Interface Showcase

![ArchSynth AI Dashboard](./docs/screenshots/dashboard-preview.png)
![Cloud Cost Calculator](./docs/screenshots/cost-calculator.png)

**ArchSynth AI** transforms static Business Requirement Documents (BRDs) into actionable, cloud-native technical blueprints in seconds. 

By empowering architects, accelerating design, and delivering better solutions, ArchSynth AI automatically analyzes BRDs, extracts core requirements and integration points, isolates business goals, calculates cloud cost tiers, and synthesizes end-to-end AWS architecture sequence flows.

---

## 🔄 How ArchSynth AI Works

1. **Business Requirements Document (BRD):** Analyzes raw BRD uploads (`.pdf`, `.docx`, `.txt`, `.md`).
2. **AI Requirement Analysis:** Extracts key business requirements, integration points, and high-level goals.
3. **High-Level Architecture Flow:** Generates an end-to-end visual solution flowchart.
4. **AWS Service Recommendations:** Suggests the most relevant AWS cloud services tailored to operational needs.
5. **Estimated Cloud Cost Tier:** Provides a high-level cloud cost estimate categorized into **Low**, **Medium**, or **High** tiers.

---

## 🌟 What ArchSynth AI Does

* **Analyzes BRD:** Extracts key business requirements, integration points, and business goals.
* **Generates Architecture Flow:** Creates a high-level, end-to-end solution flow.
* **Recommends AWS Services:** Suggests the most relevant AWS services for your needs.
* **Provides Cloud Cost Tier:** Provides a high-level cloud cost estimate (**Low** / **Medium** / **High**).

---

## 🏗️ System Architecture & Technology Stack

### Core Stack & Technical Rationale

| Layer | Technology | Engineering Focus & Rationale |
| :--- | :--- | :--- |
| **Frontend Platform** | **Next.js 14 (App Router)** | Server/Client Component isolation, type safety, low-latency client rendering |
| **Styling & Design System** | **Tailwind CSS & Lucide Icons** | Custom dark-mode design token system, responsive grid alignment, visual status indicators |
| **Diagram Engine** | **Mermaid.js (Client-Side)** | Asynchronous SVG graph rendering, dynamic theme matching, client-side fallback handling |
| **AI Ingestion & Inference** | **Groq SDK (`llama-3.3-70b-versatile`)** | Ultra-low latency inference engine using high-throughput LPU acceleration |
| **Document Processing** | **Mammoth.js & PDF-Parse** | Binary text extraction, formatting normalization, stream buffer processing |
| **Type Safety & Validation** | **TypeScript (Strict Mode)** | End-to-end interface contracts between API responses and UI presentation layers |

---

## 🚀 Phase 2: What's Next (Roadmap)

* **💬 AI Assistant for BRD Q&A:** Ask questions about the BRD and get contextual answers.
* **📊 Architecture Diagrams:** Auto-generate detailed architecture diagrams.
* **💡 Best Practices & Patterns:** Recommend architecture patterns and cloud best practices.
* **🧭 Solution Guidance:** Help evaluate options and make informed architectural decisions.
* **🛡️ Architecture Decision Insights:** Explain decisions and trade-offs with clarity.

---

## 👥 Empowering Architects

* **Accelerating Design**
* **Delivering Better Solutions**

---

## 📩 Contact & Code Review

The source code for this project is maintained in a private repository to protect underlying prompt structures and API configurations. 

If you are a hiring manager or recruiter interested in a live demo, architecture walkthrough, or code review, please get in touch:

* **Email:** [anu.20d@mail.com](mailto:anu.20d@mail.com)
* **LinkedIn:** [linkedin.com/in/anushri-das](https://linkedin.com/in/anushri-das)
