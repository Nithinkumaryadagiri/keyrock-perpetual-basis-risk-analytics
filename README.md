# Perpetual Basis and Funding Risk Analytics

Synthetic-data learning project built to prepare for the Keyrock internship. Not production or employer work.

## Problem
Measured spot versus perpetual basis and funding payments through time, quantifying carry and liquidation distance for hedged positions.

## Approach
- Modelled inventory exposure under price shocks, translating market moves into clear risk limits and required hedge adjustments.
- Documented assumptions and failure modes in reproducible notebooks style reports, supporting review by traders and risk owners.

## Architecture
```mermaid
flowchart LR
 A[Synthetic records] --> B[Validation and deduplication]
 B --> C[Grouped analytics]
 C --> D[Summary and flags]
 B --> E[Monitoring: flagged rate]
```

## Run
`python3 main.py` and `python3 -m pytest -q`

## Metrics and monitoring
Accepted count, flagged identifiers, per-group count, total and mean. In production: freshness, flagged rate, latency and drift alerts.
