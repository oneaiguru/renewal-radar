# Renewal Radar

Account churn/renewal risk forecasting ~30 days out from engagement touchpoints (email opens/clicks/replies, meetings, CRM activities).

## Features

- **Churn Forecast**: Predict account churn probability 1-365 days into the future
- **Engagement Scoring**: Learn per-account baseline engagement patterns by day-of-week
- **Risk Stratification**: Flag accounts at risk for CSM outreach prioritization
- **Flexible Inputs**: Standardized CSV or raw exports from HubSpot/Salesforce/email/calendar

## Quick Start

```bash
# Install dependencies
python3 -m pip install -r requirements.txt

# Run demo with mock data
python3 demo_renewal_radar.py
```

Results are written to `reports/`:
- `renewal_radar_at_risk_YYYY-MM-DD.csv` - Primary action list
- `renewal_radar_account_summary_YYYY-MM-DD.csv` - Per-account metrics
- `renewal_radar_forecast_YYYY-MM-DD.csv` - Daily time series (debugging)

## Usage

### 1. Run on standardized inputs

```bash
python3 scripts/validate_renewal_radar_inputs.py \
  --accounts data/real/accounts.csv \
  --touchpoints data/real/touchpoints.csv

python3 scripts/run_renewal_radar.py \
  --accounts data/real/accounts.csv \
  --touchpoints data/real/touchpoints.csv \
  --cutoff auto \
  --horizon 30 \
  --risk-threshold 0.5 \
  --out-dir reports
```

### 2. Run from raw exports (Cowork-friendly)

Put exports in place:
- `exports/accounts_raw.csv`
- `exports/events_raw.csv`

Run:
```bash
python3 scripts/cowork_one_click.py --open
```

## Input Schemas

**accounts.csv**: `account_id`, `company` (optional: `arr`, `tier`, `renewal_date`)

**touchpoints.csv**: `account_id`, `touchpoint_dt`, `interaction_value` (optional: `interaction_type`)

## Algorithm

1. Learn per-account baseline engagement rates by weekday from trailing window (default 90d)
2. Simulate engagement forward with daily decay (default 2%/day)
3. Convert engagement score to churn probability using sigmoid around threshold (0.5)

## Development

```bash
# Run tests
pytest tests/ -v

# Run specific test
pytest tests/test_baseline.py -v
```

## References

- `references/cowork.md` - Non-technical runbook for macOS users
- `references/real_data.md` - Data schemas and mapping guide
- `references/integrations.md` - Integration templates
- `references/faq.md` - Frequently asked questions
