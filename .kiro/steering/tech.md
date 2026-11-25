# Tech — SpecGuard

## Stack

- **Language:** TypeScript throughout (web, server, shared, eval harness).
  Strict mode on. No `any` in shared rule code.
- **Frontend:** React + Vite SPA in `app/web`. No framework beyond React;
  plain CSS, no component library — the UI is three screens (input, results,
  proof run).
- **Backend:** Node 20 + TypeScript in `app/server`. One small HTTP API:
  `POST /scan`, `POST /proof`, `GET /demo-spec`. No database, no auth.
- **Shared:** `app/shared` holds the types and the scanner rules (SG-01..SG-06)
  so the web app, the server, and the eval harness all run identical logic.
- **Eval harness:** Node CLI in `eval/harness`, cases as data files in
  `eval/cases`. Exit code non-zero on any unexpected verdict.

## Key decisions

- **Scanner is deterministic and local.** Rules SG-01..SG-06 are pure
  functions over the spec text and tool definitions. No model call is needed
  to score a spec — this keeps scans fast, free, and reproducible.
- **The model is used only for the proof run.** A live model reply is the
  thing being tested there, so a model call is unavoidable — but it is one
  call per prompt, temperature 0, and the provider is configurable.
- **Model provider is pluggable by environment variable:**
  `SPECGUARD_MODEL=openai|ollama|mock`. Default is `mock` (deterministic,
  labelled in the UI) so the demo works with no key and no network.
- **No secrets in the repo.** Model keys come from environment variables
  only. `.env.example` documents the variables; `.env` is gitignored.
- **Session-only state.** Nothing is stored server-side after the response.
  The browser keeps the current spec in memory only.

## Conventions

- ESM modules, `.js` extension in relative imports (NodeNext resolution).
- Tests live next to the code they test (`*.test.ts`), run with the repo's
  test runner (chosen at setup; `node --test` is the default if nothing
  else is needed).
- Every scanner finding must carry its evidence (exact quoted passage or
  tool name). A finding without evidence is a bug.
- All user-facing copy is plain language; no security jargon without a
  one-line explanation.
