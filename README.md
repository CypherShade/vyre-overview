<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
<div align="center">

[![Status][status-shield]][roadmap-url]
[![Source][source-shield]][contact-url]
[![Language][language-shield]][scope-url]
[![FYP][fyp-shield]][team-url]
[![Stars][stars-shield]][stars-url]

</div>

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/CypherShade/vyre-overview">
    <img src="docs/images/logo.svg" alt="VYRE logo" width="88" height="88">
  </a>

  <h1 align="center">VYRE</h1>

  <p align="center">
    <strong>Execution-Verified Vulnerability Detection for C and C++ Programs</strong>
    <br />
    <em>Prove, don't guess.</em>
    <br />
    <br />
    <a href="#about-the-project"><strong>Explore the project »</strong></a>
    <br />
    <br />
    <a href="#screens">View Screens</a>
    &middot;
    <a href="#how-it-works">How It Works</a>
    &middot;
    <a href="#how-vyre-is-different">Comparison</a>
    &middot;
    <a href="#contact">Request Access</a>
  </p>
</div>

> [!NOTE]
> This is the **public overview** of VYRE, a Final Year Project at COMSATS University Islamabad. The full source code is **private for now, for academic evaluation**. The screenshots here come from the working web dashboard, running on a mock API with sample data.

> [!TIP]
> **Latest update (12 Dec 2026):** the Phase 1 demo was held on 10 December 2026, with the full web dashboard running on a mock API. Since then VYRE supports **C, C++ and mixed C/C++ projects** (it was C only), and the user roles are now **Administrator, Analyst and Security Reader**. The requirements moved to SRS revision 1.1, *VYRE SRS (C and C++)*.

<!-- TABLE OF CONTENTS -->
<details>
  <summary><strong>Table of Contents</strong></summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#the-problem">The Problem</a></li>
        <li><a href="#the-solution">The Solution</a></li>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li><a href="#how-it-works">How It Works</a></li>
    <li><a href="#finding-states">Finding States</a></li>
    <li><a href="#key-features">Key Features</a></li>
    <li><a href="#screens">Screens</a></li>
    <li><a href="#how-vyre-is-different">How VYRE Is Different</a></li>
    <li><a href="#objectives">Objectives</a></li>
    <li><a href="#scope-and-limitations">Scope and Limitations</a></li>
    <li><a href="#user-roles">User Roles</a></li>
    <li><a href="#system-requirements">System Requirements</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#team">Team</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

