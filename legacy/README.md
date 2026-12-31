# FrameSieve legacy reference

These files are verbatim copies from [suiji/Arborist](https://github.com/suiji/Arborist) at tag `legacy-final` (commit `0e1987c`), preserving their original relative paths. The originals remain in Arborist until Mark blesses the refactor; only then may they be deleted there.

This code is badly out of date: it predates the redesign of the whole ecosystem, much of which exists only in Mark's head and his notes. Treat it as read-only reference material, not as the target design. Do not modify these copies. New code goes in `core/`, not `legacy/`.

The assignment of legacy files to repositories was a proposed mapping made on 2026-12-25. The legacy code has upward dependencies. The following include edges (from that analysis) touch the files in this directory. Direction is includer → included; paths are original Arborist paths. "Residual" means the rest of the monolith, now continuing as Arborist. "No use found" was determined by identifier search, not by compiling.

The shared base utilities are copied here for reference because FrameSieve, the bottom of the dependency chain, was proposed as their home. **OPEN:** whether those utilities ultimately live in FrameSieve or in a separate base library.

R glue was excluded, notably the `deframeR/` directory (R-side deframing), which belongs with an R skin or legacy Rborist. `forest/bridge/samplerbridge.{cc,h}` is included because the mapping assigns it to FrameSieve; it is a language-neutral C++ front-end bridge, not R glue, and its future home remains OPEN.

## Dependencies recorded in the legacy code

### FrameSieve → HierWalker (must be removed for FrameSieve to be independent)

| Edge | Status |
|---|---|
| obs/samplenux.cc → obs/obs.h | **Real**: `SampleNux::setShifts` calls `Obs::setShifts(ctgBits, multBits)`, so the sampled-response packing configures the splitting-record packing. |
| obs/sampledobs.h → obs/obs.h | No use found. |
| obs/sampledobs.cc → frontier/indexset.h | No use found. |
| forest/sampler.cc → frontier/frontier.h | No use found. |

### FrameSieve → residual (must be removed or inverted)

| Edge | Status |
|---|---|
| forest/sampler.{cc,h} → forest/predict.h, forest/forest.h; forest/sampler.cc → obs/booster.h | **Real**: `Sampler` owns `unique_ptr<Predict> predict` ("Training, prediction only"), exposes `predictReg`/`predictCtg`, and calls `Booster::setEstimate`. |
| forest/bridge/samplerbridge.{cc,h} → forest/bridge/predictbridge.h, forestbridge.h | **Real**: `SamplerBridge::predictReg/predictCtg`, `getPredict`. |
| obs/sampledobs.{cc,h} → frontier/nodescorer.h; obs/sampledobs.cc → obs/booster.h | **Real**: `sampleRoot(frame, NodeScorer*)` calls `Booster::updateResidual`; `sampleObservations(NodeScorer*)`. |
| obs/predictorframe.{cc,h} → split/splitnux.h | **Real but thin**: `isFactor(const SplitNux&)` and `getFactorExtent(const SplitNux&)` only read `nux.getPredIdx()`. |
| forest/sampler.cc → obs/predictorframe.h; obs/response.cc → forest/predict.h, forest/quant.h, core/prng.h | No use found. |

### Group-level cycles

All three pairs are cyclic in the legacy code: FrameSieve → HierWalker, FrameSieve → residual, HierWalker → FrameSieve, HierWalker → residual, residual → FrameSieve, residual → HierWalker.

`core/prng.h` (shared base) declares the front-end callback `PRNG::rUnif`; whichever repository owns it inherits that callback contract.

MDL noise filtering, stochastic rounding of outcomes and association tests are intended FrameSieve functions with no counterpart in the legacy code.

## Files

"Lines" counts all lines; "non-blank" matches the counting used in the original mapping.

### FrameSieve (23 files, 4311 lines, 3184 non-blank)

| File | Original path | Lines | Non-blank |
|---|---|---:|---:|
| `legacy/deframe/block.h` | `deframe/block.h` | 309 | 248 |
| `legacy/deframe/rle.h` | `deframe/rle.h` | 79 | 58 |
| `legacy/deframe/rlecresc.cc` | `deframe/rlecresc.cc` | 102 | 84 |
| `legacy/deframe/rlecresc.h` | `deframe/rlecresc.h` | 320 | 239 |
| `legacy/deframe/rleframe.cc` | `deframe/rleframe.cc` | 127 | 106 |
| `legacy/deframe/rleframe.h` | `deframe/rleframe.h` | 192 | 147 |
| `legacy/deframe/valrank.h` | `deframe/valrank.h` | 149 | 107 |
| `legacy/obs/predictorframe.cc` | `obs/predictorframe.cc` | 168 | 135 |
| `legacy/obs/predictorframe.h` | `obs/predictorframe.h` | 353 | 247 |
| `legacy/obs/coproclayout.cc` | `obs/coproclayout.cc` | 25 | 18 |
| `legacy/forest/sampler.cc` | `forest/sampler.cc` | 358 | 292 |
| `legacy/forest/sampler.h` | `forest/sampler.h` | 384 | 266 |
| `legacy/forest/samplernux.cc` | `forest/samplernux.cc` | 43 | 34 |
| `legacy/forest/samplernux.h` | `forest/samplernux.h` | 105 | 76 |
| `legacy/obs/sampledobs.cc` | `obs/sampledobs.cc` | 188 | 141 |
| `legacy/obs/sampledobs.h` | `obs/sampledobs.h` | 368 | 249 |
| `legacy/obs/samplenux.cc` | `obs/samplenux.cc` | 66 | 49 |
| `legacy/obs/samplenux.h` | `obs/samplenux.h` | 145 | 102 |
| `legacy/obs/response.cc` | `obs/response.cc` | 94 | 68 |
| `legacy/obs/response.h` | `obs/response.h` | 178 | 114 |
| `legacy/core/sample.h` | `core/sample.h` | 247 | 191 |
| `legacy/forest/bridge/samplerbridge.cc` | `forest/bridge/samplerbridge.cc` | 154 | 110 |
| `legacy/forest/bridge/samplerbridge.h` | `forest/bridge/samplerbridge.h` | 157 | 103 |

### Shared base utilities (15 files, 1660 lines, 1192 non-blank)

| File | Original path | Lines | Non-blank |
|---|---|---:|---:|
| `legacy/core/typeparam.h` | `core/typeparam.h` | 152 | 108 |
| `legacy/core/bv.cc` | `core/bv.cc` | 116 | 88 |
| `legacy/core/bv.h` | `core/bv.h` | 447 | 316 |
| `legacy/core/ompthread.cc` | `core/ompthread.cc` | 50 | 34 |
| `legacy/core/ompthread.h` | `core/ompthread.h` | 56 | 40 |
| `legacy/core/util.h` | `core/util.h` | 40 | 30 |
| `legacy/core/jagged.h` | `core/jagged.h` | 220 | 164 |
| `legacy/core/idcount.h` | `core/idcount.h` | 52 | 33 |
| `legacy/core/sumcount.h` | `core/sumcount.h` | 136 | 95 |
| `legacy/core/bheap.h` | `core/bheap.h` | 192 | 149 |
| `legacy/core/coproc.cc` | `core/coproc.cc` | 26 | 18 |
| `legacy/core/coproc.h` | `core/coproc.h` | 44 | 30 |
| `legacy/core/fecore.cc` | `core/fecore.cc` | 37 | 24 |
| `legacy/core/fecore.h` | `core/fecore.h` | 53 | 36 |
| `legacy/core/prng.h` | `core/prng.h` | 39 | 27 |

Total: 38 legacy source files, 5971 lines, 4376 non-blank. The set is not self-contained and is not expected to compile on its own.

## Licence

The copied source files are Mozilla Public License 2.0, as stated in their headers. `legacy/core/LICENSE` is a verbatim copy of the identical `LICENSE` file present in each source directory. The licence of the new repository as a whole remains TBD.
