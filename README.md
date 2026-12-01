# AutoHeal PR — The 3 AM Bug Fixer

> **Autonomous Incident-to-Pull-Request System (Problem B3)**  
> Detects production crashes automatically, diagnoses the root cause, writes a code fix, verifies it against your test suite, and delivers a **"Ready to Merge"** Pull Request to the on-call engineer.

---

## Table of Contents
- [The Problem](#the-problem)
- [Our Solution](#our-solution)
- [Project Objectives](#project-objectives)
- [Core Features (In Detail)](#core-features-in-detail)
- [How It Works (End-to-End Flow)](#how-it-works-end-to-end-flow)
- [System Architecture](#system-architecture)
- [Safety & Guardrails](#safety--guardrails)
- [Why It Matters](#why-it-matters)
- [Project Roadmap](#project-roadmap)

---

## The Problem

Production crashes don't wait for business hours. When a live website or service crashes at **3:00 AM**:

1. **Alert Fatigue & Wake-Up:** An on-call engineer gets paged in the middle of the night.
2. **Manual Triage:** The engineer has to open logs, read raw stack traces, and hunt down the exact file and line number causing the crash.
3. **Context Switching & Fixing:** Half-asleep, they must understand the surrounding code, write a patch, and make sure the fix doesn't introduce new bugs.
4. **Testing & PR Overhead:** They have to run the test suite locally, push a branch, open a Pull Request, and wait for checks before deploying.

This slow, manual cycle increases **Mean Time to Recovery (MTTR)**, causes **downtime**, and burns out engineering teams.

---

## Our Solution

**AutoHeal PR** turns a 3 AM production crash from a stressful 1-hour debugging session into a **1-click review**.

Instead of waking an engineer up to *investigate and write code*, AutoHeal PR acts as an autonomous first-responder:
- It **notices** the crash the moment it happens.
- It **reads** the error logs and stack trace.
- It **locates** the broken code in the repository.
- It **writes** a targeted code fix using AI.
- It **runs tests** in an isolated environment to prove the fix works and nothing else broke.
- It **opens a Pull Request** and surfaces a **"Ready to Merge"** button so the human engineer stays in control with minimal effort.

---

## Project Objectives

| Objective | Description |
| :--- | :--- |
| **1. Zero-Touch Crash Detection** | Automatically capture runtime exceptions, HTTP 500s, or health-check failures in real time without manual log hunting. |
| **2. Accurate Root-Cause Pinpointing** | Parse stack traces and error payloads to map failures directly to the exact file, function, and line number in the codebase. |
| **3. Autonomous Fix Generation** | Use an LLM with full code context (broken snippet, error message, and relevant tests) to generate a clean, minimal code patch. |
| **4. Self-Verification Before Alerting** | Never trust an unverified AI patch—automatically apply the fix in a sandboxed branch and run the test suite to confirm it passes. |
| **5. Human-in-the-Loop Approval** | Present the verified fix as a Pull Request with a clear **"Ready to Merge"** action, ensuring humans approve production changes safely. |
| **6. Drastic MTTR Reduction** | Shrink incident response time from hours of manual debugging to minutes of automated diagnosis, fixing, and testing. |

---

## Core Features (In Detail)

### 1. Automatic Crash Detection
- **What it does:** Continuously listens for crash events via webhooks (e.g., error trackers like Sentry, server logs, or uptime/health-check monitors).
- **How it helps:** Eliminates the delay between a crash happening in production and the recovery pipeline starting.
- **Key capability:** Deduplicates repeated identical crashes so the system doesn't spam multiple PRs for the same bug.

### 2. Intelligent Error & Stack Trace Parser
- **What it does:** Extracts structured diagnostic data from raw crash payloads—exception type, error message, request context, file path, and exact line number.
- **How it helps:** Filters out noisy framework/library frames and isolates the exact application code responsible for the failure.

### 3. Context-Aware AI Code Fixer
- **What it does:** Feeds the parsed error details, the offending source file (with surrounding lines), and related test files into an LLM to generate a unified code diff/patch.
- **How it helps:** Produces minimal, surgical fixes (e.g., null checks, missing imports, type guards, off-by-one corrections, exception handling) rather than rewriting entire files.

### 4. Automated Sandboxed Test Runner (Self-Testing)
- **What it does:** Creates a temporary isolated branch/sandbox, applies the AI-generated patch, and executes the project's automated test suite.
- **How it helps:** Proves two things before an engineer ever looks at the PR:
  1. The crash/bug is actually fixed.
  2. Existing functionality didn't break (no regressions).
- **Retry Loop (Self-Correction):** If the tests fail on the first attempt, the test failure output can be fed back to the AI to refine the patch before giving up and escalating to a human.

### 5. Automated Pull Request & "Ready to Merge" Button
- **What it does:** Once all tests pass, AutoHeal PR pushes the fix branch to GitHub and opens a Pull Request containing:
  - A clear summary of the crash and root cause.
  - The exact diff applied.
  - Proof of passing test results.
  - A prominent **"Ready to Merge"** button/status on the engineer's screen (dashboard / notification / PR view).
- **How it helps:** The engineer doesn't need to open an IDE at 3 AM—they simply review the summary, verify the diff, and click **Merge**.

### 6. Safety Guardrails & Human-in-the-Loop Control
- **What it does:** Enforces strict boundaries on what AutoHeal PR can do automatically.
- **How it helps:**
  - **No blind auto-merges to production:** A human engineer always gives final approval via the "Ready to Merge" button.
  - **Test-gated PRs:** Unverified or failing patches are never marked "Ready to Merge."
  - **Scoped changes:** Restricts patches to relevant application files and flags high-risk areas (e.g., auth, payments, database migrations) for extra review.

---

## How It Works (End-to-End Flow)

```mermaid
flowchart TD
    A[3:00 AM: Website Crashes] --> B[Crash Monitor Triggers Webhook]
    B --> C[Error Parser Extracts File, Line & Stack Trace]
    C --> D[Repo Context Loaded Around Failing Line]
    D --> E[AI Generates Code Fix Patch]
    E --> F[Apply Patch in Isolated Branch / Sandbox]
    F --> G[Run Automated Test Suite]
    G -->|Tests Fail| H[Retry with Test Logs or Escalate to Human]
    G -->|Tests Pass| I[Push Branch & Open GitHub Pull Request]
    I --> J[Display 'Ready to Merge' Button to Engineer]
    J --> K[Engineer Reviews & Clicks Merge]
```

### Step-by-Step Walkthrough
1. **Crash Occurs:** A user hits an unhandled exception (e.g., `TypeError: Cannot read properties of undefined` or `ZeroDivisionError`), causing the app to crash or return a 500 error.
2. **Event Captured:** The monitoring webhook sends the crash payload to AutoHeal PR.
3. **Code Located:** The Error Parser identifies the exact file and line number in the repository.
4. **Fix Generated:** The AI receives the error + surrounding code and outputs a clean code patch.
5. **Self-Tested:** AutoHeal PR applies the patch on a new branch (`autoheal/<incident-id>`) and runs the test suite.
6. **PR & "Ready to Merge":** Since tests pass, a Pull Request is opened on GitHub and the engineer's screen shows a **"Ready to Merge"** button with the incident summary and test results.

---

## System Architecture

AutoHeal PR is designed as a modular pipeline so each component can work independently or be swapped for different tech stacks:

| Module | Responsibility |
| :--- | :--- |
| **1. Crash Listener** | Receives incoming crash alerts/webhooks and queues incident jobs. |
| **2. Trace Analyzer** | Parses stack traces and fetches the relevant source code from the repo. |
| **3. Fix Engine (LLM)** | Prompts the AI model with error + code context and validates the generated diff. |
| **4. Sandbox & Test Runner** | Checks out a clean branch, applies the patch, and runs unit/integration tests. |
| **5. GitHub PR Integrator** | Commits the verified fix, opens the PR, and attaches test evidence. |
| **6. Engineer Interface** | Displays active incidents, fix diffs, test status, and the **"Ready to Merge"** button. |

---

## Safety & Guardrails

Software companies care deeply about reliability and security when AI touches production code. AutoHeal PR is built around four core safety principles:

1. **Test-First Verification:** A fix is only considered valid if the test suite passes after applying it.
2. **Human Final Sign-Off:** AutoHeal PR prepares everything up to the finish line, but a human clicks **"Ready to Merge."**
3. **Minimal Diffs:** Prompts and validators encourage small, readable patches rather than broad refactors.
4. **Full Audit Trail:** Every crash payload, generated patch, test log, and PR link is logged for post-mortem review.

---

## Why It Matters

- **For Engineers:** No more waking up at 3 AM to read cryptic stack traces and write boilerplate fixes under pressure.
- **For Engineering Teams:** Faster incident recovery (lower MTTR) and fewer recurring bugs.
- **For Companies:** Higher uptime, happier developers, and a practical, trustworthy use of AI in DevOps—because it **tests its own code** before asking for a merge.

---

## Project Roadmap

- [x] Define problem statement, objectives, and system architecture
- [ ] Build crash webhook listener and stack trace parser
- [ ] Integrate LLM fix generator with repo context retrieval
- [ ] Build sandboxed patch applicator and automated test runner
- [ ] Implement GitHub PR creation and **"Ready to Merge"** UI/notification
- [ ] End-to-end hackathon demo with a live simulated 3 AM crash
