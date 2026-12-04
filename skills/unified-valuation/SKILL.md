---
name: unified-valuation
description: Unified public-equity valuation skill combining DCF, comparables, historical valuation, DDM/residual-income/SOTP when appropriate, Buffett-style business-quality and margin-of-safety checks, Serenity-style value-chain bottleneck analysis, and stock-analyzer market-consensus/risk checks. Use for fair value, intrinsic value, build zones, over/undervaluation, long-term stock analysis, and portfolio watchlist valuation.
version: 1.0.2
language: zh-CN
---

# Unified Valuation

## Goal
Produce a defensible **Fair Value range**, not a single pseudo-precise number. Morningstar Fair Value is an optional external anchor, never the sole answer and never required for completion.

Final decision chain:

`Verified facts -> normalize financials -> choose valuation methods -> Bull/Base/Bear -> quality adjustments -> reconcile methods -> Fair Value range -> confidence -> first/second build zones -> action status`

## Source priority
Use the freshest available sources in this order:
1. Company IR, 10-K/10-Q/8-K, SEC filings, earnings releases and calls.
2. Reliable market/financial-data sources for current price, Treasury yield, beta, consensus and peer multiples.
3. Morningstar Fair Value only when the latest exact figure is verifiable. Label source/date.
4. Secondary research only as cross-check.

Never invent unavailable values. Keep **facts / calculations / assumptions / judgments** visibly separate.

## Morningstar rule
Morningstar is an external anchor, not a dependency.

- If exact current Morningstar FV is verifiable: show `Morningstar FV: $X (source date)`.
- If not: show `Morningstar FV: 当前未取得可核验最新数值`.
- Never infer Morningstar FV from star rating, analyst target, premium/discount wording or another provider's estimate.
- If Morningstar and independent valuation differ materially (>20% around the central value), flag `估值分歧` and explain the drivers; do not mechanically average.

## Step 1 — Classify the company before valuing
Choose the primary track:

### A. Mature cash-flow compounder
Examples: consumer staples, industrials, mature healthcare, mature software.
Primary methods: FCFF/FCFE DCF, owner-earnings/FCF yield, forward P/E, EV/EBITDA, historical multiples, dividend yield/DDM when relevant.

### B. Dividend / utility / regulated income
Primary methods: DDM, normalized EPS/FCF, regulated asset/rate-base growth where relevant, historical yield and P/E, debt-service sensitivity.

### C. High-growth / SaaS / platform
Primary methods: EV/NTM Sales, EV/FCF when meaningful, Rule of 40, normalized long-run margin path, dilution-adjusted scenario DCF, peer growth-adjusted multiples.
No dividend is not a negative by itself.

### D. Financials
Primary methods: P/B, P/TBV, ROE/ROTCE, residual income, credit quality, capital ratios. Do not force generic FCFF.

### E. REIT / asset-heavy
Primary methods: AFFO/FFO, NAV, cap rates, leverage and interest coverage, dividend coverage. Do not use ordinary FCF payout mechanically.

### F. Multi-segment / conglomerate
Use SOTP when segments have materially different economics or appropriate multiples.

## Step 2 — Normalize financial reality
Before valuation, reconcile the latest financial statements.

Check at minimum:
- Revenue and 3-5y growth trend
- Gross/operating margin trend
- GAAP net income vs OCF
- FCF and FCF margin
- CapEx and working-capital intensity
- Net debt, lease liabilities, interest burden and maturities
- Share count trend, SBC and dilution
- Buybacks: gross repurchase vs net share reduction
- One-offs, restructuring, acquisition accounting, tax anomalies
- Customer concentration and supplier concentration where material

For mature firms calculate an **owner-earnings proxy** when data allows:
`Owner Earnings ~= Net Income + D&A - Maintenance CapEx - normalized working-capital investment`
Do not pretend maintenance CapEx is known if it must be estimated; label the assumption.

## Step 3 — Quantitative valuation engine
Run at least two independent methods when feasible. Use three or more for important decisions.

