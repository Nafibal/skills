# Step 4: Persistence — JSON on disk

## Where this fits
Until now every run started from an empty task list — a toy. This step makes the app real: tasks survive restarts, stored as JSON in a file. This is your first ecosystem crate and your first file input/output.

## What you'll learn
- Adding dependencies and what a crates registry is
- Deriving serialization: declaring that your types convert to/from JSON, and the library generating the plumbing
- File reading and writing with the standard library's filesystem module
- When a missing file is fine and when it's an error (setting up step 5)

## Description
Persist tasks to a JSON file:

- The file lives at a path defined in exactly one named place in the code, next to the project.
- The format: a JSON array of task objects, each with fields `id`, `description`, and `status`; status stored as the strings `"pending"` / `"done"`. This is your data schema — future steps must keep honoring it.
- Save after every mutation (add, done). Load at startup when the file exists.
- A missing file means a fresh empty list — not an error, not a crash.

The JSON library works by deriving: you declare on your task types that they should be serializable and deserializable, and it generates the conversion code. Your task struct should need no manual conversion logic.

Deliberately defer robustness: if the file exists but contains garbage, it's acceptable for the app to crash for now. Notice how ugly that failure is — the next step exists to fix exactly that.

## Resources
- [serde — getting started with derive](https://serde.rs/derive.html) — how derive-based serialization works; the starting point for JSON support. The site's examples contain code — type, don't paste.
- [Cargo guide: dependencies](https://doc.rust-lang.org/cargo/guide/dependencies.html) — how a crate gets added to your project.
- [The Rust Book ch. 8](https://doc.rust-lang.org/book/ch08-00-common-collections.html) — if vectors/strings still feel shaky before you wire saving.
- [std::fs docs](https://doc.rust-lang.org/std/fs/) — reading and writing files; note that these operations return results, not values.

## Checklist
- [ ] Add a task, exit the app, run again — the task is still there
- [ ] Open the data file in an editor: it's valid JSON with the agreed fields, and status values are `"pending"` / `"done"` strings
- [ ] Mark a task done, restart — it's still done (status persisted, not just text)
- [ ] With the data file deleted, the app starts with an empty list and no crash
- [ ] The file path is defined in exactly one named place in the code

## Review notes
