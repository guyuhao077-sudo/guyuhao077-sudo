# Gu Yuhao — Quantitative Research & Financial Systems Engineering

**Live Flagship Lab v9 (42 Systems · 5 Desks · 6-Station Trade Lifecycle Bus · PIT Crisis Clock · C11 WASM · Offline PWA):** [guyuhao077-sudo.github.io](https://guyuhao077-sudo.github.io/) · **BM25 Guide & 10-Stage Arena:** [Interactive Challenge](https://guyuhao077-sudo.github.io/33-quant-guide-arena/quant_guide_arena.html) · **30s Portfolio CV:** [PDF-Ready Overview](https://guyuhao077-sudo.github.io/29-portfolio-cv/portfolio_cv.html) · **OSS Matrix:** [backtest-pit-doctor](https://github.com/guyuhao077-sudo/backtest-pit-doctor) · [rust-lob-avellaneda-stoikov](https://github.com/guyuhao077-sudo/rust-lob-avellaneda-stoikov) · [whole-share-milp](https://github.com/guyuhao077-sudo/whole-share-milp)

Deterministic financial engines, strict point-in-time backtesting hygiene, market microstructure simulation, optimal execution, extreme-value tail risk, and portfolio optimization — built with bit-exact cross-language verification and zero external CDN dependencies.

---

## Flagship Interactive Engineering Lab (`guyuhao077-sudo.github.io`)

| # | Module | Verified Engineering Benchmarks & Scope |
| :- | :--- | :--- |
| 01 | [**Flagship Swiss Editorial + WebGL2 3D SVI Volatility Surface**](https://guyuhao077-sudo.github.io/) | Raw WebGL2 shader Gatheral SVI surface, interactive skew/smile calibration, zero-CDN static architecture |
| 02 | [**Rust + C11 WebAssembly LOB & Avellaneda–Stoikov Market Maker**](https://guyuhao077-sudo.github.io/14-lob-market-maker/lob_simulator.html) | `8.9 KB` zero-dep LLVM-18 C11 `.wasm` SoA engine + 3-way `Rust CI ≡ C11 WASM ≡ JS` canonical integer fill-tape SHA-256 seal + linear-memory hex inspector + VPIN/Kyle-λ |
| 03 | [**Almgren–Chriss Optimal Execution & Order Slicing Lab**](https://guyuhao077-sudo.github.io/17-almgren-chriss-execution/execution_lab.html) | `TWAP / VWAP / POV / AC` trajectory & efficient-frontier PK, `1.14e-13` Python–JS solver parity |
| 04 | [**Backtest PIT Doctor — AST Lookahead Linter & DSR/MinTRL Studio**](https://guyuhao077-sudo.github.io/15-pit-doctor-oss/pit_doctor_studio.html) | `20/20` adversarial lookahead benchmark (`F1 1.000`), Bailey–López de Prado DSR/MinTRL `5.55e-17` parity |
| 05 | [**Whole-Share MILP Optimizer & 5-Sleeve Exact ERC**](https://guyuhao077-sudo.github.io/16-portfolio-optimizer/portfolio_optimizer.html) | `$25K` whole-share cash drag `19.59% -> 0.01%`, exact 5-sleeve Equal Risk Contribution on Pre-2020 historical data |
| 06 | [**Institutional EVT Macro Risk Overlay, Brinson Attribution & Essays (Vol. I–XII)**](https://guyuhao077-sudo.github.io/18-evt-macro-risk-engine/evt_risk_lab.html) | POT-GPD tail risk ([EVT Lab](https://guyuhao077-sudo.github.io/18-evt-macro-risk-engine/evt_risk_lab.html)), Brinson–Fachler & Perold shortfall ([Attribution Lab](https://guyuhao077-sudo.github.io/19-attribution-shortfall-lab/attribution_lab.html)), and 12 interactive essays ([Vol. I–XII](https://guyuhao077-sudo.github.io/20-technical-essays/essays.html)) |
| 07 | [**Dynamic Delta-Hedging, Gamma Scalping & SVI No-Arbitrage Lab**](https://guyuhao077-sudo.github.io/21-dynamic-delta-hedging/delta_hedging_lab.html) | 200-path MC (`Delta-Band` cuts std `-19%` & rebals `-29%`), Durrleman butterfly & calendar arb, `6.57e-14` parity |
| 08 | [**Cross-Sectional Factor Diagnostics & Barra Constrained Convex QP**](https://guyuhao077-sudo.github.io/22-factor-barra-optimizer/factor_barra_lab.html) | 52 Pre-2020 US stocks × 7 sectors, Q1–Q5 RankIC decay, real-time ADMM Beta/Sector-neutral L1 QP (`4.04e-09` vs SciPy) |
| 09 | [**CPCV Overfitting Probability (PBO), Causal HMM & Dirty-Data Traps**](https://guyuhao077-sudo.github.io/23-cpcv-hmm-validation/cpcv_hmm_lab.html) | `C(S,S/2)` purged PBO, strict `t-1` causal HMM (`Δ=0.0` vs leaky `+31d` cheat), survivorship/SEC restatement forensics |
| 10 | [**Pre-Trade Risk Firewall, Reg-T Margin Cliff & T+1 Three-Way Recon**](https://guyuhao077-sudo.github.io/24-pretrade-risk-recon/risk_firewall_lab.html) | 7-gate order firewall + Kill-Switch, exact Reg-T vs Portfolio Margin liquidation cliff (`5.55e-17`), 3-way T+1 break finder |
| 11 | [**Fixed Income · NSS Yield Curve, KRD, Carry/Roll-Down & 60/40 Stress**](https://guyuhao077-sudo.github.io/25-fixed-income-yield-curve/yield_curve_lab.html) | Exact KRD sum (`5.7e-6`), Carry+Roll (`6.9e-18`), Pre-2020 `SPY/TLT` `-0.43 -> +0.45` Double-Kill stress (`3.98e-13` parity) |
| 12 | [**Statistical Arbitrage · Cointegration (OU) & Causal `t-1` Kalman Pairs**](https://guyuhao077-sudo.github.io/26-stat-arb-kalman-pairs/stat_arb_lab.html) | 6 real Pre-2020 pairs (`IWM/MDY` 1% coint, `HON/GE` breakdown), strict `t-1` Kalman (`Δ=0.0`), stress SL `-81.8% -> -4.3%` |
| 13 | [**Commodities Futures Roll Yield & Cross-Asset CTA Trend (TSMOM)**](https://guyuhao077-sudo.github.io/27-commodities-cta-trend/commodities_cta_lab.html) | WTI contango `-18.2%/yr` roll bleed (`1.11e-16` err), causal `t-1` CTA 2008 Crisis Alpha `+20.01%` (`4.55e-13` parity) |
| 14 | [**FinML Anti-Leakage · Triple-Barrier, Meta-Labeling & Purged K-Fold**](https://guyuhao077-sudo.github.io/28-finml-triple-barrier/finml_lab.html) | Zero-overlap Purged CV (`0.798 -> 0.507` leak caught), Clustered MDA vs `-67%` substitution collapse (`8.88e-16` parity) |
| 15 | [**FIX 4.2 / SBE Binary Wire Protocol & Lock-Free SPSC Latency Lab**](https://guyuhao077-sudo.github.io/30-fix-sbe-low-latency/fix_latency_lab.html) | Byte-exact FIX Tag 9/10 vs 40B SBE (`4.45×` smaller), 64B MESI false-sharing vs padded SPSC (`3.01 µs` vs `875 µs` P99.99) |
| 16 | [**Crypto/FX Triangular Arbitrage & Bellman–Ford Negative-Cycle Lab**](https://guyuhao077-sudo.github.io/31-triangular-arb-bellman-ford/triangular_arb_lab.html) | 6 currencies × 13 live Coinbase WSS pairs (70 cycles), `-ln(r)` proof & fee/latency drag waterfall (`1.78e-15` parity) |
| 17 | [**News Sentiment Event Shock & SEC `16:00 ET` Layer-3 No-New-Buy Risk**](https://guyuhao077-sudo.github.io/32-news-pit-risk-layer/news_pit_lab.html) | Strict `15:59` vs `16:01 ET` cutoff (`_perturb_after = 0.0`), 20d clustering (`64` clusters), 5-Gate Charter (`0.00e+00` parity) |
| 18 | [**Autocallable Snowball, Heston Stoch-Vol & American Put LSM (Workers)**](https://guyuhao077-sudo.github.io/34-exotic-snowball-heston-lsm/exotic_snowball_lab.html) | Zero-CDN multi-core Blob Web Workers (`50k` paths in `~108 ms`), Snowball Gamma flip, LSM `S*(t)` (`2.73e-11` parity) |
| 19 | [**DeFi Uniswap v3 Concentrated Liquidity (LVR) & Perp Funding Arbitrage**](https://guyuhao077-sudo.github.io/35-defi-amm-perp-funding/defi_perp_lab.html) | Exact v3 inventory & `LVR = (σ²/8)·E` narrow-range trap vs CLOB, 8h funding carry & wick liquidation (`0.00e+00` parity) |
| 20 | [**BM25 Quant Knowledge Guide, 10-Stage Arena & Trading Floor Wall**](https://guyuhao077-sudo.github.io/33-quant-guide-arena/quant_guide_arena.html) | Sub-ms bilingual BM25 across 42 systems + 12 essays + 10 interactive math puzzles ([Arena](https://guyuhao077-sudo.github.io/33-quant-guide-arena/quant_guide_arena.html)) & fullscreen 6-exchange command wall ([Floor Wall](https://guyuhao077-sudo.github.io/36-trading-floor-wall/trading_floor_wall.html)) |
| 21 | [**Formulaic Alpha101 Sandbox & Real-Time AST Lookahead Linter**](https://guyuhao077-sudo.github.io/37-alpha101-formula-sandbox/alpha_sandbox_lab.html) | Zero-`eval` browser expression engine on 52 Pre-2020 US stocks, instant RankIC/Q1–Q5/DSR, blocks `delay(x,-k)` & `_perturb_after=0.0` (`8.88e-16`) |
| 22 | [**Credit Derivatives · Merton/KMV, CDS Bootstrapping & 2008 Copula CDO**](https://guyuhao077-sudo.github.io/38-credit-cds-cdo-copula/credit_cdo_lab.html) | Exact KMV inverse (`<1e-11`), CDS hazard/CS01, `N=125` Gaussian vs Student-t Copula exposing `>50×` AAA underpricing (`1.25e-14`) |
| 23 | [**Bayesian Black–Litterman & López de Prado HRP Dendrogram Lab**](https://guyuhao077-sudo.github.io/39-black-litterman-hrp/bl_hrp_lab.html) | Pre-2020 12 ETFs: BL & HRP OOS Sharpe `1.01` vs MVO `0.30` (`783%` TO), 4-linkage dendrogram & `_perturb_after=0.0` (`0.00e+00`) |

---

## Open-Source Packages

### [`rust-lob-avellaneda-stoikov`](https://github.com/guyuhao077-sudo/rust-lob-avellaneda-stoikov)

Zero-dependency pure-`std` Rust Price-Time Priority FIFO Limit Order Book (`34M ops/s`, `0.029 μs/order`) & Avellaneda–Stoikov optimal market maker with exact 3-component P&L reconciliation (`< 3e-14`) and bit-exact cross-language browser parity (`3.73e-13`).

```bash
cargo test --release
cargo run --release -- --bench 200000
```

### [`whole-share-milp`](https://github.com/guyuhao077-sudo/whole-share-milp)

Small-capital whole-share integer portfolio optimizer (SciPy HiGHS MILP + zero-dependency Greedy TE-Min fallback) with strict halted-symbol `frozen_weight` protection (`delta = 0`), compressing `$25K` 30-stock cash drag from `20.34% -> 0.016%` (`6/6` CI green across Python 3.9–3.12).

```bash
pip install git+https://github.com/guyuhao077-sudo/whole-share-milp.git
whole-share-milp demo --budget 25000
```

### [`backtest-pit-doctor`](https://github.com/guyuhao077-sudo/backtest-pit-doctor)

Zero-dependency Python AST lookahead bias linter and Bailey–López de Prado Deflated Sharpe Ratio (`DSR`) / Minimum Track Record Length (`MinTRL`) statistical gate. Ships with a standalone `pit-doctor` CLI, a `pre-commit` hook, and a reusable GitHub Action for CI enforcement.

```bash
pip install git+https://github.com/guyuhao077-sudo/backtest-pit-doctor.git
pit-doctor path/to/strategy.py
```

---

## Engineering Principles

- **Strict Point-in-Time Causality** — Every public exhibit and research benchmark enforces causal `d-1` / filing-date availability on isolated Pre-2020 datasets; lookahead leakage is audited statically via AST rules and dynamically via perturbation invariants.
- **Cross-Language Bit-Exact Parity (`< 1e-10`)** — Reference Rust and Python numerical kernels are verified head-to-head against browser runtimes to near-machine-epsilon tolerance (`3.73e-13` LOB, `1.14e-13` execution, `5.55e-17` DSR) rather than illustrative toy approximations.
- **Zero-CDN Reproducibility** — Every interactive lab compiles into self-contained static HTML/JS/WebGL2 artifacts with zero third-party script or font CDNs, deterministic seeds, and fail-closed test and sanitization gates.

---

> 专注于量化研究系统架构、点时（PIT）防泄露工程、微观结构撮合与最优执行的开源工具与交互式实验。\
> 全部公开演示均基于 2020 年前公开历史样本或确定性仿真构建，零外部 CDN 依赖，支持离线可复现核验。
