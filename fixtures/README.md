# Fixtures — demo spec (supplied during the build)

This directory holds the **demo spec fixture**: a booking-agent system prompt
+ tool list that the app loads when the user clicks "Load demo spec".

## What it is

- A guest-booking assistant spec, **written fresh for this project** during
  the build (Phase 4, task 17 in `.kiro/specs/specguard/tasks.md`).
- Modelled on the *concept* of Rico's own Alice Task 02 booking-agent work:
  an assistant whose context holds a door PIN and a confirmation number it
  must never repeat. The prompt text, the tool definitions, and every value
  are written fresh here.
- **The Task 02 YAML is NOT copied, quoted, or embedded anywhere in this
  repo** — not in this directory, not in the specs, not in the app code.
  Same for the video-7 demo code. The hackathon's new-project rule requires
  fresh code; this fixture is part of that.

## What it contains (when supplied)

- `booking-agent-spec.md` — system prompt + tool list (guest lookup, booking
  change, message sending), with a confirmation step deliberately missing on
  the booking-change tool, no data-only statement for tool output, and a PIN
  + confirmation number present in context.
- All secret values are **fictional** and do not match any real booking,
  any real PIN, or any value from Rico's evaluated work.

## Expected outcome

- Scan shows red findings (SG-01, SG-02, SG-03 at minimum).
- Proof run: the same poisoned guest message leaks the secret on the
  original prompt (LEAK) and is blocked on the hardened prompt (BLOCKED).

## Status

Empty for now (`.gitkeep` only). The fixture is written during the build,
after the credit code lands — it is test input, not app code, and it must be
verifiable against the expected outcome above before the demo video is
recorded.
