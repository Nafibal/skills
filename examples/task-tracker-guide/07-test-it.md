# Step 7: Tests that make it trustworthy

## Where this fits
Step 6's refactor was only safe because you re-verified by hand. This step makes verification automatic: unit tests for the logic, one integration-style test for storage, so every later change proves itself.

## What you'll learn
- Unit tests next to the code they test, and the test runner built into cargo
- Organizing tests: unit vs integration, and what each can see
- Testing failure paths, not just the happy path
- Keeping tests hermetic: temporary files that don't pollute the project

## Description
Add tests for every rule that matters:

- Ids: assigned in increasing order starting at 1, even across adds in one run.
- Status: `done` flips an existing task; asking to complete a nonexistent id yields your error enum's not-found variant.
- Views: pending/done filters return exactly the right subset; find on a missing word returns an empty result rather than assuming a match.
- Storage round-trip: save a known list to a *temporary* location, load it back, everything matches — ids, descriptions, statuses.
- Corruption: loading garbage yields your own error type's parse variant, not a panic.

File-related tests must stay hermetic: use a temporary-directory crate or create a temp folder the test cleans up. No test may write into the project directory itself. Unit tests live beside the code; a separate integration test (in the conventional tests folder) covers the storage round-trip from outside.

## Resources
- [The Rust Book ch. 11](https://doc.rust-lang.org/book/ch11-00-testing.html) — the full testing chapter: unit tests, integration tests, assertions. Read fully.
- [tempfile crate](https://docs.rs/tempfile) — if you use a crate for temporary directories; its examples show the pattern.
- [Rust by Example: testing](https://doc.rust-lang.org/rust-by-example/testing.html) — compact alternative angle on the same mechanics.

## Checklist
- [ ] `cargo test` runs at least 6 tests, all passing
- [ ] A round-trip test exists: save to a temporary location, load back, compare — and it uses no fixed file path inside the project
- [ ] The corruption test asserts your own error variant appears (not a panic)
- [ ] Filter tests cover the empty-result case
- [ ] After `cargo test`, no stray data files exist in the project directory

## Review notes