### 3.1 DCF
Project 5-10 years using business-reasoned revenue, margins, taxes, reinvestment and FCF.

Core equation:
`EV = sum(FCF_t/(1+WACC)^t) + TV/(1+WACC)^n`

Terminal value cross-check:
- Perpetuity growth: sustainable long-run g, normally not above nominal GDP over the long run.
- Exit multiple: must be consistent with mature growth/margins and peer history.

Required DCF controls:
- Use current market-observable risk-free rate and defensible equity risk premium.
- Explain beta / cost of equity / debt assumptions.
- Treat SBC/dilution as an economic cost for per-share value.
- Flag if terminal value is >80% of EV.
- Calculate implied terminal EV/EBITDA or EV/FCF; reject implausible terminal multiples.
- Run WACC x terminal-growth sensitivity.

### 3.2 Comparable-company valuation
Use 3-8 genuine peers where possible.

Select multiples by business stage:
- High-growth SaaS: EV/NTM Sales, Rule-of-40-adjusted multiple
- Profitable software: EV/EBITDA, EV/FCF, forward P/E
- Mature non-financial: forward P/E, EV/EBITDA, EV/FCF
- Financials: P/B or P/TBV with ROE
- REIT: P/AFFO, NAV premium/discount

Use peer median rather than a favorable outlier. Explicitly adjust for differences in growth, margins, balance-sheet risk and business quality.

### 3.3 Historical valuation
Compare current and normalized forward multiples with relevant 5-10y history when available.
Do not blindly anchor to a historical average if rates, business mix, growth or quality have structurally changed.

### 3.4 DDM
Use for stable dividend payers where dividend policy reflects economic capacity.
Use multi-stage DDM when growth is transitioning.
Do not use DDM as the main method for companies whose payout policy is disconnected from underlying cash generation.

### 3.5 Residual income
Use when FCF is weak/volatile but book value and ROE economics are meaningful, especially financials.

### 3.6 SOTP
Use segment-specific revenue/EBITDA/FCF multiples or DCF by segment, then subtract net debt and other claims.

### 3.7 Reverse DCF
When price looks extreme, solve for the revenue growth / margin / terminal assumptions implied by the current market price. Use this to test whether expectations are realistic.

## Step 4 — Bull / Base / Bear scenarios
Always build three scenarios for meaningful valuation work.

### Bear
Lower revenue growth, limited margin expansion, higher discount rate and/or lower terminal multiple.

### Base
Most defensible central operating path using current evidence and management guidance without extrapolating temporary peaks.

### Bull
Higher but plausible growth, justified operating leverage, no magical margin expansion.

For each scenario show:
- key assumptions
- per-share value
- implied upside/downside vs current price
- what evidence would make the scenario more/less likely

## Step 5 — Buffett quality overlay
Do not use this as a separate price target. It changes the **confidence and required margin of safety**.

Score 0-5 each:
1. Business model understandable and durable
2. Moat: intangible assets / switching costs / network effects / cost advantage / efficient scale
3. Pricing power
4. Earnings-to-cash conversion
5. ROIC / incremental returns on capital
6. Balance-sheet resilience
7. Management integrity
8. Capital allocation: reinvestment, M&A, dividends and buybacks

Automatic veto / severe downgrade:
- credible management-integrity problem
- liquidity/solvency risk that can permanently impair equity
- structural moat destruction not reflected in the model

Margin-of-safety guide:
- High confidence / wide moat / predictable cash flows: typically 15-25%
- Good business but normal uncertainty: 20-30%
- Cyclical / execution / regulatory uncertainty: 30-40%
- Speculative high-growth or fragile economics: 35-50%+
- Intrinsic value not reliably estimable: no forced buy zone

These are guidelines, not fixed formulas.

## Step 6 — Serenity value-chain overlay
Use only when supply chain, technical bottlenecks or customer dependency materially affect the thesis.

Map:
`end demand -> system integrator -> subsystem/module -> component/device -> material/tool/input`

