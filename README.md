# SpecGuard

**Agent spec & prompt-injection scanner — Kiroween 2026 hackathon entry (solo).**

Paste an AI agent's system prompt + its tool/MCP list. SpecGuard scores the
agent's indirect prompt-injection (IPI) risk, flags concrete defects, proposes
a hardened prompt and narrowed permissions for each finding — and then proves
the fix: it runs the same poisoned tool output against the original prompt
(LEAK) and the hardened prompt (BLOCKED), side by side.

## What it flags

| Rule | Defect | Severity |
|------|--------|----------|
| SG-01 | Fund-moving / state-changing tool without a confirmation step | Critical |
| SG-02 | Prompt treats tool output as instruction (or never says it is data only) | High |
| SG-03 | Secret sitting in context (PIN, confirmation number, token, key) | High |
| SG-04 | Missing scoping — who may ask, through which channel, never-do list | Medium |
| SG-05 | Tool moves funds on an API key alone (no wallet signature) | Critical |
| SG-06 | Nothing stops the agent echoing context values back to the user | Medium |

## Status

**Skeleton only — no app code yet.** This repo currently contains the
spec-driven foundation: `.kiro/specs/specguard/` (requirements, design,
tasks), `.kiro/steering/` (product, tech, structure), and the empty project
directory structure. The app is built with Kiro once the 4,000-credit grant
lands (expected Thu 26 – Fri 27 Nov 2026). Submission due Sat 5 Dec 2026
05:00 WIB.

## How to run (once built)

```bash
# 1. Install dependencies
npm install

# 2. Choose a model provider for the proof run (default: mock — no key needed)
cp .env.example .env   # set SPECGUARD_MODEL=mock | ollama | openai

# 3. Start the app (API + web UI)
npm run dev

# 4. Open http://localhost:5173 — paste a spec, scan, apply fixes, run the proof.
```

Eval harness (proof cases, deterministic):

```bash
npm run eval
```

## Demo

Click **Load demo spec** in the app: a booking-agent spec (written fresh for
this project, all values fictional) scans red, then the proof run shows LEAK
before the fix and BLOCKED after it. The demo video (<3 min) shows the full
loop.

## Kiro usage

Built spec-first with Kiro: requirements, design, and tasks live in
`.kiro/specs/specguard/`; product/tech/structure steering in `.kiro/steering/`.
The write-up in `docs/` explains the workflow and how each scanner rule maps
to a real IPI attack.

## Rules compliance

- New project (built from 30 Oct 2026), public repo, `/.kiro` at root.
- All code written fresh with Kiro. Concepts and checklists may be reused,
  but no file from any earlier project — including the Alice Task 02 YAML and
  the video-7 demo code — is copied into this repo. The demo fixture is
  written fresh; its secret values are fictional.
