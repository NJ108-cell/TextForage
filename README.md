# TextForge

[![Stars](https://img.shields.io/github/stars/NJ108-cell/TextForage?style=flat-square)](https://github.com/NJ108-cell/TextForage/stargazers) [![Last commit](https://img.shields.io/github/last-commit/NJ108-cell/TextForage?style=flat-square&branch=main)](https://github.com/NJ108-cell/TextForage/commits/main) [![Primary language](https://img.shields.io/github/languages/top/NJ108-cell/TextForage?style=flat-square)](https://github.com/NJ108-cell/TextForage)

**Project dashboard:** [Repository](https://github.com/NJ108-cell/TextForage) · [Issues](https://github.com/NJ108-cell/TextForage/issues) · [Commits](https://github.com/NJ108-cell/TextForage/commits/main) · [Releases](https://github.com/NJ108-cell/TextForage/releases) · [Live project](https://surl.li/zropsz)

<table><tr><td><strong>TEXTFORGE / WRITING TOOLCHAIN</strong><br>Four focused modes for originality, natural phrasing, rewording, and text-signal review.</td></tr><tr><td><code>REWRITE</code> &nbsp; <code>REFINE</code> &nbsp; <code>PARAPHRASE</code> &nbsp; <code>CHECK</code></td></tr></table>

<details><summary>Open the writing-workbench index</summary>

[Core modules](#core-modules) · [Features](#features) · [Architecture](#architecture)

</details>


<table>
<tr><td colspan="5" align="center"><strong>WRITING WORKBENCH / LIVE REPOSITORY PULSE</strong><br><sub>Project-level counters and activity, not account-wide profile totals.</sub></td></tr>
<tr><td colspan="5" align="center"><a href="https://github.com/NJ108-cell/TextForage/stargazers"><img src="https://img.shields.io/github/stars/NJ108-cell/TextForage?style=for-the-badge&amp;color=E879F9&amp;logo=github&amp;logoColor=white" alt="TextForage Stars"></a> <a href="https://github.com/NJ108-cell/TextForage/network/members"><img src="https://img.shields.io/github/forks/NJ108-cell/TextForage?style=for-the-badge&amp;color=E879F9&amp;logo=github&amp;logoColor=white" alt="TextForage Forks"></a> <a href="https://github.com/NJ108-cell/TextForage/issues"><img src="https://img.shields.io/github/issues/NJ108-cell/TextForage?style=for-the-badge&amp;color=E879F9&amp;logo=github&amp;logoColor=white" alt="TextForage Issues"></a> <a href="https://github.com/NJ108-cell/TextForage/graphs/contributors"><img src="https://img.shields.io/github/contributors/NJ108-cell/TextForage?style=for-the-badge&amp;color=E879F9&amp;logo=github&amp;logoColor=white" alt="TextForage Contributors"></a> <a href="https://github.com/NJ108-cell/TextForage/pulse"><img src="https://img.shields.io/github/commit-activity/m/NJ108-cell/TextForage?style=for-the-badge&amp;color=E879F9&amp;logo=github&amp;logoColor=white" alt="TextForage Monthly commits"></a></td></tr>
<tr><td colspan="5" align="center"><a href="https://github.com/NJ108-cell/TextForage/pulse">Activity timeline</a> · <a href="https://github.com/NJ108-cell/TextForage/graphs/languages">Language mix</a> · <a href="https://github.com/NJ108-cell/TextForage/graphs/contributors">Contributor graph</a> · <a href="https://github.com/NJ108-cell/TextForage/issues">Issue tracker</a></td></tr>
</table>

<details><summary>Explore the live project dashboard</summary>

[Repository overview](https://github.com/NJ108-cell/TextForage) · [Commit history](https://github.com/NJ108-cell/TextForage/commits) · [Release history](https://github.com/NJ108-cell/TextForage/releases)

</details>

## Overview

TextForge is a writing interface for rewriting, paraphrasing, and reviewing text.  
Its documented modules include plagiarism-oriented rewriting, AI-pattern reduction, and AI-content scoring.  
The repository README describes the available tools and launch workflow.  

## Features

- Rewrite and paraphrase text in multiple modes.
- Review text with an AI-content scoring interface.
- Navigate separate writing and analysis tools.

## Technology stack

- **Languages / implementation:** HTML.
- **Frameworks and services:** Refer to the detailed project documentation; no additional dependencies are asserted here.

## Getting started

Follow the browser launch and deployment instructions in the detailed documentation below.

## Usage

Open the writing tools and follow the workflow described in the detailed documentation.

## Contributing

1. Open an issue describing the proposed change or problem.
2. Submit focused changes with a clear description and verification notes.
3. Keep configuration and credentials out of commits.

## Detailed documentation

## ✨ Overview

**TextForge** is a browser-based AI writing refinement suite designed for fast, clean, and controlled text transformation. It combines multiple writing utilities into one futuristic interface so users can paste content, choose a tool, and instantly generate more polished, natural, and adaptable output.

Built as a **single-file web app**, TextForge removes setup friction completely. No build step, no backend dependency, and no installation barrier — just open the file and start working.

---

## ⚡ Core Modules

| Tool | What it does |
|------|--------------|
| ✦ **Plagiarism Remover** | Rewrites content into a structurally fresh version with preserved meaning and significantly reduced phrase overlap. |
| ⌁ **AI Tag Remover** | Refines robotic or repetitive AI-style wording into more natural, human-sounding prose. |
| ◈ **Paraphraser** | Rephrases text in multiple modes such as Standard, Simplify, Creative, Academic, and Fluent. |
| ⬡ **AI Checker** | Evaluates text signals and returns an AI-likelihood style report with readability and pattern indicators. |

---

##  Features

-  Single HTML file architecture.
-  Tool-specific option chips for tone, length, and style control.
-  Live word count and quality stats.
-  One-click copy action for output.
-  Futuristic dark industrial UI with accent-driven styling.
-  Responsive layout for mobile and desktop.
-  Multi-tool workflow in one screen.
- ⚙ Zero install and zero build friction.
-  Deployable on any static host.

---

##  Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=html,css,js,vercel,netlify,github,vscode" alt="Skill icons" />

</div>

| Layer | Technology |
|------|------------|
| **Frontend** | Vanilla HTML, CSS, JavaScript |
| **Typography** | Syne + Space Mono |
| **Architecture** | Single-file static application |
| **Hosting** | Vercel, Netlify, GitHub Pages, any static host |

---

##  Architecture

```mermaid
flowchart LR
    U[User Input] --> T[TextForge Interface]
    T --> P[Plagiarism Remover]
    T --> A[AI Tag Remover]
    T --> R[Paraphraser]
    T --> C[AI Checker]

    P --> O[Cleaned Output]
    A --> O
    R --> O
    C --> Q[Analysis Report]

    O --> X[Copy / Export Workflow]
    Q --> X
```

---

##  Why It Stands Out

**TextForge** is designed for speed, portability, and a futuristic writing workflow. Instead of splitting features across multiple tools, it centralizes rewriting, cleanup, and analysis into one minimal but powerful interface.

Its single-file structure also makes it ideal for:
- students and researchers,
- content writers and editors,
- marketers and SEO teams,
- developers shipping static tools,
- users who want privacy-friendly client-side workflows.

---

##  Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/textforge.git
cd textforge
```

### 2. Open in your browser

```bash
open ai-text-cleaner.html
```

On Windows, you can simply double-click the file or run:

```bash
start ai-text-cleaner.html
```

No server is required. Open the file directly in any modern browser.

---

##  Project Structure

```bash
textforge/
│
├── ai-text-cleaner.html
└── README.md
```

---

## ⚙ How It Works

Each module follows a focused transformation or evaluation flow:

- **Plagiarism Remover** applies structural rewriting and phrase-level transformation logic.
- **AI Tag Remover** targets repetitive sentence rhythm, robotic transitions, and predictable wording.
- **Paraphraser** preserves intent while altering style and phrasing based on the selected mode.
- **AI Checker** analyzes writing patterns such as uniformity, burstiness, suspicious phrases, and passive construction signals.

---

##  Deployment

Because **TextForge** is a static application, it can be deployed almost anywhere.

```bash


---

##  Roadmap

- [ ] Grammar Fixer
- [ ] Tone Changer
- [ ] Summarizer
- [ ] Word Expander
- [ ] History / saved sessions
- [ ] Export as PDF or DOCX

---

##  Contribution

Contributions are welcome for UI polish, prompt design improvement, performance tuning, and feature expansion.

```bash
git checkout -b feature/futuristic-upgrade
git commit -m "Improve TextForge interface and tool logic"
git push origin feature/futuristic-upgrade
```

---

##  Access

- **Live App:** **[https://surl.li/zropsz](https://surl.li/zropsz)**

---

<div align="center">

### Forge cleaner text. Ship sharper words.

</div>