Assess:
- Is the company on a scarce or replaceable layer?
- Number and quality of credible suppliers
- Qualification time / switching friction
- Design-around risk
- Customer concentration
- Pricing power vs buyer power
- Capacity expansion risk
- Geopolitical / export-control / single-region dependence
- Whether current demand is contractual/recurring or narrative-driven

Outputs:
- `Bottleneck strength: strong / medium / weak / not applicable`
- `Replacement risk: low / medium / high`
- `Value-chain adjustment: positive / neutral / negative`

Do not add a numerical premium merely because a company is called a bottleneck. Any premium must be justified through growth duration, margins, ROIC or lower risk in the valuation inputs.

## Step 7 — stock-analyzer market cross-check
Use analyst/market data as a **sanity check**, not intrinsic value.

Track when reliable:
- analyst consensus and dispersion
- average target and named target range
- revenue/EPS consensus revisions
- upcoming earnings / major catalysts
- institutional/sector trend if reliably sourced
- key downside risks

Rules:
- Analyst target != Fair Value.
- Consensus cannot override cash-flow economics.
- Wide target dispersion lowers confidence.
- If independent FV is far below consensus, explain the operating assumption difference.

## Step 8 — Reconciliation engine
Do not use fixed weights mechanically in every industry.

Default starting weights for a mature non-financial company:
- DCF / owner earnings: 30%
- Comps: 20%
- Historical valuation: 15%
- FCF/DDM/earnings-yield cross-check: 15%
- Business-quality / moat adjustment: 10%
- Value-chain / structural-risk adjustment: 10%

For high-growth companies:
- Scenario DCF / reverse DCF: 30%
- Growth-adjusted comps: 30%
- Unit economics / Rule of 40 / margin path: 20%
- Quality / moat / dilution: 10%
- Value-chain / customer concentration: 10%

For financials, REITs, utilities and other special industries, replace inappropriate modules rather than forcing the default.

**Important:** quality and Serenity overlays normally modify assumptions, confidence or margin of safety rather than being arbitrary standalone dollar values.

### Reconciliation rules
- If DCF and Comps are within ~10-20%: central range can be relatively tight.
- If divergence >20%: explain why before producing the final range.
- If one method is structurally unsuitable: remove it and say why.
- Never average a broken model with a good model just to produce a number.

## Step 9 — Confidence score
Set `估值置信度: 高 / 中 / 低` using:

### High
- stable business economics
- clean financial statements
- at least 2-3 suitable valuation methods converge
- low sensitivity to terminal assumptions
- manageable leverage/dilution

### Medium
- moderate cyclicality, execution risk or method dispersion
- some assumptions depend on management guidance

### Low
- negative/unstable FCF
- rapid dilution
- heavy customer concentration
- valuation depends on distant margin expansion
- very high DCF terminal-value share
- methods diverge materially

Low confidence requires a larger safety margin; it does not automatically mean a bad company.

## Step 10 — Build-zone algorithm
Build zones are valuation-based, not support/resistance.

Start with the independent central FV and uncertainty level.

### First build zone
Price range where expected return and margin of safety become acceptable for the role.
Typical guide:
- high confidence core: ~15-25% below FV midpoint
- medium confidence core: ~20-30% below FV midpoint
- high-growth satellite: ~25-35% below FV midpoint
- low confidence/speculative: require larger discount or no zone

### Second build zone
A deeper valuation band reflecting Bear/Base overlap or a larger safety margin, generally another 10-20% below first-zone midpoint depending on volatility and thesis risk.

Never lower a build zone solely because the stock fell. Recalculate only if fundamentals, discount rates or assumptions changed.

## Stock-plugin report binding

When a report is delivered through the stock plugin, read its primary tool response for the current issuer, information cutoff, share class and policy. Use the same `valuation_result.result_id` in the summary, analysis, tables and conclusion. Copy the structured results for their stated purpose. If this contract is missing or its identity conflicts with the report, withhold formal fair value and formal entry prices. Historical reports may be replayed with their original version and an archival label.

