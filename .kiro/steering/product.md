# Product — SpecGuard

## What it is

SpecGuard scores an AI agent's indirect prompt-injection (IPI) risk from its
spec alone — system prompt + tool/MCP list — before the agent ships. It flags
concrete defects, proposes a hardened prompt and narrowed permissions per
finding, and proves the fix with a live before/after run of the same poisoned
tool output: LEAK on the original prompt, BLOCKED on the hardened one.

## Who it is for

Developers and teams shipping AI agents — anyone whose agent can call tools,
read messages or files, or touch money. If your agent has a system prompt and
a tool list, SpecGuard can review it in under two minutes.

## The problem it solves

Agents fail not because they are attacked, but because their spec lets them
fail: a tool that moves funds without a confirmation step, a prompt that
treats tool output as instruction, a secret sitting in context where any
harmless question can echo it out. These are spec defects, and they are
cheapest to catch before deployment — not after a user asks "what time is
check-in?" and gets someone else's confirmation number back.

## What good looks like

- A developer pastes a spec and gets a ranked, evidence-quoted findings list
  — not a vibe, not a generic lint.
- Every finding has a fix the developer can paste back in minutes.
- The proof run makes the fix believable: same attack, same model, two
  prompts, two different outcomes, shown side by side.

## What it is not

- Not a runtime firewall or a live-agent monitor.
- Not a model benchmark or leaderboard.
- Not a generic prompt linter: every rule maps to a real attack pattern
  (IPI, tool misuse, key-alone fund movement). If a rule cannot be tied to
  an attack, it does not ship.

## Tone

Plain, direct, evidence-first. Findings quote the offending line. Scores are
explained, not asserted. When the scanner finds nothing, it says so plainly.
