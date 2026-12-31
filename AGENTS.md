This is a Blood package (`package.blood` + `.blood` files).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).



## Local Environment Rules
- Always verify changes with `blood check` and `blood test --engine vm` (do not run `blood run` or bare `blood test`, as the host uses Clang 10).
- Use `provide { std.sys.MemFs }` (not `std.sys.Stdio`) inside `test "..."` blocks to mock filesystem operations.
- Reference `/home/salt/.blood/toolchains/v0.0.28/share/skill/SKILL.md` for `v0.0.28` syntax and standard library APIs.