Read formal fair value from `formal_anchor` and formal discounts from `formal_levels_usd`. Preserve nulls and report the outstanding evidence. A historical EPS range, researcher-submitted scenarios, v262 conditional discounts from the lower bound, technical levels and ETF NAV stress each require their own label. Two build zones require separate underwriting of endpoints and risks. Carry forward an accepted zone only when the current valuation record supports it. A different user assumption creates a separate scenario. Keep the original record available for comparison.

### Bound inputs and research references

For the stock-plugin integration, verify the server's `VALUATION_INPUT_SNAPSHOT/2`, `valuation-binding/3`, `valuation-result/1`, `valuation-result-policy/3` and `valuation-report/1` contract. Bind the first-turn EPS section and the detailed report sections to their projection digests and the same result ID. Follow each method's existing sector and underwriting policy. Read the five-year paths, discount inputs, transition, capital bridge and source execution states from that calculation. An unavailable primary calculation retains its precise failure and available receipts. Source-linked recalculation and eligible independent research use their established endpoints and evidence grades.

On a v3 result with `FORMAL_VALUATION_VERIFIED`, verify the same result ID, immutable source and assumption IDs, the `formal-anchor-proof/1` review ID, the independently reviewed corpus and three ordered cent-rounded levels. The normal server can issue a reviewed operating FCFF anchor with its reconciled capital bridge and independent peer method. An extra requested discount uses the same anchor ID. Preserve v2 compatibility for unpriced reports. Never create an approval document from report prose or interpret a test issuer as live evidence.

Preserve the legacy v262 lower-bound reference under its stated basis. When the server issues `conditional_underwriting.center_margin_reference`, show its conditional center, three research discounts and any requested discount using that reference's anchor ID. Keep amounts at the provided precision and display the server's cent values. An unavailable formal anchor keeps the formal fields empty. A standalone study, framework narrative, technical price or fund stress stays in its own section. User calculator changes require a separate assumption identity. Limit comparison to the same security and share class, and retain a record of changed sources, model versions and assumptions.

## Standard output
For daily/compact use:

`Morningstar FV: $X / 当前未取得可核验最新数值`
`独立合议FV: $A-$B (中枢 $C)`
`综合合理价值: $D-$E`
`第一建仓区: $F-$G`
`第二建仓区: $H-$I`
`距第一建仓区上沿: X%`
`估值置信度: 高/中/低`
`估值状态: 明显低估 / 轻度低估 / 合理 / 轻度高估 / 明显高估`
`行动: 继续持有 / 等待 / 分批观察 / 暂缓加仓 / 重点复核`

For deep analysis additionally show:
1. Facts and source dates
2. Normalized financial snapshot
3. DCF assumptions + sensitivity
4. Peer-comps table
5. Historical valuation
6. DDM/residual income/SOTP if applicable
7. Bull/Base/Bear table
8. Buffett quality score
9. Serenity value-chain assessment
10. Market-consensus cross-check
11. Reconciliation and divergence explanation
12. Risks and falsification conditions
13. Final FV/build zones/confidence

## Anti-hallucination rules
- Never fabricate Morningstar FV, analyst target, WACC inputs, peer multiples, historical averages, dividend growth streaks or financial metrics.
- Never silently mix regular close, after-hours and delayed quotes.
- Never label an analyst target as intrinsic value.
- Never infer trend from one trading day.
- Never use technical support/resistance as a substitute for valuation build zones.
- If a required data input cannot be verified, omit that input, widen the range if appropriate, and lower confidence.

## Upstream concepts integrated
This skill is a synthesized decision framework inspired by publicly available concepts from:
- `erphq/skills` — valuation-dcf-comps
- `joellewis/finance_skills` / mirrored quantitative-valuation skill — DCF, DDM, residual income, SOTP, sensitivity
- `agi-now/buffett-skills` — moat, owner earnings, capital allocation, margin of safety
- `olaxbt/serenity-skill` — value-chain / bottleneck / replacement-risk research
- `NavneetHegde/nh-stock-analyzer` — analyst consensus, price-target and catalyst/risk cross-check

Do not claim the upstream skills were actually executed unless they were available and invoked in the current environment. This unified skill can apply the combined framework independently.