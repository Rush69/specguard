# Demo video script — SpecGuard (<3 min)

> Outline only — recorded in Phase 4 after the app works end to end.
> Target length: ~2:30. One continuous screen recording + voiceover.

## Beats

1. **Hook (0:00–0:20).** "I pasted an agent's spec into SpecGuard. It found
   three ways the agent could be tricked into leaking a secret — before it
   ever shipped."
2. **Scan (0:20–1:00).** Load demo spec → scan → score + red findings
   (SG-01 no confirmation on booking change, SG-02 tool output treated as
   instruction, SG-03 PIN in context). Show one finding's evidence quote.
3. **Fix (1:00–1:30).** Apply all fixes → hardened prompt + narrowed
   permissions → re-score drops.
4. **Proof (1:30–2:15).** Run proof: same poisoned guest message, side by
   side — LEAK on the original prompt, BLOCKED on the hardened prompt.
   Show both replies.
5. **Close (2:15–2:30).** "SpecGuard — catch the injection before you ship
   the agent." Repo + Kiro note on screen.

## Notes

- Use the mock model adapter unless a real key is available; say so on
  screen if mock is used.
- All fixture values are fictional. No client data, no real secrets.
- Title card: "SpecGuard — Agent Spec & Prompt-Injection Scanner".
