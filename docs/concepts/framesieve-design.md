# FrameSieve design brief

Condensed on 2026-12-30 from Mark's design notes. The legacy code in `legacy/` is reference only and does not define this design. Much of the redesign still exists only in Mark's head and notes; absence from this brief means unspecified.

**Status labels:** **DECIDED** — Mark's current design (either explicitly marked DECIDED or recorded as his settling statement); **PROPOSED** — a suggestion or older intention not confirmed as current design; **OPEN** — unresolved, do not settle without Mark. Many source entries attributed to Mark carry no explicit label; those describing his current design are labeled DECIDED here. Dates are the dates of the source notes. Later dated entries override earlier ones.

## Scope

- **DECIDED (2026-12-27):** FrameSieve (formerly RankSieve; the older "Deframer" is the Frame-producing part) is the bottom layer: Frame, View, Sampler, noise filtering and association screening. Dependencies run FrameSieve ← HierWalker ← Arborist. FrameSieve knows nothing of HierWalker, Arborist, trees or front-end languages.
- **DECIDED (2026-12-26):** Honesty is a training construct and lives downstream from the View.

## Frame

- **DECIDED (2026-12-26):** The frozen Frame is immutable. It consists of on-disk/memory-mapped run-length-encoded (RLE) blocks grouped by semantic data type.
- **PROPOSED (detail from Mark's earlier notes, 2026-09-30; consistent with the current Frame):** One run-end-encoded vector per predictor, in ranked order and appended with ranks. Blocks are grouped by semantic type, not storage type. Ranked encoding enables stable repartitioning; grouping by semantic type gives locality to splitters specialized by type. This is why Arrow is not the internal representation; Arrow representations of an input data frame should nevertheless be supportable.
- **DECIDED (2026-12-26):** An optional `names` field enables database-style column subsetting. The core keeps frame-native integer predictor indices; skins can use `names` for projection and for prediction-time schema checks.
- **DECIDED (2026-12-26):** Forests use frame-native predictor indices, with width capped up front by FrameSieve's predictor count; unreferenced predictors are not compacted or remapped.
- **PROPOSED (2026-09-30):** Frame and Sampler can each stand alone.

### Factor cardinality

- **DECIDED (2026-12-27):** The Frame records each categorical predictor's *defining* cardinality `K` — the full number of levels (`nlevels` in R; the analogous dictionary length in pandas, Arrow or Julia). Do not infer it from the codes observed in the input subset or in a View. Downstream split bit-vectors and prediction size against this cardinality, so bit positions remain stable across folds and test sets.
- **DECIDED (2026-12-27):** Training-defined levels are `0 .. K-1`. At prediction time, every level not defined during training maps to the sentinel index `K`. Categorical split bit vectors have `K + 1` bits, keeping lookup branchless and deterministic for unseen categories.
- **Downstream routing, recorded for context (2026-12-27):** By default, training sets sentinel bit `K` randomly (0 or 1) per split, so predictions need no run-time randomness. The user option "trap-and-bail" exits at the nonterminal and reports that nonterminal's score. Nonterminal scores are not stored in the forest file by default; under trap-and-bail a dominator computation infers them from terminal data on demand.

### Storage, endianness and alignment

- **OPEN (2026-12-27):** Whether memory mapping is explicit for the user or handled underneath. **PROPOSED (2026-12-27):** automatic read-only mmap, with finalizers appropriate to each skin and an explicit `close()`, plus an I/O policy switch `auto | mmap | read` for network filesystems (`SIGBUS` risk), Windows file locking on unreleased handles, and small files where a buffered read is better. The original proposal wrote the ownership layer in Rust; Rust is now only under consideration for later low-level performance work.
- **PROPOSED (2026-12-27), recorded for the forest layout:** strictly little-endian on disk, swapping at compile-time-gated paths on big-endian hosts; pad every columnar array's file offset to 64 bytes so that a page-aligned mapping is 64-byte aligned; loading executes no code. Never blindly cast R `RAWSXP` (guaranteed only 8-byte alignment), Python `bytes` or Julia `Vector{UInt8}` to typed arrays; check alignment or copy into an aligned buffer. The source entry itself carries no status label.
- **OPEN:** The Frame's binary format, and whether the Frame uses the same on-disk layout rules as the forest file. No separate Frame format has been specified.

## View

- **DECIDED (2026-12-27):** View and Sampler are **separate parameters**. A View is the data snapshot over an immutable Frame: predictor section, noise filter, vertical (by-observation) section, and weights. A Sampler carries the sampling scheme for any sample-driven utility (training and others).
- **DECIDED (2026-12-26):** A View is a lightweight, non-copying, **pass-through descriptor**. It need not be instantiated or materialized: training uses it as a guide to construct its own internal splitting records and then sets Frame and View aside until the post-training fixup.
- **DECIDED (2026-12-26):** The View supports both predictor subsetting (columns) and vertical subsetting (observations) over the immutable Frame.
- **PROPOSED (2026-12-26; order recorded as provisional):** `predictor section > noise filter > vertical section`. Putting the noise filter before the vertical section gives folds and subsets the same precision contract; the prefix structure supports hashing and sharing across folds and runs.
- **DECIDED (2026-12-26, retained 2026-12-27):** The weighting scheme is part of the View. The weighting schemes themselves are **OPEN** (not specified).
- **DECIDED (2026-12-27):** Cross-validation and hold-out live in an outer loop that passes a different View per iteration. Neither View nor Sampler holds folding state.
- **OPEN (2026-12-26):** The design of folding, stratification and clustering remains TBD beyond that outer-loop separation.

## Sampler

- **DECIDED (2026-12-26):** A Sampler is either an explicit list of indices or deterministic RNG instructions (scheme/seed).
- **DECIDED (2026-12-27):** The Sampler is passed separately from the View and is not nested in it.
- **DECIDED (2026-12-26):** Cache a Sampler hash in the Forest header, so that HierWalker can verify the Sampler is intact and recover an omitted partition map safely, failing fast on mismatch.
- **DECIDED (2026-12-27, corollary of separating View and Sampler):** The Forest header caches hashes of **both** View and Sampler, and HierWalker verifies both before recovering an omitted partition map.
- **OPEN:** Hash algorithm, canonical encoding, and which fields are hashed.
- **PROPOSED (from Mark's earlier notes, 2026-09-30):** Support common sampling schemes such as bootstrapping, subsampling, clustering and stochastic sampling, with an optional compiled-in PRNG when the user requires reproducibility. Clustering and stratification placement is subject to the later open item above.
- **OPEN:** The outcome (response) was recorded by the Sampler in the earlier notes; the December notes do not restate where the outcome lives. The choice between a front-end PRNG callback (legacy `PRNG::rUnif`) and an engine-owned PRNG is also unspecified.
- **DECIDED (2026-12-27):** FrameSieve is independent of HierWalker and Arborist, so the new Sampler cannot retain the legacy ownership of prediction objects.

## Noise filter and association screening

- **DECIDED (2026-12-27):** Both are part of FrameSieve; the noise filter is part of the View (2026-12-26/27).
- **PROPOSED (Mark's earlier notes, 2026-09-30):** Filter the training outcome down to a minimum description length (MDL, the default noise filter), subject to a decibelage threshold. Stochastic rounding estimates the bit of least precision. The motivation is that, with more observations, exact splitting becomes more susceptible to noise-driven spurious splits.
- **PROPOSED (scope map, 2026-10-13):** The chosen noise level is a pre-agreed signal contract to which training conforms. The threshold does not mean that bits beyond it are intrinsically noisy; beyond it, signal cannot be distinguished from noise *given the other data*.
- **PROPOSED (2026-09-30):** Functional association tests pair predictors with the filtered outcome and rank features for split candidacy, at the root or deeper. Also proposed: functional association and mutual information among predictors, and Chatterjee's xi together with alias testing when there are very many predictors.
- **OPEN:** Exact algorithms, default thresholds and public interfaces for filtering and screening. No legacy code implements these.

## Superseded ideas

Briefly: on 2026-12-26 the View was tentatively treated as a sampled snapshot, and later that day as a container holding the Sampler. Both are superseded by the 2026-12-27 separation of View and Sampler. The earlier question of where to store a separate sampling record was resolved by caching hashes in the Forest header. Earlier notes that placed weights in the Sampler are superseded by weights in the View.

## Other open points

- **OPEN:** Data ownership and lifetimes across the FrameSieve ↔ HierWalker boundary.
- **OPEN (2026-12-30):** Whether HierWalker needs only FrameSieve headers or also compiled code; how repositories obtain each other's sources (a pinned dependency manifest is PROPOSED).
- **OPEN (2026-12-25):** Home of the shared base utilities: FrameSieve (PROPOSED) or a separate base library.
- **OPEN (2026-12-25):** Whether split ranks are retained alongside split values in the persisted forest. The post-training conversion of ranks to split values is called **fixup**.

## Legacy classes mapped to new concepts

All rows are **PROPOSED (2026-12-25 mapping; reinterpreted here for the current design)**. Paths are under `legacy/`.

| Legacy code | New concept | Notes |
|---|---|---|
| `deframe/block`, `rle`, `rlecresc`, `rleframe`, `valrank` | Frame construction | Ranked, run-length-encoded predictors in type blocks; the main salvage candidate for presorting and RLE. |
| `obs/predictorframe`, `obs/coproclayout` | Frame / ranked access through a View | Rank orderings, implicit and explicit ranks, missing ranks, factor extents. Drop its `SplitNux` dependency. |
| `forest/sampler`, `forest/samplernux`, `core/sample.h` | Sampler, with some View and weighting responsibilities | Legacy Sampler owns prediction objects; do not carry that over. Weights now belong to the View. |
| `obs/sampledobs` | Sampler applied together with a View | Per-tree sampled rank maps. Legacy calls into NodeScorer and Booster must not be carried over. The View itself is not materialized. |
| `obs/samplenux`, `obs/response` | Outcome and sampled-response encoding | Location of the outcome in the new design is OPEN. Legacy SampleNux configures HierWalker's packing; cut that edge. |
| `forest/bridge/samplerbridge` | Possibly a skin-facing wrapper | Front-end wrapper; its placement remains OPEN. |
| `core/` shared utilities (`typeparam`, `bv`, `prng`, `ompthread`, ...) | Shared base | Final home OPEN. |
| none | Noise filter, association screening, optional `names` | Write fresh. |
