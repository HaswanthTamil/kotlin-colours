# Kotlin Colours

A minimal, opinionated Kotlin syntax highlighting extension for VS Code.

This extension exists because default Kotlin highlighting in VS Code is too shallow,
and full IDE-style tooling is unnecessary for single-file work, DSA, and experiments.

No language server.  
No runtime.  
No background processes.

Just fast, predictable, readable Kotlin.

---

## Features

- Custom TextMate grammar for Kotlin (`.kt`)
- Carefully tuned colors for long reading sessions
- Clear visual separation of:
  - declarations (`class`, `fun`)
  - control flow (`if`, `for`, `when`, `return`)
  - types and nullability
  - function and class names
  - `val` / `var` (intentionally muted)
- Designed to work without semantic highlighting or LSP

This is **lexical highlighting only**, by design.

---

## Color Philosophy

The goal is structural clarity, not visual noise.

- Keywords are structural
- Control flow stands out from declarations
- Names are readable but not loud
- Types and nullability share a semantic color
- Comments are visible but ignorable

Optimized for:

- dark themes
- JetBrains Mono
- long coding sessions

---

## Usage

1. Install the extension (local `.vsix` or Marketplace if published)
2. Select the theme:
   - `Kotlin Lite Dark` (if included)
3. Open any `.kt` file

No configuration required.

---

## What this is NOT

- Not a language server
- Not IntelliJ-level semantic analysis
- Not autocomplete or refactoring
- Not meant to replace IntelliJ IDEA

Use IntelliJ when you need deep Kotlin semantics.  
Use this when you want to **think and write code quickly**.

---

## Why this exists

VS Code is excellent for lightweight workflows, but Kotlin support is heavily IDE-centric.
This extension provides a middle ground: better readability without heavyweight tooling.

---

## License

MIT
