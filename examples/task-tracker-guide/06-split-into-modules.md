# Step 6: Split into modules

## Where this fits
Five steps of behavior have piled up in one file. This step is pure refactoring — no new features — into the module layout a real Rust project would use. The success criterion is that everything from step 5 behaves identically afterward.

## What you'll learn
- The module system: files as modules, the crate root, paths between modules
- Visibility: making only what other modules need public
- Separation of concerns as a concrete file layout, not an abstraction
- Why refactoring is only safe when you can re-verify behavior quickly

## Description
Restructure into modules, each in its own file:

- A **models** module: the task type, the status enum, and your error enum.
- A **storage** module: loading and saving — the only place that knows about the file and the JSON schema.
- A **cli** module: parsing arguments and deciding which operation to run.
- The entry file shrinks to wiring: parse → dispatch → run, nothing else.

Visibility rules: only what another module actually uses is public; everything else stays private to its module. If you find yourself making something public "just in case", keep it private.

Expect the borrow checker to re-surface here — moving code between modules changes lifetimes of references. That friction is the lesson, not a setback.

## Resources
- [The Rust Book ch. 7](https://doc.rust-lang.org/book/ch07-00-managing-growing-projects.html) — packages, crates, modules, paths. Read fully; it's exactly this step.
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/) — skim the naming and visibility conventions; job-readiness is speaking Rust's dialect.

## Checklist
- [ ] The entry file contains only wiring — no JSON code, no formatting, no business logic
- [ ] Models, storage, and cli live in separate module files
- [ ] Spot-check: at least one thing that was reachable everywhere is now private and callers still work
- [ ] The failure scenarios from step 5 behave identically (re-run its checklist scenarios)
- [ ] `cargo check` passes with no warnings after the move

## Review notes
