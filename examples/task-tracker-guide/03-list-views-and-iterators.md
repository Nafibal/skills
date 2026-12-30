# Step 3: List views and the iterator style

## Where this fits
You can add, list, and complete tasks. This step makes listing *useful* — filtered views and summaries — and uses that to teach the iterator style, which is how idiomatic Rust replaces the manual index loops you'd write in Python.

## What you'll learn
- Iterator adapters: filter, map, count/sum — chaining instead of looping
- Closures: the little functions you hand to iterator adapters
- The option type in practice: what searching returns when nothing matches
- Iterating by value vs by reference, and when each applies

## Description
Extend the list command with views, and add search:

- `task-tracker list` — still shows everything, but now ends with a summary line: how many tasks total, how many pending, how many done.
- `task-tracker list --pending` — only pending tasks. Same for `--done`.
- `task-tracker find milk` — prints tasks whose description contains the text, case-insensitive.

Implement the filtering and counting by chaining iterator adapters — a filter here, a count there. No manual index loops with mutable counters; if you catch yourself writing `while` with an index, stop and reach for an adapter instead. When `find` matches nothing, print a friendly "no matching tasks" rather than assuming a result exists.

## Resources
- [The Rust Book ch. 13](https://doc.rust-lang.org/book/ch13-00-functional-features.html) — sections 13.1–13.3: closures and iterators. This is the core resource; the rest of the step is practice for it.
- [The Rust Book ch. 8](https://doc.rust-lang.org/book/ch08-00-common-collections.html) — vectors and strings in depth, including case-insensitive comparison tools.
- [std::iter docs](https://doc.rust-lang.org/std/iter/) — the full adapter catalogue; skim the method list to know what exists.

## Checklist
- [ ] `--pending` and `--done` each show only their subset (verify with a mixed list)
- [ ] The summary line's counts match reality for at least one mixed dataset you make up
- [ ] `find buy` matches a task described as "Buy milk" (case-insensitivity works)
- [ ] `find` on a word nothing contains prints "no matching tasks" without crashing
- [ ] Filtering/counting uses chained iterator adapters — no manual index loops
- [ ] You can explain, in your own words, the difference between iterating by value and by reference

## Review notes
