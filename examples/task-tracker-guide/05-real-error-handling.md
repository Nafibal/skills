# Step 5: Real error handling

## Where this fits
Step 4 left a known hole: a corrupted data file crashes the app with an ugly panic. This step closes it properly — a custom error type, clean propagation, human-readable messages, nonzero exits. For job-readiness this is the most important step in the guide: error handling is where Rust interviews and code reviews drill hardest.

## What you'll learn
- Result and the propagation operator: errors flow up, handled once at the top
- Defining your own error enum with a variant per failure mode
- Automatic conversion from library errors into your error type via the standard conversion trait
- The difference between a crash (bug) and a handled failure (expected condition)

## Description
Overhaul error behavior:

- Define your own error enum with a variant for each failure mode the app actually has: the data file can't be parsed, the data file can't be written, the requested task id doesn't exist. Expect to add variants later; that's the design working.
- Library errors (JSON parsing, file input/output) convert into your error type automatically through the standard conversion trait — the propagation operator should chain cleanly from deep inside storage up to the entry point, with no manual mapping scattered around.
- The entry point returns errors upward so the runtime turns them into a nonzero exit code.
- Before exiting on an error, print one human-readable line: what failed and why, e.g. the shape of "could not load tasks: the data file is not valid JSON". No raw panic output, no debug dumps.
- `done 99` when only 2 tasks exist: friendly message, no crash, no panic.

Rule for the whole codebase: no unwrap, expect, or panic on any path user input or file contents can reach. Tests may use them; production paths may not.

## Resources
- [The Rust Book ch. 9](https://doc.rust-lang.org/book/ch09-00-error-handling.html) — read all of it. This chapter *is* this step.
- [std::error::Error docs](https://doc.rust-lang.org/std/error/trait.Error.html) — the trait your error enum should implement, and how conversions compose.
- [The Rust Book ch. 15.1](https://doc.rust-lang.org/book/ch15-01-box.html) — only if you hit the "error type doesn't fit in the return slot" wall; the book's chapter 9 pattern uses a boxed error type there.

## Checklist
- [ ] Corrupt the data file by hand (delete a bracket), run the app — one human-readable line, nonzero exit, zero panic text
- [ ] Make the data file unwritable (read-only file on Windows), add a task — a clean "couldn't save" message, nonzero exit
- [ ] `done 99` with 2 tasks — friendly message, no crash
- [ ] A codebase search for the panic-inducing functions finds none outside test code
- [ ] Each library error converts into your error type automatically — no per-call-site manual mapping
- [ ] You can explain, in your own words, when Rust code should panic versus return an error

## Review notes
