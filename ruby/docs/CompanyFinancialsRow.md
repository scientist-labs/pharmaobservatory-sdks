# PharmaObservatory::CompanyFinancialsRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **company_id** | **String** | Company level: the company the row is about; the entry key for the companies object type. | [optional] |
| **company_name** | **String** | Display name of the company. | [optional] |
| **group_id** | **String** | Group level: the company&#39;s current ultimate parent; a root&#39;s group is itself. | [optional] |
| **group_name** | **String** | Display name of the group. | [optional] |
| **reporting_org_id** | **String** | Legal-entity level: the organization record that filed (the SEC filer). | [optional] |
| **fiscal_year** | **Integer** | The fiscal year the figures belong to. | [optional] |
| **is_public** | **Boolean** | True when the record has an SEC registration number and is a listed filer (a Form D issuer that is not listed is false). | [optional] |
| **edgar_cik** | **String** | The SEC registration number (CIK, Central Index Key) of the filer. | [optional] |
| **ticker** | **String** | The stock ticker. | [optional] |
| **exchange** | **String** | The primary exchange listing. | [optional] |
| **public_float_usd** | **Float** | The latest reported public float, in USD, repeated on every year row of the filer (a proxy for market value, not a live market capitalization). | [optional] |
| **public_float_fy** | **Integer** | The fiscal year of public_float_usd. | [optional] |
| **latest_shares_outstanding** | **Float** | The latest reported cover-page share count of the filer, repeated on every year row (the denominator of an ownership percentage). | [optional] |
| **latest_shares_outstanding_fy** | **Integer** | The fiscal year of latest_shares_outstanding. | [optional] |
| **latest_financial_fy** | **Integer** | The latest fiscal year the filer reported any line item. | [optional] |
| **quarter_end_date** | **Date** | The end of the latest reported quarter of the filer that has an operating cash flow figure (a 10-Q, or the Q4 derived from a 10-K); the date of the cash figure below. Repeated on every year row of the filer; null for a company with no quarterly SEC filings. | [optional] |
| **quarter_filed_date** | **Date** | The date SEC received the filing of that latest quarter. | [optional] |
| **cash_and_investments_latest_q** | **Float** | Cash plus short-term investments at quarter_end_date, in USD (non-current investments are not counted). | [optional] |
| **operating_cash_flow_latest_q** | **Float** | Net cash from operating activities of that latest quarter alone (year-to-date figures differenced; Q4 is the full year less nine months), in USD; negative means burning. | [optional] |
| **burn_basis_quarters** | **Integer** | DEPRECATED, replaced by cash_runway_months and removed in a later release. How many contiguous quarters burn_basis_quarterly_usd averages over, 1 or 2. | [optional] |
| **burn_basis_quarterly_usd** | **Float** | DEPRECATED, replaced by cash_runway_months and removed in a later release. The mean quarterly operating cash flow over the latest two contiguous quarters (the latest alone when no contiguous earlier quarter has a figure), in USD; negative means burning. | [optional] |
| **runway_months_quarterly** | **Float** | DEPRECATED, replaced by cash_runway_months and removed in a later release. An estimate, derived not reported: cash_and_investments_latest_q divided by the monthly burn (burn_basis_quarterly_usd over 3), in months at quarter_end_date, rounded to 0.1. Null whenever runway_quarterly_null_reason is set. | [optional] |
| **runway_quarterly_method** | **String** | DEPRECATED, replaced by cash_runway_months and removed in a later release. The version of the derivation behind runway_months_quarterly; trailing_quarter_mean_v1 is the mean of the latest two contiguous discrete quarters. | [optional] |
| **runway_quarterly_null_reason** | **String** | DEPRECATED, replaced by cash_runway_months and removed in a later release. Why runway_months_quarterly is null, in precedence order: no_quarterly_facts (no 10-Q cash-flow facts: a private company or a 20-F/40-F filer), stale (the latest quarter ended over a year before the newest SEC filing loaded), no_fx_rate, no_cash_at_quarter_end, positive_cash_flow (no burn to run out of), or mixed_sign_window (the latest quarter burned but the previous quarter was cash-positive, so no runway is published). Null when the runway is published. | [optional] |
| **cash_runway_period_end_date** | **Date** | The end of the period (quarter, or fiscal year for a filer with no quarterly rows) whose cash balance the estimate starts from. Repeated on every year row of the filer; null when the filer has no operating cash flow period. | [optional] |
| **cash_runway_period_filed_date** | **Date** | The date SEC received the filing of that period. | [optional] |
| **cash_runway_period_basis** | **String** | quarterly, or annual for a filer without quarterly rows (20-F and 40-F filers). | [optional] |
| **cash_runway_cash_usd** | **Float** | Cash plus short-term investments at cash_runway_period_end_date, in USD (non-current investments are not counted). | [optional] |
| **cash_runway_burn_quarters** | **Integer** | How many contiguous quarters the burn averages over, 1 to 4 (4 on the annual basis). | [optional] |
| **cash_runway_ocf_trailing_usd** | **Float** | Net cash from operating activities over that burn window, in USD; negative means burning. | [optional] |
| **cash_runway_monthly_burn_usd** | **Float** | Monthly burn in USD, positive when cash is being consumed: the negated trailing operating cash flow over three times the quarters in the window. | [optional] |
| **cash_runway_as_of_date** | **Date** | The date the estimate is projected to: the newest SEC filing date landed, not the calendar date. Same on every row. | [optional] |
| **cash_runway_months_since_period** | **Float** | Months from the period end to the as-of date. | [optional] |
| **cash_runway_adjustments_usd** | **Float** | Realized financings (8-K, 6-K and Form D) closing after the period end and on or before the as-of date, in USD, added to the period-end cash; 0 when none. | [optional] |
| **cash_runway_adjustments_count** | **Integer** | Number of financings behind cash_runway_adjustments_usd. | [optional] |
| **cash_runway_adjustments_through_date** | **Date** | The covered-through date: the newest filing date the 8-K and 6-K financing extraction holds. A financing filed after it cannot be in cash_runway_adjustments_usd. | [optional] |
| **cash_runway_est_cash_usd** | **Float** | Estimated cash at cash_runway_as_of_date in USD (period-end cash plus financings less the burn since, never below 0). Null whenever cash_runway_null_reason is set. | [optional] |
| **cash_runway_months** | **Float** | An estimate, derived not reported: estimated cash at the as-of date over the monthly burn, in months, rounded to 0.1. 0 when the projection reaches zero (flag floored_at_zero). Null whenever cash_runway_null_reason is set. | [optional] |
| **cash_runway_exhaustion_date** | **Date** | The projected date the cash runs out. Null whenever cash_runway_null_reason is set. | [optional] |
| **cash_runway_flags** | **Array&lt;String&gt;** | Caveat flags of the estimate, empty when none: burn_partial_trailing (fewer than four quarters in the burn window), burn_from_annual, burn_window_has_positive_quarter, floored_at_zero (the projection reached zero), stale (more than seven months from the period end to the as-of date), fx_converted, adjustments_applied (at least one financing was added) and adjustments_not_covered (the financing extraction ends more than 30 days before the as-of date). | [optional] |
| **cash_runway_method** | **String** | The version of the derivation; ttm_projected_v2 projects the cash of the latest period at the trailing-year burn to the as-of date. | [optional] |
| **cash_runway_null_reason** | **String** | Why cash_runway_months is null: no_sec_filer (the company has no SEC CIK), no_sec_cash_flow_facts (a CIK with no operating cash flow period in the SEC filings), period_too_old, no_fx_rate, no_cash_at_period_end or cash_generative (no burn to run out of). Null when the estimate is published. | [optional] |
| **revenue** | **Float** | Total revenue for the fiscal year, in USD (a non-USD filer is converted at the calendar-year average rate; null when no rate exists). | [optional] |
| **net_income** | **Float** | Net income for the fiscal year, in USD. | [optional] |
| **rnd** | **Float** | Research and development expense for the fiscal year, in USD. | [optional] |
| **assets** | **Float** | Total assets at the fiscal year end, in USD (converted at the year-end rate). | [optional] |
| **equity** | **Float** | Stockholders&#39; equity at the fiscal year end, in USD. | [optional] |
| **public_float** | **Float** | The public float on the annual report cover (the value of shares held by non-affiliates at the most recent second fiscal quarter end), in USD, anchored to the fiscal year it was filed with. | [optional] |
| **cash** | **Float** | Cash and cash equivalents at the fiscal year end, in USD. | [optional] |
| **short_term_investments** | **Float** | Short-term investments at the fiscal year end, in USD. | [optional] |
| **cash_and_investments** | **Float** | Cash plus short-term investments (a missing investments line counts as zero), in USD; null when cash is null. | [optional] |
| **operating_cash_flow** | **Float** | Net cash from operating activities for the fiscal year, in USD; negative means burning. | [optional] |
| **shares_outstanding** | **Float** | Shares outstanding on the annual report cover date, a count (never currency-converted); the cover date falls 0 to 3 months after the fiscal year end. | [optional] |
| **stock_based_compensation** | **Float** | Stock-based compensation expense, in USD. | [optional] |
| **operating_expenses** | **Float** | Operating expenses, in USD. | [optional] |
| **dividends_paid** | **Float** | Dividends paid, in USD, as filed with no sign test (filers differ on whether an outflow is positive or negative). | [optional] |
| **eps_basic** | **Float** | Basic earnings per share, in USD. | [optional] |
| **eps_diluted** | **Float** | Diluted earnings per share, in USD. | [optional] |
| **total_liabilities** | **Float** | Total liabilities at the fiscal year end, in USD. | [optional] |
| **long_term_debt_noncurrent** | **Float** | The non-current portion of long-term debt, in USD (null for a filer that reports only a total). | [optional] |
| **long_term_debt_total** | **Float** | Long-term debt, current plus non-current, in USD. | [optional] |
| **intangible_assets** | **Float** | Intangible assets, in USD. | [optional] |
| **property_plant_equipment** | **Float** | Property, plant and equipment, in USD. | [optional] |
| **goodwill** | **Float** | Goodwill, in USD. | [optional] |
| **inventory** | **Float** | Inventory, in USD. | [optional] |
| **accounts_payable** | **Float** | Accounts payable, in USD. | [optional] |
| **accounts_receivable** | **Float** | Accounts receivable, in USD. | [optional] |
| **weighted_average_shares_basic** | **Float** | Weighted average basic shares, a count. | [optional] |
| **weighted_average_shares_diluted** | **Float** | Weighted average diluted shares, a count. | [optional] |
| **burn_basis_usd** | **Float** | The average operating cash flow over this fiscal year and the two before it (the years reported), in USD; negative means burning. | [optional] |
| **burn_basis_years** | **Integer** | How many reported years burn_basis_usd averages over, 1 to 3. | [optional] |
| **runway_months** | **Float** | Derived, not reported: cash_and_investments divided by the monthly burn (burn_basis_usd over 12), in months, rounded to 0.1. Null when the filer generated cash or has no cash figure. | [optional] |
| **sec_total_revenue_usd_millions** | **Float** | The filing-level total revenue extracted from the 10-K or 20-F, in USD millions (the line the revenue-by-drug chart draws over the per-product stack); null where no total was extracted. | [optional] |

