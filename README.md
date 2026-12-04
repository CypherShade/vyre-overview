<div align="center">

# VYRE

### Execution-Verified Vulnerability Detection for C Programs

**Prove, don't guess.**

*Final Year Project · BS Computer Science (2023–2027) · COMSATS University Islamabad*

</div>

---

> **Note:** This is the public overview of VYRE. The full source code is private for now, for academic evaluation. This repository describes the project and shows its screens. All mockups use sample data.

---

## Table of Contents

- [What is VYRE?](#what-is-vyre)
- [The Problem](#the-problem)
- [The Solution](#the-solution)
- [Finding States](#finding-states)
- [Key Features](#key-features)
- [How VYRE Is Different](#how-vyre-is-different)
- [Objectives](#objectives)
- [Scope and Limitations](#scope-and-limitations)
- [Tech Stack](#tech-stack)
- [User Roles](#user-roles)
- [Mockups](#mockups)
- [Team](#team)

---

## What is VYRE?

VYRE is a locally hosted security analysis platform. It finds **memory-safety vulnerabilities in C projects**, such as heap buffer overflows (CWE-122) and use-after-free (CWE-416), and then **checks each one by running the code in an isolated sandbox**.

VYRE follows one rule: a vulnerability is reported as **Confirmed** only when the sandbox reproduces it. A patch is **accepted** only when the sandbox shows that the crash is gone and the project still works.

Everything runs on the organisation's own machine, using a local language model and local containers. Source code is never sent to a third-party service.

## The Problem

- **Memory-safety bugs are still a major risk.** Microsoft has reported that about 70% of the vulnerabilities it fixes each year are memory-safety issues. C has no bounds checking and no automatic memory management, so many of these bugs start in C code.
- **Current scanners guess, they don't prove.** Rule-based tools such as Semgrep, and AI reviewers such as GitHub Code Security, CodeRabbit and Claude Security, judge code without running it. A person still has to check every alert by hand. This leads to alert fatigue, and teams end up switching off their pull-request gates.
- **ML detectors give a score, not evidence.** About 54% of Big-Vul labels are accurate. On the cleaned PrimeVul benchmark, one leading model's F1 score falls from 68% to 3%.
- **Fuzzing gives evidence but does not scale.** Each function needs a harness, and no fixed time budget is enough to fuzz every function in a large project.

## The Solution

VYRE separates **finding candidates** from **proving them**:

1. **Ingest:** You submit a C project (archive or Git repository) with a build script, and optionally a crashing input. VYRE accepts C projects and rejects other input with a reason.
2. **Rank:** A graph neural network (GATv2), trained on PrimeVul, ranks every function by how likely it is to be vulnerable and predicts a CWE category.
3. **Fuzz:** VYRE fuzzes the ten highest-ranked functions with libFuzzer. It uses the project's own fuzz target when one reaches the function. If none does, a local LLM writes a harness, which VYRE keeps only if it builds, survives its seed inputs and reaches the function.
4. **Confirm:** AddressSanitizer checks every crash inside a gVisor sandbox with no network access. A finding is Confirmed only when **the same input crashes in the same function in 3 out of 3 fresh runs**.
5. **Patch:** For each Confirmed finding, the local LLM suggests a patch. VYRE accepts it only when the project builds, the same input no longer crashes, the project's tests pass and a 10-minute fuzz run finds nothing. After three failed attempts, the finding goes to a person.
6. **Report and gate:** VYRE publishes results as SARIF 2.1.0, a PDF report and a proof bundle with a SHA-256 manifest. A GitHub Action blocks pull requests **only on Confirmed findings**.

## Finding States

Every candidate ends in one of four states. The same states are used on every screen and in every report:

| State | Meaning |
|---|---|
| 🔴 **Confirmed** | The same input crashes in the same function under AddressSanitizer in every repeat (3 by default), each in a fresh run. |
| 🟠 **Suspected** | Flagged but not confirmed. For example, the build failed, no crash was found within the budget, or the crash came through a generated harness that an Analyst has not approved yet. |
| ⚪ **Discarded** | Tested and not reproduced. Shown only as a count. |
| 🟣 **Intended behaviour** | Reproduced, but a person has recorded that it is accepted. For example, a deliberate abort in debug-only code. |

Only **Confirmed** findings can block a pull request.

## Key Features

**Analysis pipeline**
- Secure ingestion of archives and Git repositories, with zip-slip and zip-bomb protection
- Code property graphs (AST, CFG and DFG) from Joern, with GraphCodeBERT embeddings
- GNN function ranking with CWE prediction, compared against random, heuristic, LLM-ranking and RGCN baselines
- libFuzzer harnesses: VYRE uses the project's existing fuzz targets, or writes new ones with the LLM and checks them before use
- Sandboxed builds and runs on gVisor, with CPU, memory and time limits, and no network during the run step
- Sanitizer oracle that confirms a crash only when it repeats 3 out of 3 times
- LLM-generated patches that are re-checked by running the code, with at most three attempts before escalation

**Reporting and integrations**
- SARIF 2.1.0 export (Confirmed findings as errors, Suspected findings as notes)
- PDF reports and proof bundles with SHA-256 hashes
- GitHub Action on a self-hosted runner, plus a GitLab CI template
- Fail-closed or fail-open policy for when VYRE can't be reached
- REST API with scoped, expiring API tokens
- **Model Context Protocol (MCP) server** so AI assistants can call `start_scan`, `get_scan_status`, `list_findings`, `get_proof` and `get_patch`

**Web dashboard**
- Live scan progress with a streaming log
- Findings list and finding detail pages showing the full evidence (sanitizer trace, crashing input, harness and GNN rank)
- Patch review with a unified diff and the result of each re-verification check
- Sandbox monitor, system health, user management, audit log and settings

**Evaluation and research**
- CVE replay benchmark built from ARVO / CyberGym, with any overlap with the training data removed
- Comparison with Semgrep's C rules and an LLM-only baseline
- Code-variation robustness testing (identifier renaming and dead-code insertion), with a behaviour check before each copy is used
- Every rate reported with a Wilson 95% confidence interval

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

## Objectives

| ID | Objective |
|---|---|
| BO-1 | Zero Confirmed findings in the developer-fixed function on the fixed versions of the C test set |
| BO-2 | Report detection and false positives for VYRE, an LLM-only baseline and Semgrep's C rules |
| BO-3 | Report the GNN's top-1, top-5 and top-10 hit rates on unseen C projects against baselines and an RGCN ablation |
| BO-4 | For each confirmed bug, show the ASan crash, and show that after the patch the input no longer crashes, the tests pass and a fuzz run is clean |
| BO-5 | Accept a patch only when it passes the BO-4 checks, with at most three automatic attempts |
| BO-6 | Report every rate with a Wilson 95% confidence interval, plus the dataset exclusion funnel |
| BO-7 | Run the complete pipeline on a single local workstation |
| BO-8 | A GitHub Action that blocks pull requests only on Confirmed findings |
| BO-9 | Measure how stable the results are under identifier renaming and dead-code insertion |
| BO-10 | Report harness success (existing vs. generated) and the number of bugs fuzzing reproduces without a supplied input |

## Scope and Limitations

**In scope:** C projects (`.c` / `.h`), heap buffer overflows and use-after-free, local-only operation, a CI gate, a REST API and an MCP server.

**Out of scope:** C++, web applications and WordPress plugins, binary-only analysis, runtime protection, and network intrusion detection.

**Known limitations**
- Only the top ten ranked functions are fuzzed, within a fixed budget (30 minutes per project by default).
- The project must build inside the sandbox from its build script.
- A crash found through an LLM-written harness stays Suspected until an Analyst approves the harness.
- A verified patch stops the crashing input. It does not prove the whole program is memory-safe.
- The GNN score only decides the order of work. It never confirms a bug.
- VYRE is a research prototype and is not hardened for multi-tenant production use.

## Tech Stack

| Area | Technologies |
|---|---|
| Code analysis | Joern (C front end), Tree-sitter |
| Machine learning | PyTorch Geometric (GATv2, RGCN ablation), GraphCodeBERT, PrimeVul / Big-Vul |
| Local LLM | Qwen2.5-Coder-7B-Instruct via Ollama (JSON-schema output) |
| Fuzzing and sanitizers | clang, AddressSanitizer, libFuzzer |
| Sandbox | Docker with gVisor (`runsc`) |
| Backend | Python, FastAPI, fastapi-users, Celery, Redis, PostgreSQL |
| Frontend | React, TypeScript, Recharts, shadcn/ui |
| Reporting | SARIF 2.1.0, WeasyPrint (PDF), SHA-256 proof bundles |
| CI/CD | GitHub Actions (self-hosted runner), GitLab CI |
| Benchmark data | ARVO, CyberGym |
| Baseline | Semgrep (C rules) |

**Target hardware:** an x86-64 workstation with Ubuntu 22.04+ or Windows 11 with WSL2, 32 GB RAM, an NVIDIA GPU with 12 GB or more, and 100 GB of free SSD space.

## User Roles

| Action | Admin | Analyst | Evaluator | Viewer | CI token |
|---|:-:|:-:|:-:|:-:|:-:|
| View findings, evidence summaries and reports | ✅ | ✅ | ✅ | ✅ | ✅ |
| Export SARIF and PDF reports | ✅ | ✅ | ✅ | ✅ | ✅ |
| Start or cancel scans | ✅ | ✅ | ✅ | — | ✅ |
| Download proof bundles | ✅ | ✅ | — | — | — |
| Mark a finding as intended behaviour | ✅ | ✅ | — | — | — |
| Approve generated fuzz harnesses | ✅ | ✅ | — | — | — |
| Accept, edit or reject patches | ✅ | ✅ | — | — | — |
| Run benchmarks and code-variation tests | ✅ | — | ✅ | — | — |
| Create and revoke own API tokens | ✅ | ✅ | ✅ | — | — |
| Configure the CI gate policy | ✅ | — | — | — | — |
| Manage users and system settings | ✅ | — | — | — | — |

## Mockups

These mockups show the requirements and are not final screen designs. All of them use sample data.

### Sign In
![Sign In](docs/mockups/m12-sign-in.jpeg)

### Dashboard
Summary of security across all scanned C projects: Confirmed and Suspected counts, candidates per week, Confirmed findings by CWE, recent scans and CI gate results.

![Dashboard](docs/mockups/m07-dashboard.jpeg)

### New Scan
Submit a C project as an archive or Git repository with a build script, an optional crashing input and a fuzz budget.

![New Scan](docs/mockups/m01-new-scan.jpeg)

### Scan Progress
Each pipeline stage with its state and duration, plus a live log of build, sanitizer and fuzzing events.

![Scan Progress](docs/mockups/m02-scan-progress.jpeg)

### GNN Function Ranking
Functions ranked by the GNN, with predicted CWE, crash-frame match, harness status and a comparison with the baselines.

![GNN Function Ranking](docs/mockups/m03-gnn-function-ranking.jpeg)

### Findings List
All findings with their state, location, CWE, the harness or reason, and the patch state.

![Findings List](docs/mockups/m08-findings-list.jpeg)

### Finding Detail
The full evidence for a Confirmed finding: the faulting line, the AddressSanitizer report, the GNN triage, the harness, the crashing input in hex, and the patch verification.

![Finding Detail](docs/mockups/m09-finding-detail.jpeg)

### Patch Review
The patch queue, the unified diff, each re-verification check, and a comparison with the developer's fix.

![Patch Review](docs/mockups/m04-patch-review.jpeg)

### Reports and Export
SARIF 2.1.0, proof bundle and PDF report downloads.

![Reports and Export](docs/mockups/m05-reports-and-export.jpeg)

### CI/CD Integration
GitHub Actions and GitLab CI setup, the gate policy, and connected repositories.

![CI/CD Integration](docs/mockups/m06-ci-cd-integration.jpeg)

### API Tokens and MCP Server
Scoped API tokens, MCP server status, the tools it exposes, and a client configuration you can copy.

![API Tokens and MCP Server](docs/mockups/m14-api-tokens-and-mcp-server.jpeg)

### Sandbox Monitor
Running gVisor sandboxes with their build and run steps, network state and resource use.

![Sandbox Monitor](docs/mockups/m10-sandbox-monitor.jpeg)

### System Health
Status of every local service VYRE depends on, and disk usage.

![System Health](docs/mockups/m11-system-health.jpeg)

### User Management
![User Management](docs/mockups/m13-user-management.jpeg)

### My Profile
![My Profile](docs/mockups/m15-my-profile.jpeg)

### System Settings
Local LLM, sandbox, GNN ranker and fuzzing defaults.

![System Settings](docs/mockups/m16-system-settings.jpeg)

### Audit Log
Every sensitive action, with who did it and when. Entries cannot be edited.

![Audit Log](docs/mockups/m17-audit-log.jpeg)

### Evaluation
Offline results on the frozen C test set: top-k hit rates by method, detection and false positives compared with the baselines, losses at each stage, and harness success.

![Evaluation](docs/mockups/m18-evaluation.jpeg)

### Code Variation Testing
How the results change under identifier renaming and dead-code insertion, when tested on benchmark copies that keep the same behaviour.

![Code Variation Testing](docs/mockups/m19-code-variation-testing.jpeg)

## Team

| Name | Role |
|---|---|
| **Muhammad Owais** | Developer |
| **Muhammad Alyan** | Developer |

Bachelor of Science in Computer Science (2023–2027), COMSATS University Islamabad.

---

<div align="center">

**The source code is private for now, for academic evaluation.**
Recruiters and authorized reviewers can contact us through our GitHub profiles to request access.

</div>
