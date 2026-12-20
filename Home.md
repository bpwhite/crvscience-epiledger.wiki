# EpiLedger (`crvscience-epiledger` v2.0.0)

> CRV Science open-source EpiLedger repository.

## Quick Links & Mirrors
- **CRV Science Portal**: https://crvscience.com/apps
- **GitHub**: https://github.com/bpwhite/crvscience-epiledger
- **Codeberg Mirror**: https://codeberg.org/crvscience/crvscience-epiledger
- **GitLab Mirror**: https://gitlab.com/bpcwhite/crvscience-epiledger
- **SourceForge Mirror**: https://sourceforge.net/p/crv-science-apps/code/ci/crvscience-epiledger/tree/
- **SourceForge Releases (Files)**: https://sourceforge.net/projects/crv-science-apps/files/

## Documentation Guides
- [[Architecture & Validation|Architecture-and-Validation]]
- [[Scientific Methods|Scientific-Methods]] (`docs/SCIENTIFIC_METHODS.md`)
- [[User Guide|User-Guide]] (`docs/USER_GUIDE.md`)

## Clone Commands
```bash
# GitHub
git clone https://github.com/bpwhite/crvscience-epiledger.git

# Codeberg
git clone https://codeberg.org/crvscience/crvscience-epiledger.git

# GitLab
git clone https://gitlab.com/bpcwhite/crvscience-epiledger.git

# SourceForge
git clone https://git.code.sf.net/p/crv-science-apps/code -b crvscience-epiledger
```

## Documentation Overview

# EpiLedger (`epiledger-rs` v2.0.0) — Native Rust Public Health Informatics Workbench

![EpiLedger Headless Workbench](validation/headless_screenshot.png)

Pure-Rust, local-first public health surveillance, differential-privacy governance, forecast evaluation, privacy-preserving clinical record linkage (`PPRL`), environmental biostatistics, sero-epidemiology, `CLSI M39` antimicrobial resistance, wastewater `SNV` deconvolution, superspreading network analytics, and phylodynamic genomics workbench.

Ships with **three execution interfaces** in a single `epiledger` binary:
1. **16-Tab Native `wgpu`/`egui` Desktop Workstation** (`epiledger` or `epiledger gui`)
2. **8-Screen Headless `ratatui` + `crossterm` SSH Terminal UI** (`epiledger tui`)
3. **Batch CLI (`46` subcommands)** + zero-JS HTML5/SVG Situation Report (`SitRep`) exporter

## Workspace Crate Architecture (5 Crates)