## Example

```ruby
require 'pharmaobservatory'

instance = PharmaObservatory::CompanyFinancialsRow.new(
  company_id: null,
  company_name: null,
  group_id: null,
  group_name: null,
  reporting_org_id: null,
  fiscal_year: null,
  is_public: null,
  edgar_cik: null,
  ticker: null,
  exchange: null,
  public_float_usd: null,
  public_float_fy: null,
  latest_shares_outstanding: null,
  latest_shares_outstanding_fy: null,
  latest_financial_fy: null,
  quarter_end_date: null,
  quarter_filed_date: null,
  cash_and_investments_latest_q: null,
  operating_cash_flow_latest_q: null,
  burn_basis_quarters: null,
  burn_basis_quarterly_usd: null,
  runway_months_quarterly: null,
  runway_quarterly_method: null,
  runway_quarterly_null_reason: null,
  cash_runway_period_end_date: null,
  cash_runway_period_filed_date: null,
  cash_runway_period_basis: null,
  cash_runway_cash_usd: null,
  cash_runway_burn_quarters: null,
  cash_runway_ocf_trailing_usd: null,
  cash_runway_monthly_burn_usd: null,
  cash_runway_as_of_date: null,
  cash_runway_months_since_period: null,
  cash_runway_adjustments_usd: null,
  cash_runway_adjustments_count: null,
  cash_runway_adjustments_through_date: null,
  cash_runway_est_cash_usd: null,
  cash_runway_months: null,
  cash_runway_exhaustion_date: null,
  cash_runway_flags: null,
  cash_runway_method: null,
  cash_runway_null_reason: null,
  revenue: null,
  net_income: null,
  rnd: null,
  assets: null,
  equity: null,
  public_float: null,
  cash: null,
  short_term_investments: null,
  cash_and_investments: null,
  operating_cash_flow: null,
  shares_outstanding: null,
  stock_based_compensation: null,
  operating_expenses: null,
  dividends_paid: null,
  eps_basic: null,
  eps_diluted: null,
  total_liabilities: null,
  long_term_debt_noncurrent: null,
  long_term_debt_total: null,
  intangible_assets: null,
  property_plant_equipment: null,
  goodwill: null,
  inventory: null,
  accounts_payable: null,
  accounts_receivable: null,
  weighted_average_shares_basic: null,
  weighted_average_shares_diluted: null,
  burn_basis_usd: null,
  burn_basis_years: null,
  runway_months: null,
  sec_total_revenue_usd_millions: null
)
```

