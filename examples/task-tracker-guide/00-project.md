# Learn Rust: Task tracker CLI

## Why this project
A command-line task tracker: add tasks, list and filter them, mark them done, and persist everything to a JSON file between runs. It's small enough to actually finish, but it forces contact with every Rust fundamental — ownership, structs, enums, traits, error propagation, modules, testing — the same skills production Rust codebases are built from.

## What you'll end up knowing
- Modeling data with structs and enums, and handling variants with match
- Ownership and borrowing well enough to stop fighting the borrow checker
- Idiomatic error handling: Result, custom error types, clean propagation
- The iterator style real Rust is written in, instead of manual loops
- Organizing a multi-module project with tests, doc comments, and lints
- Using ecosystem crates (CLI parsing, JSON) the way real projects do

## Before you start
- Install Rust via rustup (https://rustup.rs) — any recent stable toolchain.
- An editor with rust-analyzer (VS Code + the rust-analyzer extension is the common setup).
- Assumed: you're comfortable in Python — functions, collections, basic OOP. No prior Rust assumed.

Job-readiness side quest: when a concept feels shaky, do a few related Rustlings exercises (https://github.com/rust-lang/rustlings). Free and official.

## How to use this guide
1. Read the current step's file fully before writing anything.
2. Work through its Resources as you hit the concepts. Resources contain code — the guide deliberately doesn't. Type examples out by hand instead of pasting; the typing is where learning happens.
3. Tick the checklist only when each item is genuinely true.
4. Ask for a review ("review my step") before moving on — learn-review checks the code against the step and updates progress.md.

## Steps
| Step | File | Title |
|------|------|-------|
| 1 | [01-setup-and-first-run.md](01-setup-and-first-run.md) | Toolchain, cargo, and a first CLI run |
| 2 | [02-model-a-task.md](02-model-a-task.md) | Model a task: structs, enums, match |
| 3 | [03-list-views-and-iterators.md](03-list-views-and-iterators.md) | List views and the iterator style |
| 4 | [04-save-and-load-json.md](04-save-and-load-json.md) | Persistence: JSON on disk |
| 5 | [05-real-error-handling.md](05-real-error-handling.md) | Real error handling |
| 6 | [06-split-into-modules.md](06-split-into-modules.md) | Split into modules |
| 7 | [07-test-it.md](07-test-it.md) | Tests that make it trustworthy |
| 8 | [08-polish-and-idioms.md](08-polish-and-idioms.md) | Polish: a real CLI parser, docs, lints |