| Crate | Path | Key Capabilities |
| :--- | :--- | :--- |
| `epi-core` | `crates/epi-core` | `#![forbid(unsafe_code)]` core safety; CDC `MmwrWeek` calendar math, `SuppressionPolicy::NchsWonderLe9` (`<=9`) masking (`CellValue`), SNOMED-CT/ICD-10/LOINC enums, embedded CDC US Measles & State Pertussis baselines |
| `epi-store` | `crates/epi-store` | `#![forbid(unsafe_code)]` core safety; bundled SQLite WAL (`EpiStore`), CSPRNG-keyed HMAC-SHA256 Discrete Laplace ($\varepsilon$-DP) & Canonne–Kamath–Steinke Discrete Gaussian ($\rho$-zCDP) with $\rho = \varepsilon^2 / 2$ accounting and per-row `zcdp_delta` persistence, tamper-evident SHA-256 hash chain, and hash-blocked 512-bit Bloom PPRL |
| `epi-ingest` | `crates/epi-ingest` | `#![forbid(unsafe_code)]` core safety; CDC SODA (`NNDSS`, `NWSS`), CMU Delphi FluView, openFDA FAERS, WHO GHO OData, HL7 v2.5.1 ELR, deterministic NSSP ESSENCE `NegEx`, HL7 FHIR R4, GeoJSON, and pure-Rust SAS Transport v5 (`.XPT`) `IBM370` decoder |
| `epi-analytics` | `crates/epi-analytics` | `#![forbid(unsafe_code)]` core safety; Cori (2013) shifted triangular-tent $R_t$ + daily EM disaggregation, joint reporting-delay-adjusted $R_t$ / Gamma posterior $P(R_t > 1)$ / log-linear growth rate $r(t)$ / doubling-halving time $T_d$, multi-jurisdiction DP $R_t$ & surge comparative risk digest (`JSON`/`CSV`), Farrington/EARS aberration detection + 4-method consensus (`Farrington + EARS C1/C2/C3` escalation tiers & Jaccard concordance), right-truncation delay nowcasting, scoped-parallel RK4 + Binomial tau-leaping SEIR/SEIRS (`reported <= true_weekly_infections`) + analytical herd-immunity deficit ($p_c$, $c^*$, SEIR eigenvalue $r_0$) & 0–60% NPI intervention frontier, $K=11$ WIS ensembles + Diebold–Mariano HAC skill & 10-bin PIT uniformity calibration audit, Lloyd-Smith $k$ MLE + 2005/2013 branching-process extinction, Blumberg final cluster-size PMF & targeted vs. population-wide control frontier, Freyja $L_1$ wastewater demixing, `CLSI M39` antibiograms + WHO AWaRe (2023) stewardship & Hebert/Bielicki Bayesian Beta-Binomial `WISCA` syndromic combination antibiogram audit (`JSON`/`CSV`), 3-source CRC, Nishiura cCFR, Gasparrini DLNM, EuroMOMO, Kulldorff spatial scan, NHANES survey variance, FAERS PRR/ROR/IC |
| `epi-app` | `crates/epi-app` | `#![deny(unsafe_code)]` binary crate (`#[allow(unsafe_code)]` strictly scoped to Win32 `AttachConsole`); 16-tab `egui`/`egui_plot` desktop app (responsive perceptual US cartogram, shaded 95% CrI $R_t$ & delay-adjusted growth bands, 4-method aberration consensus scorecard, Diebold–Mariano HAC & 10-bin PIT forecast calibration scorecard, WHO AWaRe & WISCA syndromic empiric regimen scorecard, keyboard-navigable `Ctrl+K` Command Palette with `ArrowUp`/`ArrowDown`/`Enter`, SEIR intervention frontier, superspreading control frontier & WISCA stewardship exports, debounced SEIR sliders, lazy Tab 12 PPRL benchmark, multi-jurisdiction DP risk digest), 8-screen `ratatui` TUI, SitRep HTML/SVG export, and `46`-subcommand CLI |

## Controls & Keyboard Hotkeys (GUI)

| Shortcut / Control | Action | Scope / Notes |
| :--- | :--- | :--- |
| `Alt+1` – `Alt+5` | Switch to Domain Pillars 1–5 | Opens first sub-tab of selected pillar |
| `Ctrl+Tab` / `Ctrl+Shift+Tab` | Cycle forward / backward across all 16 sub-tabs | Wraps across all 5 pillars |
| `Ctrl+K` | Open modal fuzzy Command Palette (`ArrowUp`/`ArrowDown`/`Enter`) across all 16 modules, cohorts, privacy masks & exports | Global modal |
| `Ctrl+F` | Focus inline `Search` bar (`Enter` jumps to match) | Global top bar |
| `F1` | Toggle About EpiLedger modal | Global |
| `Escape` | Close About modal, then clear global search | Global |
| `NCHS <=9 Mask` checkbox | Enforce `SuppressionPolicy::NchsWonderLe9` | Masks `1..=9` cases & rates across plots, cartogram tiles (`*` + hatching), tooltips, state inspector, and LLR table |
| SEIR / Nowcast Sliders | Tune delay, $R_0$, immunity, contact reduction, horizon | Debounced on `drag_stopped()` / `lost_focus()` |
| Cartogram Tile Click / Hover | Inspect jurisdiction & view NCHS-safe tooltip | Responsive 12×8 US state + DC grid with perceptual colorbar |

## Representative CLI Commands & Flags

