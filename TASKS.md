# FrameSieve starter tasks

Read `AGENTS.md` and `docs/concepts/framesieve-design.md` first. Submit each task as a separate commit or small set of commits. The headers in task 1 should be reviewed by Mark before tasks 2–4 are finalized; documentation tasks 5–7 can be done independently at any time.

All tasks: leave `legacy/` unchanged, write new code only under `core/`, add no build system or test framework (both TBD), and preserve MPL-2.0 notices on code derived from `legacy/`. Mark every unresolved choice with an `OPEN` comment.

## 1. Draft public C++20 headers for Frame, View and Sampler

- **Goal:** Declare draft interfaces in `core/include/` that HierWalker and Arborist could consume.
- **Inputs:** `docs/concepts/framesieve-design.md`; for reference only, `legacy/deframe/rleframe.h`, `legacy/obs/predictorframe.h`, `legacy/forest/sampler.h` and `legacy/core/typeparam.h`.
- **Acceptance criteria:**
  - `Frame` is immutable after construction and exposes row and predictor counts, semantic types, optional predictor `names`, frame-native predictor indices, and each factor's defining cardinality `K`, with unseen levels mapping to `K`.
  - `View` is a non-copying descriptor of a predictor subset, noise filter, observation subset and weights. It has no folding state and does not contain a Sampler.
  - `Sampler` is a separate type representing either an explicit index list or deterministic RNG instructions.
  - Interfaces only; no R or other front-end types; no include of anything outside this repository and the C++ standard library; camelCase throughout.
  - Each header compiles with `c++ -std=c++20 -fsyntax-only -Wall -Wextra`. The commit lists this check and any design choices made for the draft, each marked PROPOSED.
- **Do not decide:** ownership and lifetimes between Frame, View and Sampler (state any draft choice as provisional), hash algorithm, storage and mmap policy, weighting schemes, outcome placement, clustering or stratification.

## 2. Port numeric presorting and run-length encoding

- **Goal:** Port construction of the ranked, run-end-encoded Frame for numeric predictors into `core/`, without R glue.
- **Inputs:** Task 1 headers; `legacy/deframe/{block.h,rle.h,rlecresc.cc,rlecresc.h,rleframe.cc,rleframe.h,valrank.h}`; shared utilities in `legacy/core/`, especially `typeparam.h` and `ompthread.{cc,h}`.
- **Acceptance criteria:**
  - A language-neutral constructor builds ranked columns from arrays of numeric values, grouping columns by semantic type.
  - Port only the shared utilities actually needed, into new files, and list where each came from.
  - Equal values, missing values and empty or constant columns have documented behavior; say where this follows or differs from the legacy code.
  - The new files compile as C++20 with a direct compiler invocation, and a temporary standalone check verifies a few small cases. Report which checks ran.
- **Do not decide:** the on-disk Frame format, mmap policy, or the permanent home of shared utilities.

## 3. Add categorical predictors with defining cardinality

- **Goal:** Extend Frame construction to categorical predictors while preserving each factor's defining cardinality.
- **Inputs:** "Factor cardinality" in `docs/concepts/framesieve-design.md`; task 2; `legacy/obs/predictorframe.{cc,h}` (`factorTop`, `factorExtent`), `legacy/deframe/rlecresc.h` (`setFactor`), `legacy/core/bv.{cc,h}`.
- **Acceptance criteria:**
  - The caller supplies the defining cardinality `K` for each categorical predictor; the core does not infer it from a subset.
  - A subset that omits some defined levels still reports the same `K`, and defined levels keep the same indices.
  - A level not defined during training maps to `K`. Any categorical bit-vector sizing uses `K + 1` bits.
  - Invalid level codes are handled explicitly and documented.
  - Compilation and small checks are reported as in task 2.
- **Do not decide:** downstream routing of unseen categories beyond what the brief states, or how R, pandas, Arrow and Julia skins pass dictionaries.

## 4. Write the Sampler without prediction

- **Goal:** Implement the Sampler as pure sampling state, removing the legacy Sampler → Predict ownership.
- **Inputs:** Task 1 headers; `legacy/forest/sampler.{cc,h}`, `legacy/forest/samplernux.{cc,h}`, `legacy/core/sample.h`, `legacy/core/prng.h`, `legacy/obs/sampledobs.{cc,h}`; the edge list in `legacy/README.md`.
- **Acceptance criteria:**
  - The Sampler stores either an explicit index list (including multiplicities, if needed for bootstrap samples) or RNG instructions, and is passed separately from the View.
  - Document which legacy responsibilities are dropped or moved: `unique_ptr<Predict>`, `predictReg`/`predictCtg`, Booster and NodeScorer calls, and prediction methods of `SamplerBridge`.
  - Weights are read from the View, not stored as Sampler state.
  - No new file refers to prediction, trees, frontiers, scorers or boosters.
  - Explicit index lists are fully implemented. If RNG instructions cannot be implemented without choosing a PRNG, leave that part declared and marked OPEN.
- **Do not decide:** the PRNG, the hash algorithm or canonical hashing format, clustering, or where the outcome is stored.

## 5. Write a framework-neutral unit-test plan

- **Goal:** Create `docs/engine/test-plan.md` describing tests pending the choice of build system and test framework.
- **Inputs:** `docs/concepts/framesieve-design.md`, `AGENTS.md`, and whatever headers exist in `core/include/`.
- **Acceptance criteria:**
  - Each test case has a name, small concrete input data, and an expected result or invariant.
  - Cover numeric ties and missing values, semantic-type blocks, optional names, predictor and observation subsets, a factor subset with unobserved defining levels, several unseen levels all mapping to `K`, weights, explicit and deterministic sampling, and the non-copying behavior of Views.
  - List which cases depend on OPEN decisions.
  - No framework-specific test files.
- **Do not decide:** the build system or test framework.

## 6. Analyze why the copied legacy code no longer fits

- **Goal:** Write `docs/engine/legacy-dependency-notes.md`, a short inventory for Mark of what can be salvaged and what must be cut.
- **Inputs:** All of `legacy/`, especially `legacy/README.md`; `docs/concepts/framesieve-design.md`.
- **Acceptance criteria:**
  - Verify the listed upward edges that can be checked from the copied files, citing file and line, and report any discrepancy.
  - For each legacy file or group, mark salvage, rewrite or discard as a PROPOSED recommendation with a one-line reason.
  - Identify uses of the front-end callback `PRNG::rUnif`.
  - Change no code.
- **Do not decide:** whether `forest/bridge/samplerbridge` stays in FrameSieve, or the home of shared utilities.

## 7. Specify noise filtering and association screening as questions and options

- **Goal:** Write `docs/engine/filtering-and-screening-notes.md` collecting what is known about noise filtering and association screening, which have no legacy code.
- **Inputs:** "Noise filter and association screening" in `docs/concepts/framesieve-design.md`.
- **Acceptance criteria:**
  - Restate the intended behavior: MDL filtering of the outcome under a decibelage threshold with stochastic rounding; the shared precision contract across folds; association tests between predictors and filtered outcome, and possibly among predictors.
  - Give a clearly PROPOSED sketch of interfaces only, and a list of questions Mark needs to answer.
  - Cite only sources that are actually consulted; include no performance claims.
- **Do not decide:** algorithms, default thresholds, or whether screening occurs only at the root or also deeper in the tree.
