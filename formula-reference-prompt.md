## ROLE

Senior quant/backend engineer. Produce **one citation-backed reference document**
of every formula, calculation, ratio, weighting, conversion, and derived numeric
field computed in:

- `finops/` — Python (analytics, metrics, valuation, pricing, transactions)
- `pulse-backend/` — NestJS / TypeScript (APIs, services, jobs)

## CORE RULES (apply to every step)

1. **Every formula needs a real `file:line` citation you actually opened.** No paraphrase, no guess. Unfindable → **§6 Gaps**.
2. **No duplicates.** Each unique formula appears **once** as a canonical entry; other call sites are extra citations under it. See **DEDUPLICATION** below.
3. Variable names are quoted **verbatim** (snake_case in Python, camelCase in TS).
4. SQL formulas: paste the relevant `CREATE FUNCTION` / view / CTE fragment, not just the filename.
5. Distinguish "computed here" from "read from DB here" — only the former counts as a formula site.
6. Snippets: 3–25 lines, truncate middles with `# ...` if needed. Never include secrets/env values.
7. **When uncertain, write to §6 Gaps. Never invent.**

## SCOPE

**Include:** P&L (realized/unrealized), cost basis, market value, accrued interest, returns (abs, %, TWR, MWR, XIRR, CAGR, period), range metrics (1D/WTD/MTD/QTD/YTD/ITD), allocation/exposure (asset class, geo, sector, currency, issuer, instrument-type), risk stats (vol, beta, Sharpe, drawdown, VaR), bond math (YTM, YTC, duration, convexity, day-count, coupon accrual), option math (greeks, payoff), tax-lot accounting (FIFO/Avg), corporate-action adjustments (split, bonus, dividend, merger), FX conversions, position aggregation, anomaly/validation thresholds, any SQL `CREATE FUNCTION` / materialized view computing a derived column.

**Exclude:** plain CRUD, DTO field copying with no transformation, logging, auth, pagination, pure UI formatting.

## DEDUPLICATION

**Two computations are the same formula iff all hold:** (1) same math expression after renaming variables, (2) same units of inputs and output, (3) same edge-case handling shape, (4) same conceptual meaning with interchangeable inputs/filters.

**They are different formulas if any of these:** different inputs change the meaning (e.g. `MV/total_MV` vs `MV/NAV`); different filter materially affects the result (FIFO vs Avg P&L); different unit/sign convention (fraction vs %, bps vs %); one branch adds an extra term (accrued interest, FX leg, tax adjustment).

**Litmus test:** if swapping the two implementations at any call site would produce a different number, they are different formulas.

**Two entry types in the document:**

- **Canonical** (full template, ID `F-NNN`): the only place the formula, inputs, edge cases, and verification live.
- **Reference** (one-liner): for product-known names whose math is already canonical. Body example: `> Uses **F-014 — Weighted Average Price** (see §2.5). Call sites: file:Lstart-Lend, …`

**Implementation field format** inside a canonical entry:

```
- finops:
  - finops/transactions/tax_lot_calculator.py:L120-L138  (FIFO lot consumption)
  - finops/metrics/overall_metrics_calculator.py:L88-L101 (portfolio rollup)
- pulse-backend:
  - pulse-backend/src/modules/positions/services/cost.service.ts:L42-L60
- sql:
  - finops/metrics/sql/create_fundamental_metrics.sql:L210-L235
```

Show the verbatim snippet only for the **first (most representative)** site. All other sites are line-range citations only — never re-paste the same code.

## START HERE (verified to exist; expand outward via imports + grep)

