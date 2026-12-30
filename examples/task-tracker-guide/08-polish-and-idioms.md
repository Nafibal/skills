# Step 8: Polish — a real CLI parser, docs, lints

## Where this fits
The app works and is tested; this step makes it feel *shipped*. You swap hand-rolled argument handling for the de-facto CLI crate, document the code, silence the lints, and write a README — the finishing habits that separate tutorial projects from portfolio pieces.

## What you'll learn
- Declarative CLI parsing: you describe commands and flags; the library generates parsing and help text
- Doc comments that render into a reference with the documentation tool
- Clippy as an idioms teacher: every lint is a lesson in why Rust prefers something
- The finishing checklist a real project reviewer would run

## Description
- Replace your hand-rolled argument handling with the standard CLI ecosystem crate: declare the subcommands (add, list, done, find, hello) and their flags (–-pending, –-done), and let the library generate parsing plus `--help` output. `--version` should report a version from the project manifest.
- Add doc comments to every public item — one or two sentences each, saying what it does and when to use it. Generate the docs and check they read like a mini-reference.
- Run the linter and fix everything it flags. For each lint, read its page in the clippy docs to understand *why* — don't just mute it.
- Write a README: what it does, install, a sample session (text you typed and its output), and how to run tests.
- Stretch (optional): colored status output via a colors crate, or creation timestamps via a date-time crate.

## Resources
- [clap docs](https://docs.rs/clap) — the CLI crate; follow its derive-based guide from the front page.
- [The clippy book](https://doc.rust-lang.org/clippy/) — running clippy, and the lint catalogue with explanations.
- [The rustdoc book](https://doc.rust-lang.org/rustdoc/) — skim: how doc comments become documentation.
- [The Rust Book ch. 14](https://doc.rust-lang.org/book/ch14-00-more-about-cargo.html) — cargo beyond the basics, including doc comments and the habits of publishing-quality projects.

## Checklist
- [ ] `--help` prints a generated overview of commands and flags (not hand-printed text)
- [ ] `--version` prints a version that matches the project manifest
- [ ] Clippy runs with zero warnings on the whole project
- [ ] The generated docs open, and every public item has a doc comment
- [ ] The README has install steps and a sample session
- [ ] All tests from step 7 still pass

## Review notes
