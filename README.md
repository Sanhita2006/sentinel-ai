 <div align="center">

<p align="center">
  <img
    src="./Sentinel%20AI%20Cyber%20Defense%20Dashboard.png"
    alt="SENTINEL AI Cyber Defense Dashboard"
    width="100%"
  />
</p>

# 🛡️ SENTINEL AI

### AI-POWERED WEB THREAT DETECTION & DIGITAL TRUST INTELLIGENCE

**Investigate. Detect. Understand. Protect.**

A cybersecurity intelligence platform designed to help users investigate suspicious websites, identify potential scams, and understand digital threats through evidence-based analysis.

<br/>

<img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
<img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express"/>
<img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite"/>
<img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama"/>

<br/><br/>

[Explore Repository](https://github.com/Sanhita2006/sentinel-ai) · [Report an Issue](https://github.com/Sanhita2006/sentinel-ai/issues) · [MIT License](LICENSE)

</div>

---

# 📌 TABLE OF CONTENTS

- [About the Project](#-01--about-the-project)
- [Problem Statement](#-02--problem-statement)
- [Key Features](#-03--key-features)
- [How It Works](#-04--how-it-works)
- [Technology Stack](#-05--technology-stack)
- [System Architecture](#-06--system-architecture)
- [Project Structure](#-07--project-structure)
- [Getting Started](#-08--getting-started)
- [Environment Configuration](#-09--environment-configuration)
- [Security & Responsible Usage](#-10--security--responsible-usage)
- [Limitations](#-11--limitations)
- [Future Roadmap](#-12--future-roadmap)
- [Contributing](#-13--contributing)
- [License](#-14--license)

---

# 🚀 01 — ABOUT THE PROJECT

### The internet is growing. So are digital threats.

Every day, users encounter suspicious websites, phishing links, fraudulent messages, misleading domains, and potentially unsafe online services.

Identifying these threats is becoming increasingly difficult because security information is scattered across different tools and platforms.

**SENTINEL AI** aims to simplify this process by bringing multiple cybersecurity investigation capabilities into one unified intelligence platform.

It combines:

- Website investigation and URL analysis.
- Phishing detection workflows.
- Scam message analysis.
- TLS certificate intelligence interface.
- Threat intelligence integration.
- Evidence-based risk assessment.
- Locally hosted AI-assisted explanations.

### 🎯 Our Mission

To make cybersecurity investigation more accessible, understandable, and evidence-driven.

<blockquote>
  <b>Our Vision</b>

  Help users move beyond simple security warnings and understand the evidence behind potential digital threats.
</blockquote>

---

# ⚠️ 02 — PROBLEM STATEMENT

### The challenges of today's digital world

| Cybersecurity Challenge | SENTINEL AI Approach |
|---|---|
| Suspicious websites | Website investigation |
| Phishing attempts | Phishing detection workflows |
| Fraudulent messages | Scam message analysis |
| Domain security concerns | DNS and URL investigation |
| Certificate trust information | TLS certificate intelligence interface |
| Scattered threat information | Threat intelligence integration |
| Difficult technical findings | AI-assisted explanations |
| Unclear security warnings | Evidence-based risk scoring |

### 💡 Our Approach

Instead of relying on one security signal, SENTINEL AI brings together multiple investigation components to provide a more understandable security assessment.

---

# ✨ 03 — KEY FEATURES

## 🌐 1. Website Investigation

Investigate submitted URLs and collect security-related information.

The backend investigation engine includes:

- URL parsing and normalization.
- URL validation.
- Server-Side Request Forgery (SSRF) protection checks.
- DNS resolution and record analysis.
- Heuristic-based suspicious URL detection.
- Threat intelligence feed integration.
- Evidence-based risk scoring.

The goal is to combine multiple technical signals rather than relying on a single indicator.

## 🎣 2. Phishing Detection

A dedicated phishing detection interface designed to help users investigate suspicious websites.

Investigation signals include:

- Suspicious URL patterns.
- Unusual domain structures.
- Potentially misleading URL characteristics.
- Security findings from the investigation engine.

## 💬 3. Scam Message Analysis

Analyze suspicious message content to identify potential scam and social-engineering indicators.

The workflow is intended to identify:

- Suspicious or fraudulent language.
- Urgent payment-related requests.
- Requests for sensitive information.
- Suspicious links extracted from messages.
- Potential impersonation attempts.

The application includes a locally hosted Ollama model for supported AI-assisted analysis.

## 🔐 4. TLS Certificate Intelligence

A dedicated interface for presenting certificate-related trust information.

It helps users understand HTTPS and certificate security information.

The completeness of certificate inspection depends on the implemented backend checks and available certificate data.

## 🧠 5. AI-Powered Security Assistance

SENTINEL AI integrates local AI inference through Ollama.

<details>
<summary><b>Local AI Configuration</b></summary>

| Component | Configuration |
|---|---|
| AI Runtime | Ollama |
| Configured Model | Qwen 3.5 4B |
| Local Service | `http://127.0.0.1:11434` |
| Inference Type | Local model inference |

</details>

AI assistance aims to make technical security findings easier to understand.

## 📊 6. Risk Assessment & Explainable Evidence

The backend includes a risk-scoring component.

Important investigation modules include:

- `scoring.ts`
- `heuristics.ts`
- `parser.ts`
- `dns.ts`
- `threatFeeds.ts`

These components contribute to structured security assessments.

A risk score should always be interpreted alongside its supporting evidence.

## 🛡️ 7. Security Assessment

A dedicated interface for presenting website security-related information.

The actual coverage depends on the checks implemented and the evidence returned by the backend.

## 📡 8. Threat Intelligence

Threat-feed integration provides additional context during suspicious URL and domain investigations.

Feed availability and coverage depend on configured sources.

## 📄 9. Reports & Investigation History

Dedicated application sections help users review investigation information and navigate security findings.

## ⛓️ 10. Blockchain Verification Interface

SENTINEL AI includes a Blockchain Verification interface as part of its digital trust concept.

A cryptographic, tamper-evident report registry is a potential future enhancement. The current interface should not be interpreted as proof of an operational on-chain verification system.

---

# 🔄 04 — HOW IT WORKS

### From suspicious input to an informed security assessment.

The investigation workflow follows a structured process involving input validation, technical investigation, risk scoring, and AI-assisted explanation.

```mermaid
flowchart TD

    A(["👤 USER INPUT<br/>URL / Domain / Message"])

    B["🔍 INPUT PROCESSING<br/>Parsing & Validation"]

    C["🛡️ SECURITY INVESTIGATION"]

    D["🌐 DNS ANALYSIS"]
    E["🧩 HEURISTIC ANALYSIS"]
    F["📡 THREAT INTELLIGENCE"]

    G["📊 RISK ASSESSMENT<br/>Evidence & Risk Scoring"]

    H["🧠 AI ASSISTANCE<br/>Human-readable Explanation"]

    I["📄 INVESTIGATION REPORT<br/>Security Findings"]

    J(["✅ INFORMED SECURITY DECISION"])

    A --> B
    B --> C

    C --> D
    C --> E
    C --> F

    D --> G
    E --> G
    F --> G

    G --> H
    H --> I
    I --> J

    style A fill:#172554,color:#FFFFFF,stroke:#60A5FA
    style C fill:#164E63,color:#FFFFFF,stroke:#22D3EE
    style G fill:#713F12,color:#FFFFFF,stroke:#FBBF24
    style H fill:#312E81,color:#FFFFFF,stroke:#A78BFA
    style I fill:#14532D,color:#FFFFFF,stroke:#4ADE80
    style J fill:#14532D,color:#FFFFFF,stroke:#4ADE80
```

### Understanding the Workflow

| Stage | Process | Purpose |
|---|---|---|
| 01 | User Input | Accept suspicious URL, domain, or message |
| 02 | Input Processing | Parse and validate input |
| 03 | Investigation | Run available security checks |
| 04 | DNS Analysis | Collect domain-related information |
| 05 | Heuristic Analysis | Evaluate suspicious patterns |
| 06 | Threat Intelligence | Add available threat context |
| 07 | Risk Assessment | Combine investigation signals |
| 08 | AI Assistance | Generate understandable explanations |
| 09 | Investigation Report | Present security findings |

*The exact workflow varies depending on the selected analysis module.*

---

# 🛠️ 05 — TECHNOLOGY STACK

<div align="center">

### Built With Modern Technologies

*Powering an intelligent cybersecurity investigation experience.*

<br/>

<img src="https://skillicons.dev/icons?i=react,ts,vite,tailwind,nodejs,express,git,github&theme=dark&perline=8" alt="SENTINEL AI Technology Stack"/>

</div>

<br/>

### 💻 Technology & Purpose

<table>
<thead>
<tr>
<th align="center">Technology</th>
<th align="center">Purpose</th>
</tr>
</thead>
<tbody>
<tr>
<td>⚛️ <b>React 19</b></td>
<td>Component-based frontend application and user interface.</td>
</tr>
<tr>
<td>🔷 <b>TypeScript</b></td>
<td>Type-safe application development.</td>
</tr>
<tr>
<td>⚡ <b>Vite</b></td>
<td>Frontend development server and production build tooling.</td>
</tr>
<tr>
<td>🎨 <b>Tailwind CSS</b></td>
<td>UI styling and responsive interface design.</td>
</tr>
<tr>
<td>🎯 <b>Lucide React</b></td>
<td>Interface icons.</td>
</tr>
<tr>
<td>✨ <b>Motion</b></td>
<td>UI animations and motion effects.</td>
</tr>
<tr>
<td>🟩 <b>Node.js</b></td>
<td>Backend JavaScript runtime.</td>
</tr>
<tr>
<td>🚀 <b>Express.js</b></td>
<td>Backend server and REST API handling.</td>
</tr>
<tr>
<td>🦙 <b>Ollama</b></td>
<td>Locally hosted AI inference.</td>
</tr>
<tr>
<td>🧠 <b>Qwen 3.5 4B</b></td>
<td>Configured local AI model.</td>
</tr>
<tr>
<td>🔍 <b>Custom Heuristics</b></td>
<td>Suspicious URL pattern analysis.</td>
</tr>
<tr>
<td>🌐 <b>DNS Modules</b></td>
<td>Domain and DNS investigation.</td>
</tr>
<tr>
<td>📡 <b>Threat Feeds</b></td>
<td>Threat intelligence integration.</td>
</tr>
</tbody>
</table>

---

# 🏗️ 06 — SYSTEM ARCHITECTURE

### How the components work together

SENTINEL AI follows a frontend-and-backend architecture with a dedicated investigation engine and local AI inference layer.

```mermaid
flowchart TB

    U(["👤 USER"])

    subgraph FRONTEND["PRESENTATION LAYER"]
        A["React Application"]
        B["Dashboard & Investigation"]
        C["Phishing & Scam Analysis"]
        D["Security & Reports"]
    end

    subgraph BACKEND["BACKEND LAYER"]
        E["Node.js + Express Server"]
        F["API Routes & Request Processing"]
    end

    subgraph ENGINE["INVESTIGATION ENGINE"]
        G["URL Parser & Validation"]
        H["SSRF Protection"]
        I["DNS Analysis"]
        J["Heuristics & Risk Scoring"]
        K["Threat Intelligence"]
    end

    subgraph AI["LOCAL AI LAYER"]
        L["Ollama Runtime"]
        M["Qwen 3.5 4B"]
    end

    U --> A
    A --> B
    A --> C
    A --> D

    B --> E
    C --> E
    D --> E

    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K

    K --> L
    L --> M

    M --> N["AI-assisted Explanation"]
    K --> O["Security Findings"]

    N --> P(["📄 Investigation Results"])
    O --> P

    style U fill:#172554,color:#fff,stroke:#60A5FA
    style E fill:#164E63,color:#fff,stroke:#22D3EE
    style J fill:#713F12,color:#fff,stroke:#FBBF24
    style M fill:#312E81,color:#fff,stroke:#A78BFA
    style P fill:#14532D,color:#fff,stroke:#4ADE80
```

### Architecture Components

| Layer | Responsibility |
|---|---|
| Frontend | React-based interface and investigation screens |
| Backend | Express server and API request handling |
| Investigation Engine | URL parsing, SSRF checks, DNS, heuristics and scoring |
| Threat Intelligence | Integration with configured threat feeds |
| Local AI | Ollama-based local model inference |

---

# 📁 07 — PROJECT STRUCTURE

```text
sentinel-ai/
│
├── src/
│   ├── components/
│   │   ├── common/
│   │   │   ├── DemoNoticeModal.tsx
│   │   │   ├── InvestigationSearchBar.tsx
│   │   │   ├── SeverityBar.tsx
│   │   │   └── StatusBadge.tsx
│   │   │
│   │   └── layout/
│   │       ├── Header.tsx
│   │       └── Sidebar.tsx
│   │
│   ├── data/
│   │   └── mockData.ts
│   │
│   ├── pages/
│   │   ├── AiSecurityAssistantPage.tsx
│   │   ├── BlockchainVerificationPage.tsx
│   │   ├── DashboardPage.tsx
│   │   ├── InvestigationHistoryPage.tsx
│   │   ├── PhishingDetectionPage.tsx
│   │   ├── ReportsPage.tsx
│   │   ├── ScamMessageAnalysisPage.tsx
│   │   ├── SecurityAssessmentPage.tsx
│   │   ├── SettingsPage.tsx
│   │   ├── ThreatIntelligencePage.tsx
│   │   ├── TlsCertificatePage.tsx
│   │   └── WebsiteInvestigationPage.tsx
│   │
│   ├── server/
│   │   ├── routes/
│   │   │   └── investigate.ts
│   │   ├── dns.ts
│   │   ├── geminiService.ts
│   │   ├── heuristics.ts
│   │   ├── parser.ts
│   │   ├── scoring.ts
│   │   ├── ssrf.ts
│   │   └── threatFeeds.ts
│   │
│   ├── types/
│   │   └── index.ts
│   │
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
│
├── .env.example
├── .gitignore
├── index.html
├── package.json
├── package-lock.json
├── server.ts
├── tsconfig.json
├── vite.config.ts
└── README.md
```

---

# 🚀 08 — GETTING STARTED

### Run SENTINEL AI locally

#### Prerequisites

Make sure the following are installed:

- [Node.js](https://nodejs.org/)
- [Git](https://git-scm.com/)
- [Ollama](https://ollama.com/)

### Step 1 — Clone the repository

```bash
git clone https://github.com/Sanhita2006/sentinel-ai.git
```

### Step 2 — Open the project

```bash
cd sentinel-ai
```

### Step 3 — Install dependencies

```bash
npm install
```

### Step 4 — Install the local AI model

Make sure Ollama is installed and running.

```bash
ollama pull qwen3.5:4b
```

Verify the model:

```bash
ollama list
```

### Step 5 — Configure environment variables

Create a `.env` file in the project root.

Use `.env.example` as your reference.

### Step 6 — Start the application

```bash
npm run dev
```

Open the application in your browser:

```text
http://localhost:3000
```

The Express server mounts the Vite development middleware and backend API.

---

# 🔑 09 — ENVIRONMENT CONFIGURATION

SENTINEL AI uses environment configuration for local services and optional integrations.

### Example Ollama configuration

```env
OLLAMA_BASE_URL=http://127.0.0.1:11434
OLLAMA_MODEL=qwen3.5:4b
PORT=3000
```

Additional variables may be required depending on the enabled integrations.

Refer to `.env.example` and the relevant backend implementation.

<blockquote>
  <b>Security Reminder</b>

  Never commit real API keys, passwords, access tokens, or private environment files to GitHub.
</blockquote>

### Build & Validation

Build the frontend:

```bash
npm run build
```

Run TypeScript validation:

```bash
npm run lint
```

Start the development server:

```bash
npm run dev
```

Test using both suspicious and benign inputs.

---

# 🔒 10 — SECURITY & RESPONSIBLE USAGE

Security is a core consideration in SENTINEL AI.

The backend includes URL parsing, validation, and SSRF protection components.

### Security Practices

- Validate and normalize user-provided URLs.
- Apply SSRF protection before outbound requests.
- Avoid exposing private environment variables.
- Treat external threat-feed data as untrusted input.
- Do not treat HTTPS as proof that a website is legitimate.
- Treat AI-generated explanations as assistance, not definitive verdicts.
- Support risk assessments with investigation evidence.

### Responsible Usage

SENTINEL AI is intended for defensive security investigation, education, and awareness.

Only investigate systems and resources that you are authorized to assess.

---

# ⚖️ 11 — LIMITATIONS

SENTINEL AI is an evolving cybersecurity project.

Current limitations include:

- Threat intelligence coverage depends on configured feeds.
- AI-generated output may be incomplete or incorrect.
- Local AI performance depends on available hardware.
- A low risk score does not guarantee that a website is safe.
- Not every interface module necessarily performs a complete automated scan.
- TLS and blockchain modules must be evaluated against their actual backend implementations.
- The platform should not replace professional security audits.

Transparency is important when interpreting cybersecurity results.

---

# 🛣️ 12 — FUTURE ROADMAP

Our goal is to evolve SENTINEL AI into a more comprehensive digital trust and cybersecurity intelligence platform.

| Upcoming Enhancement | Objective |
|---|---|
| Advanced Phishing Detection | Improve suspicious website identification |
| Expanded Threat Intelligence | Add more threat intelligence providers |
| Advanced TLS Analysis | More comprehensive certificate inspection |
| Improved Scam Detection | Better social-engineering analysis |
| Evidence Timeline | Improve investigation history |
| PDF Security Reports | Downloadable evidence-backed reports |
| Blockchain Registry | Tamper-evident report verification |
| Automated Security Testing | Improve reliability and coverage |
| Performance Optimization | Faster investigation workflows |

---

# 🤝 13 — CONTRIBUTING

Contributions, suggestions, and improvements are welcome.

### Contribution Workflow

1. Fork this repository.
2. Create a feature branch.

```bash
git checkout -b feature/your-feature
```

3. Make your changes.
4. Test your implementation.
5. Commit your changes.

```bash
git commit -m "Add: describe your feature"
```

6. Push your branch.

```bash
git push origin feature/your-feature
```

7. Open a Pull Request.

Please avoid committing secrets, local environment files, or unnecessary generated files.

---

# 📜 14 — LICENSE

This project is distributed under the **MIT License**.

See the [LICENSE](LICENSE) file for details.

---

<div align="center">

# 🛡️ SENTINEL AI

### Investigate Smart. Stay Alert. Build Digital Trust.

**AI-Powered Web Threat Detection & Digital Trust Intelligence**

[![GitHub](https://img.shields.io/badge/GitHub-Sanhita2006-181717?style=for-the-badge&logo=github)](https://github.com/Sanhita2006)

<br/>

*Built with a focus on safer, smarter, and more informed digital experiences.*

**⭐ If you find this project interesting, consider giving it a star!**

</div>
