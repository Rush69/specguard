# Structure — SpecGuard

## Repo layout

```
specguard/
├── .kiro/
│   ├── steering/               # product / tech / structure (this file)
│   └── specs/specguard/        # requirements.md, design.md, tasks.md
├── app/
│   ├── web/                    # React + Vite SPA
│   │   └── src/                # components, screens (input, results, proof)
│   ├── server/                 # Node + TypeScript API
│   │   └── src/                # routes, scan service, proof runner, adapters
│   └── shared/                 # types + scanner rules SG-01..SG-06 (single source of truth)
├── eval/
│   ├── cases/                  # proof-run cases as data files (input + expected verdicts)
│   └── harness/                # Node CLI: runs cases, prints LEAK/BLOCKED table
├── fixtures/                   # demo spec fixture (supplied during build — see fixtures/README.md)
├── docs/                       # write-up drafts, demo script, future notes
├── README.md
└── .gitignore
```

## Rules

- **`.kiro/` is at the repo root** — required by the Kiroween rules.
- **One source of truth for rules:** scanner rules live only in
  `app/shared`. The server, the web app, and the eval harness import them;
  nobody re-implements them.
- **No app code outside `app/` and `eval/`.** Specs, steering, docs, and
  fixtures are the only other top-level content.
- **Fixtures are data, not code.** `fixtures/` holds the demo spec (prompt +
  tool list) as data files. Nothing in `fixtures/` is imported by the app
  except through the "Load demo spec" path.
- **Fresh code only.** This is a new project under the hackathon rules
  (built from 30 Oct 2026). Concepts and checklists may be reused, but no
  file from any earlier project — including the Alice Task 02 YAML and the
  video-7 demo code — is copied into this repo, verbatim or otherwise.
  The demo fixture is written fresh for this project.
- **No secrets anywhere in the repo.** Keys via environment variables only;
  see `.env.example` (added at setup) and `.gitignore`.
- **File naming:** kebab-case for files, PascalCase for React components,
  `*.test.ts` next to the code under test.
