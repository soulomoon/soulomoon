<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
    <img alt="soulomoon — Compiler & Language Tooling Engineer" src="./assets/hero-dark.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://gitlab.haskell.org/soulomoon">GHC GitLab</a> &nbsp;·&nbsp;
  <a href="https://github.com/ghc/ghc/commits?author=soulomoon">GHC (11 commits)</a> &nbsp;·&nbsp;
  <a href="https://github.com/haskell/haskell-language-server/pulls?q=is%3Apr+author%3Asoulomoon+is%3Amerged">HLS Collaborator (82 PRs)</a> &nbsp;·&nbsp;
  <a href="https://github.com/mlf-lang/mlf">mlf-lang/mlf</a> &nbsp;·&nbsp;
  <a href="https://stackoverflow.com/users/5693521/soulomoon">Stack Overflow</a> &nbsp;·&nbsp;
  <a href="mailto:patrickwalesss@gmail.com">Email</a>
</p>

### Open-Source Footprint

| Project | Role / Record | Focus |
| :--- | :--- | :--- |
| **[GHC & Haddock](https://github.com/ghc/ghc/commits?author=soulomoon)** | 11 merged commits | Typechecker, data family kind inference, `ExportableNamedDefaults`, interface rehydration, HPT/upsweep isolation, `HieFile`/`HieAst` |
| **[Haskell Language Server](https://github.com/haskell/haskell-language-server/pulls?q=is%3Apr+author%3Asoulomoon+is%3Amerged)** | **Collaborator** · 82 merged PRs | Semantic tokens, `hls-graph` incremental build graph, session loader reliability, `ghcide` test infra |
| **[`haskell/lsp`](https://github.com/haskell/lsp/pulls?q=is%3Apr+author%3Asoulomoon+is%3Amerged)** | 6 merged PRs | Server shutdown lifecycle & structured `async` concurrency |
| **[`hnix`](https://github.com/haskell-nix/hnix/pulls?q=is%3Apr+author%3Asoulomoon+is%3Amerged) & [`hie-bios`](https://github.com/haskell/hie-bios/pulls?q=is%3Apr+author%3Asoulomoon+is%3Amerged)** | 15 merged PRs | Nix builtins / parser / Darwin flakes & Cabal dynamic dependencies |

### Building Now

- **[`mlf-lang/mlf`](https://github.com/mlf-lang/mlf)** — Turning graph-based second-order polymorphism (**MLF**, beyond Hindley–Milner) into a practical, **Haskell 2010–based** self-hosting native compiler and toolchain (`eMLF → independently checked xMLF → LLVM IR`, native crate manager `mlfpkg`). Targeting `< 1.0× GHC` single-core self-compilation and an OCaml 4–inspired exact two-generation GC, delivered via AI-assisted engineering under strict mechanical verification gates.
- **[`moifold`](https://github.com/soulomoon/moifold)** & **[`orchestrator-skill`](https://github.com/soulomoon/orchestrator-skill)** — Typed Haskell (`GADT` / `EffectPlan`) control planes and repo-local state-machine protocols for reliable multi-agent software engineering.
- **[`hls-benchmark-observer`](https://github.com/soulomoon/hls-benchmark-observer)** — Event-driven Haskell Language Server performance history and dashboard.
