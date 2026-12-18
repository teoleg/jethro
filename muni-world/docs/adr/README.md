# muni-world — Architecture Decision Records

muni-world keeps its **own** ADR flow, separate from jethro's `docs/adr/`. Same rules: any
architecturally significant choice (hard to reverse, cross-service, cost/latency, constrains future work)
gets an ADR here **before** implementation; accepted ADRs are settled and superseded, never edited in place.

## Index

| ADR | Title | Status |
|-----|-------|--------|
| [0001](0001-muni-world-independent-jar.md) | muni-world is an independent jar reusing jethro's shared libraries | Accepted |
| [0002](0002-mission-scope-and-phasing.md) | Mission, scope, and phase order — a muni analytics platform, data first | Accepted |
| [0003](0003-source-taxonomy-and-registry.md) | Source taxonomy and the source registry | Accepted |
| [0004](0004-ingestion-architecture.md) | Ingestion architecture — connectors, polite scraping, landing→parse→normalise | Accepted |
| [0005](0005-raw-landing-and-provenance.md) | Immutable raw landing zone and end-to-end provenance | Accepted |
| [0006](0006-canonical-postgres-schema.md) | Canonical Postgres schema for the municipal domain | Accepted |
| [0007](0007-identifiers-and-entity-resolution.md) | Identifiers and entity resolution | Accepted |
| [0008](0008-legal-compliance-and-polite-crawling.md) | Legal, compliance, and polite-crawling policy | Accepted |
| [0009](0009-scheduling-change-detection-refresh.md) | Scheduling, change detection, and incremental refresh | Accepted |
| [0010](0010-document-extraction-pipeline.md) | Document extraction pipeline (official statements, ACFRs, disclosures) | Accepted |
| [0011](0011-data-quality-coverage-and-quarantine.md) | Data quality, coverage metrics, and quarantine | Accepted |
| [0012](0012-claude-assisted-analysis-and-prompt-library.md) | Claude-assisted analysis and the muni prompt library | Accepted |
| [0013](0013-lmdb-btree-search-index.md) | LMDB B-tree search-index layer (derived, ordered-key search) | Accepted |
| [0014](0014-broadcast-audio-capture-and-transcription.md) | Broadcast-audio capture and transcription as a soft-signal source | Accepted |
| [0015](0015-emma-official-statement-term-extraction.md) | EMMA Official Statement term extraction — the flagship data pipeline | Accepted |
| [0016](0016-fund-holdings-nport-cusip-source.md) | SEC N-PORT fund holdings as the bulk CUSIP source | Accepted |
| [0017](0017-benchmark-curve-and-rate-volatility.md) | Benchmark curve and rate volatility from free official sources | Accepted |
| [0018](0018-bdt-lattice-and-oas.md) | BDT lattice and the first OAS calculation | Accepted |
| [0019](0019-quantlib-as-validation-oracle.md) | QuantLib as the validation oracle; own engine stays the runtime | Accepted |
| [0020](0020-benchmark-curve-validation.md) | Benchmark curve validation and the assumption ledger | Accepted |
| 0021 | *(reserved — AWS deployment, on the unmerged `claude/muni-world-aws-deploy` branch)* | — |
| [0022](0022-mobile-access-as-pwa.md) | Mobile access as an installable PWA over the existing pages | **Proposed** |

## Reading order

ADR-0002 sets the **mission** (Kalotay-inspired muni analytics; **data first**; NY → NJ → PA). The data
platform then reads as one arc: **what** to collect (0003 sources) → **how** (0004 ingestion, 0008 legal
/polite crawling, 0009 scheduling) → **where it lands** (0005 raw+provenance, 0006 canonical schema) →
**making it coherent** (0007 identity, 0010 document extraction — realized concretely and promoted to a
**key goal** for EMMA Official Statements in **0015**, the flagship term-extraction pipeline; 0011
quality/coverage). **0012** adds the
**Claude-assisted analysis layer + prompt library** (`../../prompts/`) that reasons over the collected data
under jethro's AI guardrails. Analytics (OAS on callable munis) is the deferred north star — the data model
in 0006 is built to serve it, and 0012 governs the LLM assistance around it. **0014** adds a new source
**modality** — broadcast-audio capture + local transcription — feeding the same pipeline as a *soft signal*:
a transcript is a **lead to verify**, never a number (invariant 7 / ADR-0011 inherited).

**0017** closes the last gap between *data* and *analytics*: the benchmark curve and the rate volatility a lattice needs, which no Official Statement can supply because they are properties of the market, not of a bond. Both come from ONE free official file — the Federal Reserve's own daily zero-coupon Treasury curve (GSW / FEDS 2006-28) — so the paid AAA-muni curve and the paid implied-vol surface are both routed around: the curve is ingested, the volatility is **measured** from its history rather than assumed, and OAS is reported across a p10/p50/p90 vol band so the assumption is never hidden inside a single number.

**0018** is the arrival: the BDT lattice + OAS solver the whole data platform was built to feed — calibrated exactly to the 0017 curve as-of each price's own date, σ entering as the measured band, refusal a first-class output, and the taxable-Treasury basis stated on every number until the muni-ratio leg is measurable.

**0019** anchors trust externally: QuantLib's C++ engines (via the official binding, offline) generate
committed reference prices that CI replays against our engine — bullets agree to ~1e-13, callables within
~½bp of OAS — while the runtime stays pure Java, line-for-line traceable to the book. **0020** closes the
loop the owner demanded while reading Kalotay: every benchmark-curve day is *validated* before storage
(reprices its own published zeros; no negative implied forwards; plausibility band) with failures
quarantined; the OAS path enforces curve staleness and re-checks sanity; and every result carries an
**assumption ledger** (`assumptions[]` / `assumptionFree`, `?strict=true` refuses rather than assumes).
The registry of every constant — mathematics vs cited convention vs judgement call — lives in
[`../model-assumptions.md`](../model-assumptions.md).
