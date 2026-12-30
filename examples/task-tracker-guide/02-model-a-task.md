# Step 2: Model a task — structs, enums, match

## Where this fits
Step 1 gave you a skeleton that echoes arguments. This step adds the app's first real domain: a task. You'll define what a task *is*, and the commands `add`, `list`, and `done` — all still in memory. Data resets every run; that limitation is deliberate and becomes the motivation for step 4.

## What you'll learn
- Ownership and borrowing — the heart of this step, not a side note
- Structs: grouping related data into one named type
- Enums with variants, and match for handling every variant
- Implementing a standard trait (the display trait) so formatting lives in one place

## Description
Define a task as a type holding: a numeric id assigned by the app (ids start at 1 and increase), a text description, and a status that is exactly one of two variants: pending or done. Represent the status as an enum, not a string or a boolean — this step's whole point is modeling choices.

Commands:
- `task-tracker add "Buy milk"` — creates a pending task with the next free id. Confirm with a short printed line including the assigned id.
- `task-tracker list` — prints every task as: id, the status in square brackets, then the description (e.g. the shape of `3. [pending] Buy milk`).
- `task-tracker done 3` — flips the task with id 3 to done; prints a confirmation.

Put the task's formatting in one place by implementing the standard display trait for the task type — the list command should just print each task, not hand-assemble the line. Use match when deciding anything based on the status variant.

## Resources
- [The Rust Book ch. 4](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html) — sections 4.1–4.3. Read fully and slowly; ownership is the concept that separates Rust learners who struggle from those who don't.
- [The Rust Book ch. 5](https://doc.rust-lang.org/book/ch05-00-structs.html) — structs, method syntax.
- [The Rust Book ch. 6](https://doc.rust-lang.org/book/ch06-00-enums.html) — enums, match, and the option type.
- [std::fmt::Display docs](https://doc.rust-lang.org/std/fmt/trait.Display.html) — how to implement the display trait; the doc examples show the shape.

## Checklist
- [ ] Adding two tasks, then listing, shows ids 1 and 2 in order
- [ ] The list line matches the format: id, bracketed status, description
- [ ] `done 1` flips the status and the next `list` shows it
- [ ] Formatting lives in the display trait implementation — the list command prints tasks without assembling lines itself
- [ ] You can explain, in your own words, what happens to an owned value when you pass it to a function

## Review notes