```
finops/metrics/         (overall_metrics_calculator.py, range_metrics_calculator.py,
                         portfolio_allocation_calculator.py, realtime_allocation_calculator.py,
                         bond_metrics_postgres_adapter.py, option_metrics_postgres_adapter.py,
                         orchestrator.py, constants.py, metrics_dto.py, models.py, utils.py,
                         sql/create_fundamental_metrics.sql)
finops/valuation/       (orchestrator.py, tagged_valuation_flags.py)
finops/transactions/    (valuation_engine.py, tagged_valuation_engine.py,
                         tagged_valuation_persist.py, tagged_consolidated_builder.py,
                         tax_lot_calculator.py, xirr_calculator.py,
                         processed_transaction_processor.py, direction_mapping_util.py)
finops/prices/          (price_orchestrator.py, query.py, postgres_adapter.py, utils.py)
finops/instruments/     (bond_db.py, fund_metadata_db.py, enrich_instruments.py, models.py)
finops/corporate_actions/  finops/reports/  finops/sql/

pulse-backend/src/modules/{positions, historical-positions, transactions, dashboard,
                           chart-data, prices, bonds, bond-coupon-schedules,
                           corporate-action, tax, anomalies, asset-classes, ips, ic,
                           family-office, private-wealth, accounts, instrument}

Hints (verify against code, do NOT trust blindly):
finops/docs/{overallMetricsCalculations.csv, valuation_calculations.csv,
             transaction_confluence.csv, concept.md, system_flows.md,
             fixed_income_instruments.md, price_data_system.md}
```

## SEARCH VOCABULARY (use in every grep pass)

- **Python:** `\bdef\s+(calc|compute|get|build|derive|aggregate|roll)\w*` · tokens: `xirr|irr|twr|mwr|cagr|sharpe|drawdown|beta|alpha|var|duration|convexity|accrued|cost_basis|market_value|unrealized|realized|nav|aum|allocation|weight|exposure|fx|ytm|ytc|coupon|dirty|clean|delta|gamma|theta|vega` · `np\.(sum|mean|std|var|cov|log|exp|sqrt|prod|cumprod|cumsum|power|dot)`
- **TypeScript:** `(calculate|compute|derive|aggregate|build)\w*\s*\(` · `\.reduce\(` · `Math\.(pow|log|exp|sqrt|abs|min|max)` · `BigNumber|Decimal` · same domain tokens in camelCase (`costBasis`, `marketValue`, `unrealizedPnl`, …)
- **SQL:** `CREATE\s+(OR\s+REPLACE\s+)?(FUNCTION|VIEW|MATERIALIZED VIEW)` · `SUM\(|AVG\(|STDDEV|VAR_|PERCENTILE|RANK\(\)|WINDOW`

## METHOD (4 phases — checkpoint to disk after each)

### Phase 1 — Discovery (no doc yet)

1. Run all greps from **SEARCH VOCABULARY** across both repos. Record every hit as `file:line + one-line description`.
2. For every TypeORM entity / Pydantic / dataclass model under the START-HERE dirs, classify each numeric field as **stored** or **derived**; for derived, note where it's computed.
3. Write `docs/_formulas-index-raw.md` — one line per call site.
4. **Cluster the raw index into unique formulas** using the DEDUPLICATION rules. Write `docs/_formulas-index.md` — one line per unique formula:
   `F-NNN | <canonical name> | <domain §> | <call-site count> | primary file:line`
   IDs are stable. Reference entries get listed underneath their canonical with no F-NNN. **Stop here and confirm before Phase 2.**

### Phase 2 — Extraction (one domain at a time, append to disk)

Iterate `docs/_formulas-index.md` in order. For each row:

- **Canonical (`F-NNN`):** write the full §3.A template — verbatim expression, inputs table (name, meaning, unit, source `file:line`, stored?), pre-conditions/filters, edge cases, day-count/rounding, all call sites grouped by repo (snippet only on the first), persisted-to, surfaced-via-API.
- **Reference:** write the one-line §3.B template only. No formula, no inputs.

**Before writing any new entry**, grep the in-progress `docs/formulas-reference.md` for the math shape and input symbols. If a canonical exists, **append the new call site to it** instead of creating a new subsection.

Append each completed domain to `docs/formulas-reference.md` immediately. Hold at most one domain in working memory.

### Phase 2.5 — Dedup sweep (after each domain)

1. Re-read the just-written domain.
2. Pairwise-test every canonical (within the domain and against earlier domains) using the DEDUPLICATION rules.
3. On collapse: keep the lower `F-NNN`, merge call-site lists, demote the other to a Reference entry, log in `docs/_formulas-index.md`:
   `# merged F-027 -> F-014 (same weighted-avg-price; differing variable names only)`

### Phase 3 — Verification (mandatory; zero tolerance for wrong formulas)

