---
name: fix-a-bug
description: Fix a reported discrepancy in existing transaction-validator behavior, such as an incorrect accept or reject decision, error message, or CLI exit status.
---

# Fixing a bug

1. **Get the symptom.** The report must say what happens versus what should
   happen. If it does not, and no attached screenshot shows it, ask for that
   and stop.
2. **Trace the behavior.** Search for the relevant field, message, or function.
   Read `validate-transactions.js`, its tests, and the affected README section.
   Reproduce the symptom with a minimal transaction or CLI input.
3. **Find the cause.** Read enough of the surrounding code to explain *why* it
   happens, not just where. You will need that sentence for the PR. If the
   code already behaves the way the report says it should, say what you
   checked and stop. Do not invent a fix or open a pull request.
4. **Fix the cause.** Make the smallest change that addresses it, in every
   place it lives.
5. **Verify.** Follow *Verifying your change* in your instructions and run
   `node --test`. Repeat the input from step 2 and report the observed result.
6. **Note what you learned.** If you have a `/memories/agent/` folder and the
   cause was somewhere a newcomer wouldn't look, add one line about it to
   `/memories/agent/AGENTS.md`.
