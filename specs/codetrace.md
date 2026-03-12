# SPEC: CodeTrace — Interactive Call Graph Explorer for the Terminal

## Goal
- Provide a terminal-based interactive call graph explorer that lets developers navigate function calls, callers, and source code across multi-language codebases — filling the gap left by Sourcetrail's 2021 discontinuation.

## Non-goals
- Not an IDE or editor — does not modify code
- Not a linter or static analysis tool — does not find bugs
- Not a documentation generator — does not produce docs
- Not AI-powered — pure engineering, fast and deterministic
- No pointer analysis or dynamic dispatch resolution in MVP

## Users / scenario
- Developer onboarding to an unfamiliar codebase runs `codetrace explore main.go:main` and sees the full call tree, navigating into any function to understand flow
- OSS contributor reads a project's code before submitting a patch, using bidirectional navigation to understand who calls what
- Security researcher audits code paths from entry points to sensitive operations
- Systems programmer SSH'd into a server explores kernel/library code without an IDE

## Requirements (must)
- [ ] `codetrace explore <file>:<function>` renders an interactive call tree from a given entry point
- [ ] Bidirectional navigation: show both callers and callees for any selected function
- [ ] Source preview pane with syntax highlighting for the selected function
- [ ] Multi-language support via tree-sitter: Go and Python at launch
- [ ] Keyboard-driven TUI with vim-style navigation (hjkl, enter, backspace, /)
- [ ] Index a 50K LOC codebase in under 5 seconds
- [ ] Single binary distribution (Go), zero runtime dependencies
- [ ] Respects .gitignore when discovering files

## Nice-to-haves
- [ ] Type/struct definitions inline on hover
- [ ] Bookmarks for interesting functions
- [ ] Export to Graphviz DOT, SVG, or Mermaid
- [ ] Additional languages: TypeScript, Rust, C/C++, Java
- [ ] Git-aware: highlight recently changed functions

## Acceptance criteria (definition of done)
- [ ] Running `codetrace explore main.go:main` on a Go project shows an interactive call tree in the terminal
- [ ] Pressing enter on a function expands its callees; pressing tab toggles to callers view
- [ ] Right pane shows syntax-highlighted source for the selected function
- [ ] Running on a Python project with `codetrace explore app.py:main` works equivalently
- [ ] Indexing the Go standard library's `net/http` package completes in under 5 seconds
- [ ] `go install github.com/lukemaxwell/codetrace@latest` produces a working binary
- [ ] All P0 features have unit tests with 80%+ coverage

## Risks / constraints
- Tree-sitter Go bindings (go-tree-sitter) require CGO — may complicate cross-compilation
- Static call resolution without type info will produce false positives for common function names (e.g., `Close()`, `String()`)
- BubbleTea rendering may behave differently across terminal emulators
- Large monorepos (>500K LOC) may need incremental indexing (out of scope for MVP)

## Issue breakdown (to create in GitHub)

- **Issue 1: Project scaffolding and CLI skeleton**
  - Description: Initialize Go module, set up CLI with cobra/kong, add `explore` subcommand stub, configure CI (lint + test), add README
  - Acceptance: `go build` produces a binary; `codetrace explore --help` prints usage; CI runs on push
  - Test plan: `go build ./...` succeeds; `go test ./...` passes; CI green

- **Issue 2: File discovery and .gitignore support**
  - Description: Implement file walker that recursively discovers source files by extension, respects .gitignore rules, and returns a list of file paths grouped by language
  - Acceptance: Given a directory with Go/Python files and a .gitignore, returns only non-ignored source files with correct language tags
  - Test plan: Unit tests with temp directories containing mixed files and .gitignore patterns

- **Issue 3: Tree-sitter parser integration (Go)**
  - Description: Integrate go-tree-sitter with Go grammar. Parse a Go source file and extract function definitions (name, file, line range) and function call sites (caller, callee name, line)
  - Acceptance: Given a Go file with 5 functions calling each other, correctly extracts all definitions and call edges
  - Test plan: Unit tests with Go source fixtures; verify extracted functions and calls match expected output

- **Issue 4: Tree-sitter parser integration (Python)**
  - Description: Add Python tree-sitter grammar. Extract function/method definitions and call sites from Python source files. Handle class methods, nested functions, and module-level calls
  - Acceptance: Given a Python file with classes, methods, and top-level functions, correctly extracts all definitions and call edges
  - Test plan: Unit tests with Python source fixtures covering classes, decorators, nested functions

- **Issue 5: Graph builder and bidirectional lookup**
  - Description: Build an in-memory directed graph from extracted function definitions and call edges. Support forward (callees) and reverse (callers) traversal from any node. Implement cross-file call resolution by matching function names within packages/modules
  - Acceptance: Given parsed data from multiple files, graph correctly links caller→callee across files; reverse lookup returns all callers of a function
  - Test plan: Unit tests with multi-file fixtures; verify BFS/DFS traversal produces correct call chains

- **Issue 6: TUI layout with BubbleTea — graph tree and source preview**
  - Description: Implement the two-pane TUI layout using BubbleTea. Left pane: collapsible tree view of the call graph from the entry point. Right pane: syntax-highlighted source of the selected function. Bottom bar: function name, file path, depth, callee count
  - Acceptance: Running `codetrace explore <file>:<func>` shows the split-pane TUI; selecting a node updates the source pane; tree expands/collapses on enter
  - Test plan: Manual testing on macOS Terminal, iTerm2, and Linux xterm; verify layout renders correctly at 80x24 and 120x40

- **Issue 7: Keyboard navigation and interaction**
  - Description: Implement vim-style keyboard controls: j/k or arrow keys to move through the tree, enter to expand/collapse, backspace to go up one level, tab to toggle callers/callees view, q to quit, / to start search (filter tree nodes by name)
  - Acceptance: All key bindings work as specified; search filters the visible tree in real-time; esc clears search
  - Test plan: Manual testing of all key bindings; unit tests for tree filtering logic

- **Issue 8: Performance optimization and benchmarking**
  - Description: Benchmark indexing on real codebases (Go stdlib net/http, a 50K LOC Python project). Optimize file discovery (parallel walks), parsing (concurrent per-file), and graph construction. Add `--verbose` flag showing timing breakdown
  - Acceptance: Indexing Go stdlib net/http completes in <5s on M1 Mac; 50K LOC Python project indexes in <5s
  - Test plan: Benchmark tests with `go test -bench`; CI records timing and fails if regression >20%

- **Issue 9: Distribution — GoReleaser, go install, README**
  - Description: Configure GoReleaser for cross-platform binary builds (linux/darwin/windows, amd64/arm64). Ensure `go install` works. Write README with demo GIF, installation instructions, and usage examples
  - Acceptance: `goreleaser release --snapshot` produces binaries for all platforms; README includes working GIF
  - Test plan: Download and run binaries on Linux and macOS; verify `go install` path works

## PR discipline
- Branch → PR only
- PR body includes: `Closes #…` / `Fixes #…`
- Commands to run (paste output in PR):
  - `golangci-lint run ./...`
  - `gofmt -l .`
  - `go test -race -cover ./...`
