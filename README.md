# New York Five Million Grantmaking Foundations CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US Foundation and Grantmaker v2 Directory** (129,222 total rows across US IRS Form 990PF private foundation and grantmaker lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "New York Five Million Grantmaking Foundations"
```

## Sample Schema

Columns: `foundation`, `ein`, `city`, `state`, `assets_fmt`, `grants_paid_fmt`, `typical_grant_fmt`, `causes_funded`, `tax_year`, `source`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/us-foundation-grantmaker-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