[![VYRE Dashboard][product-screenshot]](#screens)

VYRE is a locally hosted security analysis platform. It finds **memory-safety vulnerabilities in C and C++ projects**, such as heap buffer overflows (CWE-122) and use-after-free (CWE-416), and then **checks each one by running the code in an isolated sandbox**.

VYRE follows one rule:

* A vulnerability is reported as **Confirmed** only when the sandbox reproduces it.
* A patch is **accepted** only when the sandbox shows that the crash is gone and the project still works.
* Everything runs **on the organisation's own machine**, with a local language model and local containers. Source code is never sent to a third-party service.

### The Problem

* **Memory-safety bugs are still a major risk.** Microsoft has reported that about 70% of the vulnerabilities it fixes each year are memory-safety issues. C and C++ have no bounds checking and no automatic memory management, so many of these bugs start in C and C++ code.
* **Current scanners guess, they don't prove.** Rule-based tools and AI reviewers judge code without running it. A person still has to check every alert by hand. This leads to alert fatigue, and teams end up switching off their pull-request gates.
* **ML detectors give a score, not evidence.** About 54% of Big-Vul labels are accurate. On the cleaned PrimeVul benchmark, one leading model's F1 score falls from 68% to 3%.
* **Fuzzing gives evidence but does not scale.** Each function needs a harness, and no fixed time budget is enough to fuzz every function in a large project.

### The Solution

VYRE separates **finding candidates** from **proving them**. A graph neural network decides *which* functions to test first, fuzzing with AddressSanitizer decides *whether* a bug is real, and every patch has to pass the same execution checks before it is accepted.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

[![Python][Python-badge]][Python-url]
[![FastAPI][FastAPI-badge]][FastAPI-url]
[![PyTorch][PyTorch-badge]][PyTorch-url]
[![React][React-badge]][React-url]
[![TypeScript][TypeScript-badge]][TypeScript-url]
[![PostgreSQL][PostgreSQL-badge]][PostgreSQL-url]
[![Redis][Redis-badge]][Redis-url]
[![Celery][Celery-badge]][Celery-url]
[![Docker][Docker-badge]][Docker-url]
[![LLVM][LLVM-badge]][LLVM-url]
[![Ollama][Ollama-badge]][Ollama-url]
[![GitHub Actions][GHA-badge]][GHA-url]

| Area | Technologies |
|---|---|
| Code analysis | Joern (C/C++ front end), Tree-sitter |
| Machine learning | PyTorch Geometric (GATv2, RGCN ablation), GraphCodeBERT, PrimeVul / Big-Vul |
| Local LLM | Qwen2.5-Coder-7B-Instruct via Ollama (JSON-schema output) |
| Fuzzing and sanitizers | clang, clang++, AddressSanitizer, libFuzzer |
| Sandbox | Docker with gVisor (`runsc`) |
| Backend | Python, FastAPI, fastapi-users, Celery, Redis, PostgreSQL |
| Frontend | React, TypeScript, Vite, Tailwind CSS, shadcn/ui, Recharts, TanStack Query, three.js (Live view) |
| Reporting | SARIF 2.1.0, WeasyPrint (PDF), SHA-256 proof bundles |
| CI/CD | GitHub Actions (self-hosted runner), GitLab CI |
| Benchmark data | ARVO, CyberGym |
| Baseline | Semgrep (C and C++ rules) |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- HOW IT WORKS -->
## How It Works

1. **Ingest:** You submit a C, C++ or mixed C/C++ project (archive or Git repository) with a build script, and optionally a crashing input. VYRE detects the language and rejects a project with no C or C++ source, with a reason.
2. **Rank:** A graph neural network (GATv2), trained on PrimeVul, ranks every function by how likely it is to be vulnerable and predicts a CWE category.
3. **Fuzz:** VYRE fuzzes the ten highest-ranked functions with libFuzzer. It uses the project's own fuzz target when one reaches the function. If none does, a local LLM writes a harness, which VYRE keeps only if it builds, survives its seed inputs and reaches the function.
4. **Confirm:** AddressSanitizer checks every crash inside a gVisor sandbox with no network access. A finding is Confirmed only when **the same input crashes in the same function in 3 out of 3 fresh runs**.
5. **Patch:** For each Confirmed finding, the local LLM suggests a patch. VYRE accepts it only when the project builds, the same input no longer crashes, the project's tests pass and a 10-minute fuzz run finds nothing. After three failed attempts, the finding goes to a person.
6. **Report and gate:** VYRE publishes results as SARIF 2.1.0, a PDF report and a proof bundle with a SHA-256 manifest. A GitHub Action blocks pull requests **only on Confirmed findings**.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- FINDING STATES -->
## Finding States

Every candidate ends in one of four states. The same states are used on every screen and in every report.

| State | Meaning |
|---|---|
| 🔴 **Confirmed** | The same input crashes in the same function under AddressSanitizer in every repeat (3 by default), each in a fresh run. |
| 🟠 **Suspected** | Flagged but not confirmed. For example, the build failed, no crash was found within the budget, or the crash came through a generated harness that an Analyst has not approved yet. |
| ⚪ **Discarded** | Tested and not reproduced. Shown only as a count. |
| 🟣 **Intended behaviour** | Reproduced, but a person has recorded that it is accepted. For example, a deliberate abort in debug-only code. |

> [!IMPORTANT]
> Only **Confirmed** findings can block a pull request.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- KEY FEATURES -->
## Key Features

<table>
<tr>
<td width="50%" valign="top">

**🔬 Analysis pipeline**
* Secure ingestion of archives and Git repositories, with zip-slip and zip-bomb protection
* Code property graphs (AST, CFG and DFG) from Joern, with GraphCodeBERT embeddings
* GNN function ranking with CWE prediction
* libFuzzer harnesses: existing fuzz targets, or LLM-written ones checked before use
* gVisor sandboxes with CPU, memory and time limits, and no network during the run step
* Sanitizer oracle that confirms a crash only when it repeats 3 out of 3 times
* LLM-generated patches re-checked by running the code

</td>
<td width="50%" valign="top">

**🔗 Reporting and integrations**
* SARIF 2.1.0 export (Confirmed as errors, Suspected as notes)
* PDF reports and proof bundles with SHA-256 hashes
* GitHub Action on a self-hosted runner, plus a GitLab CI template
* Fail-closed or fail-open policy for when VYRE can't be reached
* REST API with scoped, expiring API tokens
* **MCP server** so AI assistants can call `start_scan`, `get_scan_status`, `list_findings`, `get_proof` and `get_patch`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🖥️ Web dashboard**
* Live scan progress as a pipeline timeline, with a streaming log
* **Live view:** an opt-in 3D board of the pipeline that shows every running scan, for a wall display
* Finding detail with the full evidence: sanitizer trace, crashing input, harness and GNN rank
* Patch review with a unified diff and each re-verification check
* **System map:** VYRE's services laid out by dependency, showing what a failing service affects
* Sandbox monitor, system health, user management, audit log and settings
* Dark and light themes

</td>
<td width="50%" valign="top">

**📊 Evaluation and research**
* CVE replay benchmark from ARVO / CyberGym, with any training-data overlap removed
* Comparison with Semgrep's C and C++ rules and an LLM-only baseline
* Code-variation robustness testing (identifier renaming and dead-code insertion)
* Every rate reported with a Wilson 95% confidence interval

</td>
</tr>
</table>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- SCREENS -->
## Screens

These screenshots come from the working VYRE web dashboard (Phase 1, December 2026). It runs on a mock API with sample data, so the scans are simulated replays and ranking scores are placeholders until the backend, sandbox and ML phases are connected. The dark theme is the default; a light theme is one click away. Click a section to expand it.

<table>
<tr>
<td width="50%"><img src="docs/screens/s09-finding-detail.jpeg" alt="Finding Detail"><p align="center"><sub><b>Finding Detail:</b> the full evidence for a Confirmed finding</sub></p></td>
<td width="50%"><img src="docs/screens/s02-scan-progress.jpeg" alt="Scan Progress"><p align="center"><sub><b>Scan Progress:</b> the pipeline as a live timeline</sub></p></td>
</tr>
<tr>
<td width="50%"><img src="docs/screens/s20-live-view.jpeg" alt="Live view"><p align="center"><sub><b>Live view:</b> every running scan on a 3D board of the pipeline</sub></p></td>
<td width="50%"><img src="docs/screens/s21-system-map.jpeg" alt="System map"><p align="center"><sub><b>System map:</b> services by dependency, and what a problem affects</sub></p></td>
</tr>
</table>

<details>
<summary><strong>🔍 Scanning: New Scan, Scan Progress, Scans, Live view, GNN Function Ranking</strong></summary>

#### New Scan
Submit a C, C++ or mixed C/C++ project as an archive or Git repository. VYRE checks the archive, detects the language and build script, and lets you choose the vulnerability classes, a crashing input and a fuzz budget.

![New Scan](docs/screens/s01-new-scan.jpeg)

#### Scan Progress
Each pipeline stage on a timeline, with a playhead while the scan runs, input replays and the Confirmed crash marked. A Stages tab and a live log sit underneath.

![Scan Progress](docs/screens/s02-scan-progress.jpeg)

#### Scans
Every scan with its state, current stage and results.

![Scans](docs/screens/s23-scans.jpeg)

#### Live view
An opt-in 3D board of VYRE's stages with one token per running scan. A token moves only when its scan reaches the next stage, and a red pulse appears only when a crash is confirmed 3 of 3. A text list and an event log carry the same information for screen readers.

![Live view](docs/screens/s20-live-view.jpeg)

#### GNN Function Ranking
Functions ranked by likelihood of being vulnerable, with the predicted CWE, a CPG graph view and a comparison with the baselines. Scores are clearly labelled as placeholders until the GATv2 ranker is trained.

![GNN Function Ranking](docs/screens/s03-gnn-function-ranking.jpeg)

</details>

<details>
<summary><strong>🐞 Findings and Patches: Dashboard, Findings List, Finding Detail, Patch Review</strong></summary>

#### Dashboard
A summary across all scanned C and C++ projects: Confirmed and Suspected counts, candidates per week, Confirmed findings by class, recent scans and CI gate results.

![Dashboard](docs/screens/s07-dashboard.jpeg)

#### Findings List
All findings with their state, CWE, harness or reason, project and scan. Filters are kept in the URL, and the filtered list exports as SARIF.

![Findings List](docs/screens/s08-findings-list.jpeg)

#### Finding Detail
The crashing input in hex, the AddressSanitizer report, the faulting line, the GNN triage, the harness and the patch state.

![Finding Detail](docs/screens/s09-finding-detail.jpeg)

#### Patch Review
The patch queue, the unified diff, each re-verification check with expected and observed values, and a comparison with the developer's fix.

![Patch Review](docs/screens/s04-patch-review.jpeg)

</details>

<details>
<summary><strong>🔗 Reports and Integrations: Reports, CI/CD, API Tokens and MCP Server</strong></summary>

#### Reports and Export
SARIF 2.1.0, proof bundles with a SHA-256 manifest, and PDF reports.

![Reports and Export](docs/screens/s05-reports-and-export.jpeg)

#### CI/CD Integration
GitHub Actions and GitLab CI setup, the gate policy, and connected repositories.

![CI/CD Integration](docs/screens/s06-ci-cd-integration.jpeg)

#### API Tokens and MCP Server
Scoped, expiring API tokens, MCP server status, the tools it exposes, and a client configuration you can copy.

![API Tokens and MCP Server](docs/screens/s14-api-tokens-and-mcp-server.jpeg)

</details>

<details>
<summary><strong>📊 Benchmark: Evaluation, Dataset Builder, Code Variation Testing</strong></summary>

#### Evaluation
Top-k hit rates by method, detection and false positives against the baselines, losses at each stage and harness success, each rate with a Wilson 95% interval.

![Evaluation](docs/screens/s18-evaluation.jpeg)

#### Dataset Builder
The exclusion funnel from ARVO and CyberGym candidates to the frozen C and C++ test set, with training-data overlap removed.

![Dataset Builder](docs/screens/s22-dataset-builder.jpeg)

#### Code Variation Testing
How the results change under identifier renaming and dead-code insertion, on benchmark copies that keep the same behaviour.

![Code Variation Testing](docs/screens/s19-code-variation-testing.jpeg)

</details>

<details>
<summary><strong>⚙️ Administration: Sign In, Users, Profile, Settings, Sandbox Monitor, System Health, System Map, Audit Log</strong></summary>

#### Sign In
![Sign In](docs/screens/s12-sign-in.jpeg)

#### User Management
![User Management](docs/screens/s13-user-management.jpeg)

#### My Profile
![My Profile](docs/screens/s15-my-profile.jpeg)

#### System Settings
Local LLM, sandbox, GNN ranker and fuzzing defaults.

![System Settings](docs/screens/s16-system-settings.jpeg)

#### Sandbox Monitor
Running gVisor sandboxes with their build and run steps, network state and resource use.

![Sandbox Monitor](docs/screens/s10-sandbox-monitor.jpeg)

#### System Health
The status of every local service VYRE depends on, and disk usage.

![System Health](docs/screens/s11-system-health.jpeg)

#### System Map
The same services laid out by dependency. Select a service to see what stops if it goes down and what it needs.

![System Map](docs/screens/s21-system-map.jpeg)

#### Audit Log
Every sensitive action, with who did it and when. Entries cannot be edited.

![Audit Log](docs/screens/s17-audit-log.jpeg)

</details>

<details>
<summary><strong>🌗 Light theme</strong></summary>

![Dashboard, light theme](docs/screens/s07-dashboard-light.jpeg)

![Finding Detail, light theme](docs/screens/s09-finding-detail-light.jpeg)

</details>

The original requirement mockups from the SRS are kept in [`docs/mockups`](docs/mockups).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- COMPARISON -->
## How VYRE Is Different

| Tool | Weakness | How VYRE handles it |
|---|---|---|
| **Semgrep** | Pattern rules can't tell whether a flagged access really overflows. Findings are never run. | Treats static and model results as candidates, and confirms each one by crashing it under AddressSanitizer. |
| **GitHub Code Security + Copilot Autofix** | Static analysis only. Autofixes are checked by a static re-scan. Runs in the vendor's cloud. | Accepts a patch only when the input stops crashing, the tests pass and a fuzz run is clean, all on local hardware. |
| **Claude Security** | A model challenges its own findings, but nothing is run. Runs in the vendor's cloud. | Replaces model self-review with evidence from running the code: the crashing input and the sanitizer trace. |
| **CodeRabbit** | LLM review of pull requests. Security issues are not reproduced. | Blocks a pull request only on Confirmed findings and attaches the proof. |
| **OpenAI Codex Security** | General cloud service. Source code leaves the organisation. | Runs locally, with a learned ranking that decides which functions to test within a fixed budget. |
| **OSS-Fuzz-gen** | Doesn't rank functions by learned likelihood of being vulnerable, and doesn't generate or verify patches. | Ranks functions with a GNN, checks every generated harness, and verifies patches by running them. |

As far as we know, no open, locally run tool combines all four: learned function ranking, LLM-written harnesses checked before use, AddressSanitizer confirmation, and patches verified by running the code.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- OBJECTIVES -->
## Objectives

| ID | Objective |
|---|---|
| BO-1 | Zero Confirmed findings in the developer-fixed function on the fixed versions of the C and C++ test set |
| BO-2 | Report detection and false positives for VYRE, an LLM-only baseline and Semgrep's C and C++ rules |
| BO-3 | Report the GNN's top-1, top-5 and top-10 hit rates on unseen C and C++ projects against baselines and an RGCN ablation |
| BO-4 | For each confirmed bug, show the ASan crash, and show that after the patch the input no longer crashes, the tests pass and a fuzz run is clean |
| BO-5 | Accept a patch only when it passes the BO-4 checks, with at most three automatic attempts |
| BO-6 | Report every rate with a Wilson 95% confidence interval, plus the dataset exclusion funnel |
| BO-7 | Run the complete pipeline on a single local workstation |
| BO-8 | A GitHub Action that blocks pull requests only on Confirmed findings |
| BO-9 | Measure how stable the results are under identifier renaming and dead-code insertion |
| BO-10 | Report harness success (existing vs. generated) and the number of bugs fuzzing reproduces without a supplied input |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- SCOPE -->
## Scope and Limitations

**In scope:** C, C++ and mixed C/C++ projects (`.c`, `.cpp`, `.cc`, `.cxx`, `.c++`, and headers `.h`, `.hpp`, `.hh`, `.hxx`), heap buffer overflows and use-after-free, local-only operation, a CI gate, a REST API and an MCP server.

**Out of scope:** Other languages, web applications and WordPress plugins, binary-only analysis, runtime protection, and network intrusion detection.

**Known limitations**
* Only the top ten ranked functions are fuzzed, within a fixed budget (30 minutes per project by default).
* The project must build inside the sandbox from its build script.
* A crash found through an LLM-written harness stays Suspected until an Analyst approves the harness.
* A verified patch stops the crashing input. It does not prove the whole program is memory-safe.
* The GNN score only decides the order of work. It never confirms a bug.
* VYRE is a research prototype and is not hardened for multi-tenant production use.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- USER ROLES -->
## User Roles

VYRE has three roles: **Administrator**, **Analyst** and **Security Reader**. CI tokens are used by the pipeline gate. The Evaluator role was merged into Analyst, and the Viewer role was renamed Security Reader (SRS revision 1.1).

| Action | Admin | Analyst | Security Reader | CI token |
|---|:-:|:-:|:-:|:-:|
| View findings, evidence summaries and reports | ✅ | ✅ | ✅ | ✅ |
| Export SARIF and PDF reports | ✅ | ✅ | ✅ | ✅ |
| Start or cancel scans | ✅ | ✅ | — | ✅ |
| Download proof bundles and crashing inputs | ✅ | ✅ | — | — |
| Mark a finding as intended behaviour | ✅ | ✅ | — | — |
| Approve generated fuzz harnesses | ✅ | ✅ | — | — |
| Accept, edit or reject patches | ✅ | ✅ | — | — |
| Run benchmarks, code-variation tests and the dataset builder | ✅ | ✅ | — | — |
| Create and revoke own API tokens | ✅ | ✅ | — | — |
| Configure the CI gate policy | ✅ | — | — | — |
| Manage users and system settings | ✅ | — | — | — |

Only the user who started a scan, or an Administrator, can cancel it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- SYSTEM REQUIREMENTS -->
## System Requirements

VYRE is designed to run on a single analysis workstation:

* **OS:** Ubuntu 22.04 LTS or later, or Windows 11 with WSL2
* **Containers:** Docker Engine 24+ with the gVisor runtime
* **GPU:** NVIDIA GPU with at least 12 GB of memory (for the local LLM)
* **Memory:** 32 GB RAM
* **Storage:** 100 GB of free SSD space
* **Browser:** the two latest versions of Chrome, Edge or Firefox

Installation instructions will be added here when the source code is released.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ROADMAP -->
## Roadmap

- [x] Software Requirements Specification (SRS)
- [x] Requirement mockups (19 screens)
- [ ] Ingestion and router
- [ ] C triage and fuzzing (GNN ranker, harness generation, libFuzzer)
- [ ] Sandbox verification (gVisor + AddressSanitizer oracle)
- [ ] Patch generation and re-verification
- [ ] Reporting and CI gate (SARIF, PDF, proof bundle, GitHub Action)
- [x] Web dashboard prototype on a mock API: all 19 mockup screens, plus the Live view, System map and dark/light themes (Phase 1 demo, 10 Dec 2026)
- [x] C++ and mixed C/C++ projects and three user roles, in the requirements and the dashboard (SRS revision 1.1)
- [ ] FastAPI backend behind the dashboard
- [ ] Access control, REST API and MCP server
- [ ] CVE replay benchmark
- [ ] Code-variation robustness testing
- [ ] Public source release after evaluation

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- LICENSE -->
## License

The source code is not released yet, and no license is granted for now. All rights reserved. We plan to add an open-source license (such as MIT or Apache-2.0) when the code is released after evaluation.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- TEAM -->
## Team

| Name | Role |
|---|---|
| **Muhammad Owais** | Developer |
| **Muhammad Alyan** | Developer |

Bachelor of Science in Computer Science (2023–2027), COMSATS University Islamabad.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

The source code is private for now. Recruiters and authorized reviewers can request access through GitHub.

* GitHub: [@CypherShade](https://github.com/CypherShade)
* Project link: [https://github.com/CypherShade/vyre-overview](https://github.com/CypherShade/vyre-overview)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [Joern](https://joern.io): code property graphs
* [libFuzzer](https://llvm.org/docs/LibFuzzer.html) and [AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html)
* [gVisor](https://gvisor.dev): container sandboxing
* [PrimeVul](https://github.com/DLVulDet/PrimeVul): vulnerability dataset
* [ARVO](https://github.com/n132/ARVO-Meta) and [CyberGym](https://github.com/sunblaze-ucb/cybergym): reproducible C bugs
* [OSS-Fuzz-gen](https://github.com/google/oss-fuzz-gen): LLM-generated fuzz harnesses
* [Model Context Protocol](https://modelcontextprotocol.io)
* [SARIF 2.1.0](https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html)
* [Best-README-Template](https://github.com/othneildrew/Best-README-Template)
* [Shields.io](https://shields.io)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[status-shield]: https://img.shields.io/badge/status-phase%201%20demo%20done-orange?style=for-the-badge
[source-shield]: https://img.shields.io/badge/source-private-555?style=for-the-badge&logo=github
[language-shield]: https://img.shields.io/badge/target-C%20%26%20C%2B%2B-A8B9CC?style=for-the-badge&logo=cplusplus&logoColor=white
[fyp-shield]: https://img.shields.io/badge/FYP-2023--2027-1f6feb?style=for-the-badge
[stars-shield]: https://img.shields.io/github/stars/CypherShade/vyre-overview.svg?style=for-the-badge
[stars-url]: https://github.com/CypherShade/vyre-overview/stargazers
[roadmap-url]: #roadmap
[contact-url]: #contact
[scope-url]: #scope-and-limitations
[team-url]: #team
[product-screenshot]: docs/screens/s07-dashboard.jpeg
[Python-badge]: https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white
[Python-url]: https://www.python.org/
[FastAPI-badge]: https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white
[FastAPI-url]: https://fastapi.tiangolo.com/
[PyTorch-badge]: https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white
[PyTorch-url]: https://pytorch.org/
[React-badge]: https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB
[React-url]: https://react.dev/
[TypeScript-badge]: https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white
[TypeScript-url]: https://www.typescriptlang.org/
[PostgreSQL-badge]: https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white
[PostgreSQL-url]: https://www.postgresql.org/
[Redis-badge]: https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white
[Redis-url]: https://redis.io/
[Celery-badge]: https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white
[Celery-url]: https://docs.celeryq.dev/
[Docker-badge]: https://img.shields.io/badge/Docker%20%2B%20gVisor-2496ED?style=for-the-badge&logo=docker&logoColor=white
[Docker-url]: https://gvisor.dev/
[LLVM-badge]: https://img.shields.io/badge/clang%20%7C%20ASan%20%7C%20libFuzzer-262D3A?style=for-the-badge&logo=llvm&logoColor=white
[LLVM-url]: https://llvm.org/docs/LibFuzzer.html
[Ollama-badge]: https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white
[Ollama-url]: https://ollama.com/
[GHA-badge]: https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white
[GHA-url]: https://docs.github.com/actions
