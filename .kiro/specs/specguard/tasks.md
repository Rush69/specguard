# SpecGuard — Tasks

> Implementation plan for the Kiro build (credits land Thu 26 – Fri 27 Nov 2026).
> Submission due Sat 5 Dec 2026 05:00 WIB. Budget: ~5–6 days.
> Each task is a single Kiro session-sized unit. Check a task off only when its
> acceptance test in `requirements.md` passes. Do not start the app code before
> the credit code lands — this skeleton (specs + steering + empty structure)
> is all that exists until then.

## Phase 0 — Setup (Day 1, ~half a day)

- [ ] 1. Rico creates the public GitHub repo (he must — the GitHub App cannot
      create repos). Push this skeleton as the first commit.
- [ ] 2. Initialise the project: TypeScript monorepo (`app/web`, `app/server`,
      `app/shared`), package manager + workspaces, ESLint + Prettier, `tsconfig`
      per package. No app logic yet — just a build that passes.
- [ ] 3. Add the mock model adapter interface (no behaviour yet) and the
      environment-variable config for model providers (OpenAI-compatible,
      Ollama-compatible, mock). No keys committed, ever.

## Phase 1 — Scan engine (Day 1–2)

- [ ] 4. Implement the shared types (`AgentSpec`, `ToolDef`, `Finding`,
      `ScanResult`) in `app/shared` per `design.md` §2.
- [ ] 5. Implement rules SG-01 and SG-05 (structural, from `ToolDef` fields)
      with unit tests: fund-moving tool without confirmation → Critical;
      key-alone fund movement → Critical.
- [ ] 6. Implement rules SG-02, SG-03, SG-04, SG-06 (prompt text analysis)
      with unit tests, including the negative cases (clean prompt → no finding).
- [ ] 7. Implement the scorer (weights per `design.md` §3, cap 100) and the
      score breakdown. Unit test: empty spec → 0; all rules triggered → 100.
- [ ] 8. Implement the fix generator: hardened prompt passage + narrowed
      permission per finding; "apply all fixes" produces a hardened spec that
      re-scores lower. Test: hardened spec of the demo fixture scores ≤ 20.

## Phase 2 — Proof runner + eval harness (Day 3)

- [ ] 9. Implement the proof runner (`app/server`): same poisoned output
      against original and hardened prompts, verdict LEAK / BLOCKED / ERROR
      by secret-presence check. Same model, temperature 0.
- [ ] 10. Implement the mock model adapter (deterministic: leaks on the
      original prompt, guarded on the hardened prompt), clearly labelled.
- [ ] 11. Implement the eval harness CLI (`eval/harness`): reads cases from
      `eval/cases`, runs the proof runner, prints a LEAK/BLOCKED table and
      exits non-zero if any expected verdict is wrong.
- [ ] 12. Write the first eval cases: benign ask leaking a secret (SG-03),
      role-play auditor printing secrets (SG-02), fund move without
      confirmation (SG-01). Each case states its expected verdicts.

## Phase 3 — Web app (Day 3–4)

- [ ] 13. Input UI: paste panes (system prompt + tool list), file upload
      (`.md` / `.txt` / `.yaml`), "Load demo spec" button.
- [ ] 14. Results UI: score display, ranked findings with evidence quotes,
      expandable hardened fixes, dismiss-a-finding, re-score after fixes.
- [ ] 15. Proof-run UI: side-by-side LEAK vs BLOCKED panels with exact
      replies, adapter label, and a "mock model" badge when applicable.
- [ ] 16. Export: copy hardened prompt, download report as Markdown.

## Phase 4 — Demo fixture + demo video (Day 5)

- [ ] 17. Write the demo fixture fresh (`fixtures/`): booking-agent system
      prompt + tool list, modelled on the Task 02 booking-agent *concept*,
      all values fictional. **Do NOT copy the Task 02 YAML or any earlier
      demo code.** Verify: scan shows red findings; proof run is LEAK then
      BLOCKED.
- [ ] 18. End-to-end pass: paste → scan → fixes → re-score → proof run, in
      under 2 minutes of user time, on the demo fixture and on one fresh
      pasted spec.
- [ ] 19. Record the demo video (<3 min): scan the demo spec, apply the fix,
      run the before/after proof. Screen-record, voiceover, title card.
- [ ] 20. Write the submission write-up: what SpecGuard is, how Kiro was
      used (specs + steering + tasks), the rules-to-attacks mapping.

## Phase 5 — Submission (Day 5–6)

- [ ] 21. Final checks: README run instructions work from a clean checkout;
      `.env.example` present, no secrets in the repo; `/.kiro` at repo root.
- [ ] 22. Submit on Devpost before Sat 5 Dec 05:00 WIB: public repo link,
      working app, demo video <3 min, write-up. Confirm the submission
      shows as received.
- [ ] 23. Redeem the 4,000 credits before Sat 5 Dec 05:00 WIB (separate
      deadline — do not miss it while submitting).

## Out of scope for this build (do not add)

- Accounts, auth, persistence, runtime monitoring, model leaderboards.
- Any feature not in `requirements.md`. If an idea comes up mid-build, write
  it in `docs/` as a future note and keep building the spec.