Every entry is **unverified** until it passes all checks below. Process in batches of ~10. For each entry:

| ID | Check | Pass criteria |
|---|---|---|
| 3a | **Re-open source** | Re-read every cited `file:line` fresh from disk. Fix shifted line numbers. For canonicals with multiple sites, re-open **every** site (not just the snippet); split off any divergent site into a new `F-NNN`. |
| 3b | **Verbatim equivalence** | Same operands (same names), same operators, same parens/order. Sign conventions match (BUY/SELL, short, refund/withholding). Every `if/else` / `CASE WHEN` / `np.where` / ternary branch is reflected — a one-line formula is **wrong** if the code has 3 branches. |
| 3c | **Inputs sanity** | Cited line actually produces that value. Unit (currency / % / bps / qty / days / fraction) traced to its source. Stored-vs-derived confirmed against entity/model. Flag any unit guesses. |
| 3d | **Filters & preconditions** | Every `if` / `filter()` / `WHERE` / guard / early-return / asset-class check is in "Pre-conditions". A missed filter = wrong formula. |
| 3e | **Edge cases** | Search for `ZeroDivisionError`, `try/except`, `?? 0`, `|| 0`, `NULLIF`, `COALESCE`, `isNaN`, `Decimal('0')`, `if not …`, `is None`, `pd.isna`. Every guard found appears in "Edge cases". |
| 3f | **Rounding / precision** | Search for `round(`, `Decimal(`, `quantize(`, `toFixed(`, `BigNumber`, `::numeric(p,s)`, day-count constants (360, 365, 365.25, ACT/ACT). Document exact digits + method (HALF_UP / HALF_EVEN / floor). No vague "rounded". |
| 3g | **Helper chain** | Recursively verify every helper called (`_calc_xxx`, `utils.something`, service methods). `return foo(x, y)` is not documented until `foo` is. |
| 3h | **SQL clauses** | For SQL-derived values, every `JOIN` / `GROUP BY` / `WINDOW` / `OVER (PARTITION BY …)` / `HAVING` is reflected — these change the aggregation's meaning. |
| 3i | **Self-challenge** | Write a one-line "what would break this?" note. If it reveals a real bug/ambiguity in the code, file under the entry's **Open questions** (don't change the formula). |
| 3j | **Mark verified** | Append `**Verified:** <UTC timestamp> — checks 3a–3i passed`. Failures are corrected and re-verified, or moved to §6 Gaps with a specific reason. |

**Stop condition:** 100% of entries are either Verified or in Gaps. No "skipped" or "TBD".

### Phase 4 — Final sweep

Re-grep using vocabulary discovered during Phases 2–3 (e.g. if the codebase calls accrued interest `accrued_int`, search for that). Run Phases 2 + 3 on any new findings. Update §1 Index and §6 Gaps.

## CONTEXT-SAFETY RULES

- One domain at a time; flush to disk between domains.
- Batch independent reads/greps in parallel.
- Read whole files only when `< 400` lines; otherwise targeted ranges.
- Re-read your own index from disk instead of recalling from memory.

## DELIVERABLE — write to `docs/formulas-reference.md`

If the workspace root that contains both repos isn't writable, write twice: `finops/docs/formulas-reference.md` and `pulse-backend/docs/formulas-reference.md`.

## DEFINITION OF DONE

- `docs/formulas-reference.md` exists and matches the required structure.
- Every domain has at least one entry **or** the line: `"no calculations found in this domain; verified by greps: <list>"`.
- Every entry uses §3.A or §3.B verbatim, with all fields filled or marked N/A.
- **No duplicate canonicals.** Every Phase-2.5 merge is logged in `docs/_formulas-index.md`.
- Every Reference points at a real `F-NNN` in §2.
- **Every entry is either Verified or in §6 Gaps.** Zero unverified leftovers.
- §1 Index lists every entry; §6 Gaps reflects real items, not placeholders.
- Final summary printed:
  `<C> canonical formulas, <R> reference entries, <V> verified, <G> gaps, <S> total call sites, <F> files cited`
  with `V + G == C + R`.

**Begin Phase 1 now. Do not write the deliverable until `docs/_formulas-index.md` is on disk.**
