# Step 1: Toolchain, cargo, and a first CLI run

## Where this fits
Nothing exists yet. This step installs the toolchain and lays down the project skeleton: a cargo binary crate whose entry point reads command-line arguments and responds. Every later step adds real behavior onto this skeleton.

## What you'll learn
- How the toolchain pieces fit: rustup, cargo, rustc
- Creating and running a binary crate: build, run, and the fast check command
- Reading command-line arguments from the standard library's environment module
- The two string types (borrowed vs owned) — just enough to not trip on them

## Description
Create a new cargo binary project called `task-tracker`. Behavior for this step:

- With no arguments: print a short usage hint listing the commands the app will grow to have (add, list, done) and exit.
- With `hello` as the first argument: print a greeting that includes the remaining arguments joined as a name — `task-tracker hello Nafi` prints something friendly containing "Nafi".
- With any other first argument: print "unknown command" plus the usage hint.

Deliberately keep this crude. You're wiring the entry point and argument handling, not designing the app — no help subcommand, no task features yet.

## Resources
- [The Rust Book ch. 1](https://doc.rust-lang.org/book/ch01-00-getting-started.html) — installation, hello world, and "Hello, Cargo!". Read fully; cargo is your daily driver for this whole project.
- [The Rust Book ch. 3.2](https://doc.rust-lang.org/book/ch03-02-data-types.html) — skim the primitive types so they stop looking alien; you'll return to it.
- [std::env docs](https://doc.rust-lang.org/std/env/) — the arguments function and how to iterate them. Its doc page shows a usage example: reading std-lib doc examples is fine (they're documentation), just type them by hand.
- [Rustlings](https://github.com/rust-lang/rustlings) — intro + variables exercises, if you want a warm-up alongside this step.

## Checklist
- [ ] `cargo run` with no arguments prints the usage hint
- [ ] `cargo run -- hello Nafi` prints a greeting containing "Nafi"
- [ ] An unknown command prints "unknown command" plus the usage hint
- [ ] `cargo check` passes with no warnings
- [ ] You can explain, in your own words, why Rust has two string types

## Review notes

**2026-12-30 — needs work.** Strengths: hello path correct (arg joining right), correct use of the env module for arguments.

Blocking carry-overs:
1. App crashes on zero arguments (direct indexing) — must print the usage hint; use the option-returning accessor instead of indexing (Book ch. 6.1).
2. `cargo check` warns: unused hint variable — step requires zero warnings.
3. Unknown command must print the usage hint too; hint should be written once, printed from both paths.

Deferred: unnecessary clone on the command string (borrow instead — revisit with step 2 ownership); two-string-types explanation pending from user.

Re-review requested when fixes land.