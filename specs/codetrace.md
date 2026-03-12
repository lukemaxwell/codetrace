# CodeTrace — Interactive Call Graph Explorer for the Terminal

## Problem

Developers reading unfamiliar codebases — kernel code, legacy systems, open source projects they want to contribute to — have no good way to see the full picture. IDEs give you "go to definition" one hop at a time. Static call graph tools output a Graphviz image you can't interact with. Sourcetrail solved this beautifully but was discontinued in 2021 and nothing has filled the gap.

The result: developers spend hours jumping between files, holding a mental model in their head, losing context, and re-reading the same functions.

## Solution

CodeTrace is a terminal-based interactive call graph explorer. Point it at a function and it renders the full call tree — what it calls, what calls it, what types it uses — in a navigable TUI. Click into any node to expand it, see its source, and follow the graph deeper.

Think "lazygit but for understanding code."

## Target Users

- Developers onboarding to unfamiliar codebases
- Open source contributors reading code before submitting patches
- Kernel/systems programmers navigating complex C/Go/Rust code
- Security researchers auditing code paths
- Anyone SSH'd into a server who wants to understand code without an IDE

## Core Features

### P0 — MVP (v0.1)

1. **Call graph from entry point**: `codetrace explore main.go:main` renders an interactive call tree starting from a function
2. **Bidirectional navigation**: See both callers (who calls this?) and callees (what does this call?)
3. **Source preview pane**: Selecting a node shows the function's source code with syntax highlighting
4. **Multi-language support via tree-sitter**: Go and Python at launch, extensible to any language with a tree-sitter grammar
5. **Keyboard-driven TUI**: vim-style navigation (hjkl, enter to expand, backspace to go back, / to search)
6. **Fast indexing**: Index a medium codebase (50K LOC) in under 5 seconds

### P1 — Fast Follow (v0.2)

7. **Type/struct definitions inline**: Hover over a type to see its definition without leaving the graph
8. **Search across the graph**: `/` to search for function names, filter the visible tree
9. **Bookmarks**: Mark interesting functions to return to later
10. **Export**: Export the current view as Graphviz DOT, SVG, or Mermaid
11. **Additional languages**: TypeScript, Rust, C/C++, Java

### P2 — Growth (v0.3+)

12. **Git-aware**: Show which functions changed recently, highlight hot paths
13. **Dependency graph mode**: Show module/package-level dependencies, not just function calls
14. **LSP integration**: Use language servers for more accurate resolution when available
15. **Treemap view**: Alternative visualization showing code volume/complexity
16. **Plugin system**: Custom analyzers (e.g., security audit: "show all paths from user input to SQL query")

## Technical Approach

### Language: Go

- Single binary distribution (no runtime dependencies)
- Excellent tree-sitter bindings (go-tree-sitter)
- BubbleTea framework for TUI (proven by lazygit, lazydocker, etc.)
- Fast filesystem traversal and parsing

### Architecture

```
CLI Entry Point
  ├── Indexer
  │     ├── File Discovery (respects .gitignore)
  │     ├── Tree-sitter Parser (per-language grammars)
  │     ├── Function/Call Extractor
  │     └── Graph Builder (in-memory adjacency list)
  ├── Graph Engine
  │     ├── Traversal (BFS/DFS from entry point)
  │     ├── Bidirectional lookup (callers ↔ callees)
  │     └── Search / filter
  └── TUI (BubbleTea)
        ├── Graph Tree View (left pane)
        ├── Source Preview (right pane)
        ├── Status Bar (current function, file, depth)
        └── Command Palette (search, export, bookmarks)
```

### Parsing Strategy

- Use tree-sitter for AST parsing — fast, incremental, multi-language
- Extract: function definitions, function calls, type references
- Build an in-memory directed graph: nodes = functions, edges = calls
- Resolution: within-file first, then cross-file by matching function names + packages/modules
- For MVP, static analysis only (no pointer analysis or dynamic dispatch resolution)

### Layout

```
┌─────────────────────────────┬──────────────────────────────────┐
│  Call Graph                 │  Source Preview                   │
│                             │                                   │
│  ▸ main()                   │  func processOrder(o Order) err { │
│    ├── validateInput()      │      if err := validate(o); err { │
│    ├── ▾ processOrder()     │          return wrap(err)          │
│    │   ├── validate()       │      }                             │
│    │   ├── saveToDB()       │      return saveToDB(o)            │
│    │   └── notifyUser()     │  }                                 │
│    └── renderResponse()     │                                   │
│                             │                                   │
├─────────────────────────────┴──────────────────────────────────┤
│  processOrder  ·  order.go:42  ·  depth: 2  ·  3 callees      │
└────────────────────────────────────────────────────────────────┘
```

## Distribution

- `go install github.com/lukemaxwell/codetrace@latest`
- Homebrew tap: `brew install lukemaxwell/tap/codetrace`
- Pre-built binaries for Linux, macOS, Windows via GoReleaser
- Single binary, zero runtime dependencies

## Success Metrics

- 1,000 GitHub stars in first month (based on comparable TUI tools)
- Featured on Hacker News front page
- Mentioned in "Sourcetrail alternatives" discussions

## Competitive Landscape

| Tool | Status | Gap CodeTrace fills |
|---|---|---|
| Sourcetrail | Dead (2021) | We're the successor — but TUI, not GUI |
| go-callvis | Active, Go-only | We're multi-language + interactive in terminal |
| pyan/callGraph | Static images | We're interactive, navigable |
| CodeSee | Commercial SaaS | We're open source, offline, terminal-first |
| Understand | $995/year | We're free |
| IDE "go to definition" | One hop at a time | We show the full picture |

## Non-Goals

- Not an IDE or editor — we don't modify code
- Not a linter or static analysis tool — we don't find bugs
- Not a documentation generator — we don't produce docs
- Not AI-powered — this is pure engineering, fast and deterministic
