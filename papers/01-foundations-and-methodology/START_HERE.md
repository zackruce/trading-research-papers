# Running the ICT research campaign

The first campaign uses the Databento CME NQ.FUT and GC.FUT OHLCV-1m exports from 2020–2024. NQ runs first, then GC. GC January 2025 can be kept as additional unseen data for follow-up. A 1-minute chart and morning New York windows are provisional research choices. No funded trading or new data orders are part of this campaign.

## Already-purchased data

Place the original Databento Download Center ZIPs or extracted job directories under `data`. Keep `metadata.json` and any symbology files with each job. The program can read the original compressed CSVs. Databento documents a 30-day redownload window at no additional charge.

```powershell
python -B -m ict_research
```

The command finds matching job metadata and normalizes the outright contracts by prior-session volume. It writes per-instrument normalization details, a study report and a trade ledger under `runs`. Subsequent runs skip a finished report. Use a new `--runs` location if the data or experiment changes.

If an archive is already on your machine, it works offline. The optional account command below lists or redownloads existing matching CME jobs. Use your own network-enabled terminal. Verify the official Databento SDK is available, then enter your key only at the masked local prompt.

```powershell
python -m pip install databento
python -B -m ict_research.databento_existing --download
```

The SDK command checks account jobs and accepts ready NQ/GC CSV downloads. It never submits a new batch or streams billable data.

[Download Center](https://databento.com/docs/portal/download-center) · [Historical API authentication](https://databento.com/docs/api-historical/basics/authentication?lang=python)

## What the study tests

- NQ uses 09:30–12:00 New York time, a 40-tick stop and an 80-tick target. GC uses 08:20–11:00 New York time, a 25-tick stop and a 50-tick target. Both use one contract, a provisional $5 round-trip fee, one tick of initial adverse market-fill slippage and one tick of target penetration. Confirm broker-specific fees before interpreting results.
- The signals use previous complete morning-window levels on the same contract. Compare sweep/reclaim alone, sweep plus a confirmed market-structure shift, and the addition of an FVG retrace. Controls are a range breakout and five session- and side-matched random-entry seeds.
- The program screens 2022 and 2023, picks at most one candidate before evaluating 2024, then runs an uncertainty estimate over blocks of five trading sessions and stresses fills at two and four ticks of slippage. Minimum coverage and trade counts appear in the report. Passing the first simulator sends a candidate to independent execution replay.
- One-minute OHLCV can test bar-based setups and conservative order sequencing. Queue position, spread behavior, and intrabar order priority require finer data. The first study models orders from a confirmed signal at the next available modeled bar open. Live timing may differ on a shared bar boundary.

## Verification and the 23-project queue

```powershell
python -B -m unittest discover -s tests -v
python -B -m ict_research.campaign NQ --demo --output runs/nq-demo
python -B -m ict_research.campaign GC --demo --output runs/gc-demo
python -B -m ict_research.repositories
```

The demo reports use generated fixtures. The repository runner checks out public repositories sequentially and records the commit and static checks. It keeps a resumable checkpoint in `runs/repository-audit.json`. Individual dependency installation, behavioral smoke tests, and engine adapters require their respective runtimes and vetted setup steps.

The local NQ and GC archives have now been processed. Both fixed studies reached `no_development_candidate`. The 2024 holdout was reserved and no setup advanced to paper alerts. See [campaign results](runs/ICT_Campaign_Results.md) for the tested variants and exact repository status.

The current machine's repository checkpoint is `runs/repository-audit-local.json`. To resume its checkout and metadata checks, run `python -B -m ict_research.repositories --checkpoint runs/repository-audit-local.json`. The original `runs/repository-audit.json` records the earlier environment. For the separate sandboxed fixture runner, see the reproduction section of the campaign results.

## Multi-timeframe edge research

The separate [edge report](runs/ICT_Edge_Research.md) covers 5-minute, 15-minute, 1-hour and 4-hour triggers and the opening-breakout study. The Python environment for these commands requires NumPy and Polars. The result directories record the locked rules, data hashes and execution assumptions.

```powershell
python -B -m ict_research.multiframe --output runs/mtf-v1
python -B -m ict_research.session_edge
python -B -m ict_research.edge_summary
```

The approved newer Databento batch is downloaded to the private local app data folder. The new-data runner takes the verified ZIP and a separate private directory for normalized bars. It resumes the existing `session-edge-v1` plan. The acquisition journal also permits an already-submitted batch to resume independently of the browser.