| Command | Arguments / Flags | Description |
| :--- | :--- | :--- |
| `epiledger` / `gui` | `--screenshot <OUT.png> [--screenshot-view <1\|2\|3>]` | Launch 16-tab desktop GUI or capture offscreen GPU PNG |
| `tui` | `EPILEDGER_DB=<path>` env var | Launch 8-screen headless `ratatui` SSH terminal UI |
| `vintages` / `analyze` | `[vintage_id]` | List SQLite vintages; run Cori $R_t$ & Farrington GLM |
| `aberration-consensus` | `[vid] [z_alpha] [json] [csv]` | 4-method Farrington + EARS C1/C2/C3 consensus tier & Jaccard concordance export |
| `rt-growth` | `[vid] [delay_wk] [json] [csv]` | Delay-adjusted Cori $R_t$, $P(R_t > 1)$, growth rate $r(t)$ & doubling time $T_d$ |
| `nowcast` / `seir-forecast` / `seir-frontier` | `[vid] [delay_wk]` / `[vid] [wk] [n]` / `[vid] [wk] [json] [csv]` | Right-truncation nowcast, Binomial SEIR forecast & herd-immunity / 0–60% NPI intervention frontier |
| `backtest-wis` / `forecast-audit` | `[vid] [horizon] [origins]` / `[vid] [h] [orig] [json] [csv]` | $K=11$ WIS ensemble & Diebold–Mariano HAC skill + 10-bin PIT calibration audit |
| `export-sitrep` | `[vid] [out.html] [mask]` | Standalone zero-JS HTML5/SVG Situation Report |
| `dp-release` / `dp-risk-digest` | `[vid] [eps] [cap] [out.csv]` / `[campaign] [eps] [json] [csv]` | CSPRNG Discrete Laplace release & multi-jurisdiction DP $R_t$ + ICU surge comparative risk digest |
| `audit-verify` | `[limit]` | SHA-256 tamper-evident audit chain verification |
| `pprl-bench` / `pprl-link` | `[num_patients] [blocked\|cartesian]` / `[dice] [days]` | LSH + Birth-Year blocked PPRL & Fellegi–Sunter EM |
| `offspring-k` / `superspreading-control` / `contact-network` | `[csv\|builtin] [all\|ztnb]` / `[csv\|builtin] [all\|ztnb] [json] [csv]` / `[csv\|builtin] [out.dot]` | Negative Binomial $k$ MLE, Lloyd-Smith (2005) extinction / cluster-size / targeted-control frontier & bipartite contact networks |
| `wastewater-demix` / `antibiogram` / `wisca-stewardship` | `[snv.csv\|builtin] [log2\|sqrt]` / `[amr.csv\|builtin] [dedup\|raw]` / `[csv\|builtin] [dedup\|raw] [u] [spec] [tgt%] [json] [csv]` | Freyja $L_1$ SNV deconvolution, CLSI M39 antibiograms & WHO AWaRe / Bayesian Beta-Binomial WISCA syndromic empiric therapy coverage audit |
| `fetch-nndss` / `fetch-nwss` / `fetch-delphi` / `fetch-faers` / `fetch-who` | Provider query arguments | Keyless live surveillance ingestion with SQLite cache |

Run `epiledger --help` for all 46 CLI subcommands.

## Build, Tests & Headless Validation

```bash
cargo test --workspace --release   # 76 tests passing across all 5 crates + headless validation
cargo run --release -p epi-app
cargo run --release -p epi-app -- tui
cargo test -p epi-analytics --test headless_validation -- --nocapture
```

Observed headless validation telemetry ([`validation/epiledger_validation_summary.json`](validation/epiledger_validation_summary.json)):
- **T1 (`t1_discrete_laplace_dp_cell_suppression_and_hash_chain_tamper_verification`)**: 253 weekly points (`cdc_measles_2022_2026_v1`), 90 NCHS-suppressed small cells, Discrete Laplace $\varepsilon = 0.75$ ($\alpha = 0.4724$, analytical RMSE $1.8421$, empirical MAE $0.9723$, empirical RMSE $1.6078$), budget cap `2.0` enforcement, and SHA-256 audit tamper detection at `seq_no = 1`.
- **T2 (`t2_bloom_pprl_blocking_and_essence_negex_classification`)**: 80 perturbed records across 40 entities, $91.77\%$ pair pruning via hash blocking ($260$ vs $3{,}160$ Cartesian pairs, $P = R = F_1 = 1.0$), and $100\%$ NSSP ESSENCE `NegEx` negation specificity across 8 negative controls ($37$ negations blocked).
- **T3 (`t3_cori_rt_and_freyja_wastewater_deconvolution`)**: 129 valid Measles $R_t$ weeks (peak mean $4.72$, terminal $0.72$), daily-EM disaggregation on 8-week respiratory ILI, and Freyja $L_1$ wastewater deconvolution across 10 samples (`JN.1`, `KP.2`, `KP.3.1.1`, `XEC`) with weighted $L_1$ loss `0.00765` and `0.0` simplex deviation.

