# Working in FrameSieve

## Ecosystem

The Arborist ecosystem is split across four public repositories under `suiji`. The dependency chain is **FrameSieve ← HierWalker ← Arborist** (each depends only on those to its left). FrameSieve (formerly RankSieve) is the bottom layer: immutable Frame, View, Sampler, noise filtering and association screening. HierWalker repartitions observations independently of where predicates come from, and supports prediction, validation and holdout scoring without the Trainer. Arborist continues the existing repository with splitting, tree building and algorithms. Packager is a standalone repository that generates cross-repository artifacts from a registry, recipes and a driver; the component repositories never depend on it.

## Scope and boundaries

FrameSieve owns the immutable Frame (ranked, run-length-encoded blocks grouped by semantic data type), the non-copying View, the separate Sampler, noise filtering and association screening. It must stand alone.

FrameSieve must **not** know about HierWalker, Arborist, trees, split selection, honesty, prediction or boosting, and its core must not know about any front-end language. Do not reproduce the upward dependencies listed in `legacy/README.md`.

## Layout

- `core/`: new C++20 code. Draft public headers go in `core/include/`.
- `skins/`: front ends for this repository, e.g. `skins/R/`, `skins/python/`, `skins/julia/`.
- `legacy/`: **read-only reference** copies from suiji/Arborist at tag `legacy-final` (see `legacy/README.md`). This code is badly out of date and has upward dependencies. New code goes in `core/`; never edit `legacy/`.
- `docs/concepts/framesieve-design.md`: current design brief. Read it first.
- `docs/adr/`: architecture decision records (shared `0001`, template `0000`).
- `scripts/`: repository-local build and test scripts (currently empty).
- `tests/`: tests (framework TBD).
- `extern/` and `out/`: git-ignored local dependencies and output.
- `TASKS.md`: starter tasks.
The default branch is `main`.

## Conventions

- Core language: **C++20** (DECIDED 2026-12-30). R recipes should declare `CXX_STD = CXX20` explicitly.
- Low-level core code uses camelCase (`camelHump`). Front-end skin entry points follow each host language's conventions: for example, `snake_case` in Python and Julia, and camelCase in R (`rfArb`, `gbmArb`).
- Each engine repository keeps its own skins under `skins/{R,python,julia,...}`. The core is language-neutral and must not depend on R, Python or Julia APIs.
- Rust is only being considered for low-level performance work later. Do not introduce it as a binding or control layer.
- Terminology: capitalized **Reconciler** means only the separate post-training component that stitches terminal nodes. **Fixup** is the post-training conversion of ranks to split values. **Deferred Scaffolding** is the current name for what was formerly called "deferred smoothing". **Groves** are invisible training-side batching placeholders, not first-class persisted objects.
- Older names: RankSieve → FrameSieve; Deframer → the Frame-producing part of FrameSieve.

## Licensing and bootstrap phase

This is the initial refactoring phase: work happens directly in this repository, and everything will later be back-ported to a private `.org` source of truth and re-derived by weave/tangle. For now these files are the source. Do not add "GENERATED - DO NOT EDIT" headers.

The licence of this new repository is TBD. Files under `legacy/` retain their MPL-2.0 notices.

## Design status

- **DECIDED**: settled by Mark.
- **PROPOSED**: a suggestion; may be drafted as such, but is not settled.
- **OPEN**: unresolved. Do not settle these on your own; leave a clearly marked question or offer alternatives.

See `docs/concepts/framesieve-design.md` (authoritative over the legacy code) and `docs/adr/`. If they conflict with your assumptions, ask Mark.

## Open decisions: do not settle these

- Build system and test framework.
- How skins link to the core: C ABI, C++ or vendored code (partially addressed by using the forest file as the contract for prediction).
- Licensing of the new repositories.
- Placement of ROADMAP across the repositories.
- Memory mapping: explicit user control or automatic (automatic read-only mmap with an I/O policy is PROPOSED); the Frame's binary storage format.
- Hash algorithm and canonical encoding for View and Sampler hashes.
- Folding, stratification and clustering details (cross-validation and hold-out are settled as an outer loop).
- Final ordering within the View (the current order is provisional), weighting schemes, and where the outcome is stored.
- The deterministic PRNG: front-end callback or engine-owned.
- Exact algorithms and defaults for noise filtering and association screening.
- Home of shared base utilities (FrameSieve is PROPOSED; a separate base library is the alternative).
- Ownership and lifetimes between FrameSieve and HierWalker.

## Build and test

TBD. The build system and test framework are not decided (CMake + Catch2 is only PROPOSED). Do not add build-system or test-framework files until Mark decides.

## Honesty

Do not invent performance numbers, benchmarks, citations or design decisions. Report only measurements you actually ran, with the conditions, and distinguish measured results from expectations. Say what you verified and what you did not.

## Workflow

- Mark works locally. Bitbucket is the working line; GitHub holds frozen snapshots ("freeze what works"), copied over occasionally, so it may lag Bitbucket by many commits and its commit hashes differ. Agents may start from either: say which one and which snapshot you started from, do not rely on hashes, and deliver changes as patches (`git format-patch`).
- Keep commits small and logical, and explain the rationale in commit messages.
- Code leaves Arborist by copying; the originals stay there until Mark blesses the result.
- Write new architecture decisions as draft ADRs marked Proposed, following `docs/adr/0000-template.md` (in FrameSieve, HierWalker and Packager). Only Mark accepts an ADR.
