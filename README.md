### Hi, I'm Weiyao Feng (Patrick)

**Compiler & Language Tooling Engineer** — combining a pre-AI-era, peer-reviewed track record across the core **GHC / Haskell Language Server** ecosystem with post-AI-era, high-leverage AI-assisted compiler engineering.

---

#### Production Compiler & IDE Track Record

- **[Glasgow Haskell Compiler (GHC)](https://github.com/ghc/ghc/commits?author=soulomoon) & Haddock** — **11 merged commits**
  - **Typechecker:** Enhanced data family instance kind inference ([`3d9cacd5b0`](https://github.com/ghc/ghc/commit/3d9cacd5b0), co-authored with Simon Peyton Jones) and refactored multiple named `default` declarations per `ExportableNamedDefaults` ([`e0f3ff1171`](https://github.com/ghc/ghc/commit/e0f3ff1171), co-authored with Sam Derbyshire).
  - **Interface Rehydration & HPT / `--make` Isolation:** Fixed `fixIO` class-default rehydration deadlock ([`d5ea80c623`](https://github.com/ghc/ghc/commit/d5ea80c623)); eliminated non-below HPT leakage across upsweep, `COMPLETE` pragmas, and safe imports ([`b08c08ae6a`](https://github.com/ghc/ghc/commit/b08c08ae6a), [`3bf6720eff`](https://github.com/ghc/ghc/commit/3bf6720eff), [`0ddd0fdcde`](https://github.com/ghc/ghc/commit/0ddd0fdcde), [`0cf341761f`](https://github.com/ghc/ghc/commit/0cf341761f), [#26199](https://gitlab.haskell.org/ghc/ghc/-/issues/26199), [#26270](https://gitlab.haskell.org/ghc/ghc/-/issues/26270)).
  - **Compiler-to-IDE Metadata:** Added `EntityInfo` to `HieFile` ([`1b39363bd6`](https://github.com/ghc/ghc/commit/1b39363bd6)), located module names to `HieAst` + Haddock hyperlinked source ([`cfb197e3de`](https://github.com/ghc/ghc/commit/cfb197e3de), [`4b6e76b545`](https://github.com/ghc/ghc/commit/4b6e76b545)), and fixed `nested_doc_comment` spans ([`8eeadfad3a`](https://github.com/ghc/ghc/commit/8eeadfad3a)).
- **[Haskell Language Server (HLS)](https://github.com/haskell/haskell-language-server/pulls?q=is%3Apr+author%3Asoulomoon+is%3Amerged)** — **Collaborator · 82 merged PRs**
  - End-to-end semantic tokens, `hls-graph` incremental build-graph correctness, session loader reliability, and `ghcide` test infrastructure modernization.
- **Haskell Tooling Ecosystem**
  - [`haskell/lsp`](https://github.com/haskell/lsp/pulls?q=is%3Apr+author%3Asoulomoon+is%3Amerged) (**6 merged PRs**, shutdown & `async` concurrency semantics) · [`haskell-nix/hnix`](https://github.com/haskell-nix/hnix/pulls?q=is%3Apr+author%3Asoulomoon+is%3Amerged) (**13 merged PRs**) · [`haskell/hie-bios`](https://github.com/haskell/hie-bios/pulls?q=is%3Apr+author%3Asoulomoon+is%3Amerged) (**2 merged PRs**).

---

#### Current Projects

- **[`mlf-lang/mlf`](https://github.com/mlf-lang/mlf)** — Bringing graph-based principal type inference for impredicative second-order polymorphism (**MLF**, beyond Hindley–Milner) into a practical, **Haskell 2010–based** self-hosting native language and toolchain (`eMLF → independently checked xMLF → LLVM IR`, native crate manager `mlfpkg`). Targeting `< 1.0× GHC` single-core self-compilation and an OCaml 4–inspired exact two-generation GC; architected and delivered at scale with AI coding agents under strict mechanical verification gates.
- **[`soulomoon/moifold`](https://github.com/soulomoon/moifold)** — Typed Haskell (`GADT` / `EffectPlan`) control plane for resumable, replayable Codex-driven GitHub workflows.
- **[`soulomoon/orchestrator-skill`](https://github.com/soulomoon/orchestrator-skill)** — Agent-neutral, repo-local state-machine orchestration skills (`plan → implement → review → finalize`).
- **[`soulomoon/hls-benchmark-observer`](https://github.com/soulomoon/hls-benchmark-observer)** — Event-driven Haskell Language Server performance history and dashboard.

---

**Links:** [GHC GitLab](https://gitlab.haskell.org/soulomoon) · [Stack Overflow](https://stackoverflow.com/users/5693521/soulomoon) · [Email](mailto:patrickwalesss@gmail.com)