## Documentation & Preprint

- [`docs/USER_GUIDE.md`](docs/USER_GUIDE.md) — Complete 5-pillar / 16-tab manual, keyboard navigation, NCHS masking workflows, and CLI recipes.
- [`docs/SCIENTIFIC_METHODS.md`](docs/SCIENTIFIC_METHODS.md) — Mathematical reference for CSPRNG DP / zCDP composition ($\rho = \varepsilon^2 / 2$), Cori (2013) triangular SI integration, Binomial SEIR reporting, and statistical models.
- [`docs/epiledger_v2_user_guide.pdf`](docs/epiledger_v2_user_guide.pdf) — Printable v2.0 PDF guide.
- **CRV Science Apps Hub**: <https://crvscience.com/apps>
- **Preprint (`APP-PREPRINT-06`)**: [EpiLedger: Differentially Private Public Health Surveillance, Bloom-Filter Record Linkage, and Renewal Rt Estimation](https://crvscience.com/apps/preprints/epiledger-differential-privacy-epidemiology)
- **Concept DOI**: [`10.5281/zenodo.24222382`](https://doi.org/10.5281/zenodo.24222382)

See [`CITATION.cff`](CITATION.cff) for machine-readable citation metadata.

## Citation (`CITATION.cff`)
```yaml
cff-version: 1.2.0
message: "If you use EpiLedger in your research, please cite the software and its CRV Science Apps preprint below."
title: "EpiLedger"
version: "2.0.0"
date-released: "2026-11-14"
doi: "10.5281/zenodo.24222382"
identifiers:
  - type: doi
    value: "10.5281/zenodo.24222382"
    description: "Zenodo Concept DOI for CRV Science Apps Preprint APP-PREPRINT-06"
license: "GPL-3.0-or-later"
repository-code: "https://github.com/bpwhite/crvscience-epiledger"
url: "https://crvscience.com/apps"
authors:
  - family-names: "White"
    given-names: "Bryan P."
    affiliation: "CRV Science Labs"
    orcid: "https://orcid.org/0000-0003-4191-3511"
keywords:
  - differential-privacy
  - public-health-surveillance
  - privacy-preserving-record-linkage
  - bloom-filter
  - effective-reproduction-number
  - wastewater-epidemiology
  - rust
preferred-citation:
  type: article
  title: "EpiLedger: Privacy-Safe Disease Tracking, Clinical Text Screening, and Outbreak Monitoring"
  authors:
    - family-names: "White"
      given-names: "Bryan P."
      affiliation: "CRV Science Labs"
      orcid: "https://orcid.org/0000-0003-4191-3511"
  doi: "10.5281/zenodo.24222382"
  url: "https://crvscience.com/apps/preprints/epiledger-differential-privacy-epidemiology"
  collection-title: "CRV Science Apps Preprints"
  year: 2026
  notes: "APP-PREPRINT-06"
references:
  - type: article
    title: "The CRV Science App Network: Twenty Open-Source Rust Programs for Science, Data, and Simulation"
    authors:
      - family-names: "White"
        given-names: "Bryan P."
        affiliation: "CRV Science Labs"
        orcid: "https://orcid.org/0000-0003-4191-3511"
    year: 2026
    journal: "CRV Science Apps Preprints"
    doi: "10.5281/zenodo.24222398"
    url: "https://crvscience.com/apps/preprints/crv-science-public-apps-network"
    notes: "Preprint ID: APP-PREPRINT-01 (CRV Science Open-Source Apps Network Overview)"
```
