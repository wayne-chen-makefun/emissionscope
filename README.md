# EmissionScope

**Real-time health monitoring and incentive-integrity analytics for Bittensor subnets.**

EmissionScope reads live mainnet state directly from a public Bittensor RPC endpoint — no API key, no wallet, no local node — and turns raw on-chain storage into something operators, validators, stakers and subnet owners can act on:

- a **transparent health score (0–100)** for every subnet, and
- **anomaly flags** for the failure modes that quietly waste emissions and stake: stalled mechanism steps, price/EMA divergence, emission–liquidity mismatch, thin liquidity, low participation and dormant subnets.

Built for the **2026 Bittensor Global Hackathon (HackQuest)**, **Track 2 — Developer Tools & Infrastructure**.

> Source code: download `emissionscope-source.zip` in this repo and unzip, then follow Quickstart.

## Quickstart

```bash
pip install -r requirements.txt
python -m emissionscope scan
python -m emissionscope subnet 8
python -m emissionscope anomalies
python -m emissionscope report --out out
python -m emissionscope snapshot --dir snapshots
python -m emissionscope trend snapshots/old.json snapshots/new.json
```

## How it works

1. **Data** — queries the SubtensorModule pallet over HTTPS JSON-RPC (https://entrypoint-finney.opentensor.ai) using substrate-interface. Per subnet: pool reserves, EMA prices, swap volume, per-epoch emissions, tempo, blocks since last step, UID counts, registration block.
2. **Scoring** — five sub-scores with fixed published weights. Emissions converted to TAO terms at pool-implied spot price before comparing shares.
3. **Reporting** — CLI tables, JSON export, self-contained HTML dashboard.

### Health score (weights)
Liquidity 25 · Activity 20 · Participation 20 · Price stability 15 · Emission efficiency 20

### Anomaly flags
STALLED (no step >2x tempo), PRICE_DIVERGENCE (>10% from EMA), EMISSION_MISMATCH (emission share >1% but <1/4 in liquidity share), THIN_LIQUIDITY (<10 TAO, old subnet), LOW_PARTICIPATION (<25% UID slots), DORMANT (zero swap volume).

## Disclosure
New project created during the hackathon (December 2026) with AI assistance (Muse); formulas published above and in emissionscope/metrics.py. MIT license.
