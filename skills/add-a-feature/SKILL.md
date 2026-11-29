---
name: add-a-feature
description: Implement a small, requested change to the transaction validator, such as adding an optional field check or making a planned change to a validation message. Use when the user asks for new behavior. For a reported mismatch with existing expected behavior, use fix-a-bug.
---

# Adding a small feature

1. Confirm the requested behavior and one concrete input and expected result. For a validation rule, establish the field name, accepted and rejected values, and what happens when the field is omitted. Ask a focused question if a missing decision would change the public behavior.
2. Keep the change focused on one behavior. If the request spans several independent rules or changes the report format, propose a smaller first change and confirm the scope before editing.
3. Read `README.md`, `validate-transactions.js`, and `test/validate-transactions.test.js` in `/workspace/app`. Follow the existing validation and test patterns. For a new validation rule, report failures in the existing per-record `errors` array and preserve the report shape and CLI exit conventions.
4. Update the README where it describes the affected behavior. For a new rejection rule or an exact message change, add or update a focused assertion in the existing test file. For an optional field rule, check that records without the field still work.
5. Follow *Verifying your change* in the agent instructions. Run `node --test` from the repository and check the requested behavior through the CLI when it affects user-visible output. Report the changed files and the checks you ran.
