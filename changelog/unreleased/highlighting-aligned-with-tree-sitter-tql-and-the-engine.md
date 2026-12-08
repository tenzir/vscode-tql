---
title: Highlighting aligned with tree-sitter-tql and the engine
type: feature
authors:
  - IyeOnline
prs:
  - 23
created: 2026-12-08T23:45:17.542356Z
---

Syntax highlighting now covers the full TQL literal syntax of the [tree-sitter grammar](https://github.com/tenzir/tree-sitter-tql): format strings such as `f"a {x} b"` with highlighted replacements, blob strings such as `b"…"` and `b#"…"#`, raw strings with any number of hashes, subnets, fractional timestamps, durations with all units, YAML frontmatter, and a leading shebang line. Operators with module paths such as `std::path::parent`, metadata selectors such as `@name`, global variables such as `$var`, and method calls also get their own highlighting. Reserved keywords now match the ones TQL reserves, such as `fn`, `self`, and `module`.

This also fixes several highlighting errors: a blob or format string no longer turns the rest of the file into a string, floats such as `3.14` no longer look like IP addresses, and identifiers that start with a keyword such as `ifx` no longer highlight the keyword.
