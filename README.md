<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
    <img alt="soulomoon — Compilers, Type Theory, and Language Tooling" src="./assets/hero-dark.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://gitlab.haskell.org/soulomoon"><img src="https://img.shields.io/badge/GHC_GitLab-52456b?style=flat-square&logo=gitlab&logoColor=e5dfd3" alt="GHC GitLab"></a>
  <a href="https://github.com/ghc/ghc/commits?author=soulomoon"><img src="https://img.shields.io/badge/GHC-Contributor-2d4561?style=flat-square&labelColor=1c2128&logo=haskell&logoColor=e5dfd3" alt="GHC Contributor"></a>
  <a href="https://github.com/haskell/haskell-language-server/pulls?q=is%3Apr+author%3Asoulomoon+is%3Amerged"><img src="https://img.shields.io/badge/HLS-Collaborator-2b504e?style=flat-square&labelColor=1c2128&logo=haskell&logoColor=e5dfd3" alt="HLS Collaborator"></a>
  <a href="https://github.com/mlf-lang/mlf"><img src="https://img.shields.io/badge/MLF-mlf--lang%2Fmlf-786042?style=flat-square&labelColor=1c2128" alt="mlf-lang/mlf"></a>
  <a href="https://stackoverflow.com/users/5693521/soulomoon"><img src="https://img.shields.io/badge/Stack_Overflow-3f4854?style=flat-square&logo=stackoverflow&logoColor=e5dfd3" alt="Stack Overflow"></a>
  <a href="mailto:patrickwalesss@gmail.com"><img src="https://img.shields.io/badge/Email-374151?style=flat-square&logo=gmail&logoColor=e5dfd3" alt="Email"></a>
</p>

### Open-Source Footprint

- **[GHC & Haddock](https://github.com/ghc/ghc/commits?author=soulomoon)** — Typechecker, data family kind inference, `ExportableNamedDefaults`, interface rehydration, HPT / upsweep dependency isolation, and `HieFile` / `HieAst` indexing.
- **[Haskell Language Server](https://github.com/haskell/haskell-language-server/pulls?q=is%3Apr+author%3Asoulomoon+is%3Amerged)** — **Collaborator** · Semantic tokens, `hls-graph` incremental build engine, session loader reliability, and `ghcide` test infrastructure.
- **[haskell/lsp](https://github.com/haskell/lsp/pulls?q=is%3Apr+author%3Asoulomoon+is%3Amerged)** — Server shutdown lifecycle and structured `async` concurrency.
- **[hnix](https://github.com/haskell-nix/hnix/pulls?q=is%3Apr+author%3Asoulomoon+is%3Amerged) & [hie-bios](https://github.com/haskell/hie-bios/pulls?q=is%3Apr+author%3Asoulomoon+is%3Amerged)** — Nix builtins, parser & Darwin flakes support; Cabal dynamic component dependencies.

### Building Now — [mlf-lang/mlf](https://github.com/mlf-lang/mlf)

Hindley–Milner type inference reaches a fundamental ceiling at first-class, impredicative polymorphism: once types approach the expressiveness of System F, principal inference without pervasive annotations is traditionally lost. **MLF**—graphical second-order polymorphism—showed in theory that principal type inference can survive beyond Hindley–Milner by representing polymorphic types and binding constraints as graphs rather than trees, yet for nearly two decades it remained largely confined to academic papers.

**mlf** is an effort to bring that theory into practical reality: a self-hosting native programming language and toolchain built on a **Haskell 2010 surface baseline** (`eMLF → independently type-checked xMLF → LLVM IR`), aiming for genuinely competitive single-core compilation and runtime performance. Just as importantly, it explores how serious language infrastructure can be built through high-leverage AI collaboration when every stage is anchored by strong types and a small, independently verifiable core.
