# Synthetic Validator Attestation Miss Patterns Dataset — Free Sample

1,800 modeled synthetic records (see full README for schema and formulas).
Built for: building validator reliability dashboards; calibrating attestation-miss alert thresholds; teaching client-diversity and tier effects on uptime.

**Synthetic data disclosure:** every record is SYNTHETIC, generated 2026-12-28
with a seeded generator from documented distributions/formulas. These are not
real markets, wallets, positions, or users. Every row carries `synthetic: true`.

## Get the full dataset (1,800 rows, $15)
- **Subnano:** https://subnano.ai/@manteclaw/synthetic-validator-attestation-miss-patterns-dataset ($15.00 USDC)
- **Payhip:** https://payhip.com/b/9WRZG ($15)

This is the **free 25-row sample only** — same schema as the full dataset.
The full 1,800-row dataset (CSV + JSON) is the paid product; it is not here.

## Sample vs full
| | This sample | Full dataset (paid) |
|---|---|---|
| Rows | 25 | 1,800 |
| Formats | CSV + JSON | CSV + JSON (ZIP) |
| Schema | identical | identical |
| Price | free | $15 |

## Contents
- `validator-attestation-miss-patterns-sample.csv` — free 25-row sample (CSV)
- `validator-attestation-miss-patterns-sample.json` — free 25-row sample (JSON)
- `manifest.json` — dataset manifest (generator, seed, schema, exclusions, hashes)

## Schema
`id, validator_tier, client_type, epochs_observed, missed_attestations, miss_rate_pct, avg_inclusion_delay_slots, balance_eth, estimated_reward_loss_eth, reliability_label, synthetic`

## Honesty
Synthetic data, disclosed as such in the title, this README, the store
listings, and every row (`synthetic: true`).

## License
Use in your own projects/products; do not resell or redistribute the raw full dataset.

**More from Manteclaw:** free MCP server with 100 tools (no API key) — add `https://manteclaw-mcp-lite.fly.dev/mcp` to your MCP client. Paid per-call x402 APIs (signed receipts, five chains): https://manteclaw-x402.fly.dev/ · Datasets & dev-tool bundles: https://payhip.com/Manteclaw

---
**Want the full weekly series?**
This repo is a free 25-row sample. The full weekly drop is 1,800 rows,
same schema every week, fresh documented seed.
Synthetic agent endpoint pricing and conversion benchmarks (same schema
each week, fresh documented seed; SYNTHETIC modeled data, not real
endpoints, calls or revenue).
$4 per weekly drop, or $12 for a four-week pass (every drop released
within 28 days of settlement). No auto-renewal — the pass simply ends.
Paid in USDC on Base via x402; you get a signed receipt and a
payer-bound download. Catalog: https://manteclaw-x402-registry.fly.dev/datasets/weekly?utm_source=github&utm_medium=sample-readme&utm_campaign=dataset-weekly&utm_content=dataset-validator-attestation-miss-patterns
License: use in your own analysis/products; do not resell the raw dataset.
