# DP-RESEARCH-01 — Public Sanitized Evidence

This repository is a **public, sanitized evidence drop** for external main-brain review of `DP-RESEARCH-01`.

## Scope

- Study: `DP-RESEARCH-01 — Post-Gate Shadow 40 Decision Exploratory Study`
- Frozen sample: DP-LIVE-10C ledger rows `532–571`, `n=40`
- Data: local offline copy, `571` lines, `733,811` bytes, SHA256 `275ADE9727336A6F9235E00C45AAFF263764095B3E7C71F7719C9631F4F9B344`
- Status: exploratory, in-sample only. Not Live approval, not OOS validation, not a claim of stable profitability.

## Raw Links

Base: `https://raw.githubusercontent.com/linx2568/dp-research-01-evidence/main/docs`

- Report: `https://raw.githubusercontent.com/linx2568/dp-research-01-evidence/main/docs/DP-RESEARCH-01-REPORT.md`
- Decision table: `https://raw.githubusercontent.com/linx2568/dp-research-01-evidence/main/docs/DP-RESEARCH-01-decisions.csv`
- Machine summary: `https://raw.githubusercontent.com/linx2568/dp-research-01-evidence/main/docs/DP-RESEARCH-01-summary.json`
- Data dictionary: `https://raw.githubusercontent.com/linx2568/dp-research-01-evidence/main/docs/DP-RESEARCH-01-data-dictionary.md`
- Manifest: `https://raw.githubusercontent.com/linx2568/dp-research-01-evidence/main/docs/DP-RESEARCH-01-MANIFEST.json`
- Cumulative PnL: `https://raw.githubusercontent.com/linx2568/dp-research-01-evidence/main/docs/DP-RESEARCH-01-charts/cumulative-pnl.png`
- Per-decision PnL: `https://raw.githubusercontent.com/linx2568/dp-research-01-evidence/main/docs/DP-RESEARCH-01-charts/per-decision-pnl.png`
- PTB basis scatter: `https://raw.githubusercontent.com/linx2568/dp-research-01-evidence/main/docs/DP-RESEARCH-01-charts/ptb-basis-scatter.png`
- PTB basis histogram: `https://raw.githubusercontent.com/linx2568/dp-research-01-evidence/main/docs/DP-RESEARCH-01-charts/ptb-basis-histogram.png`
- Basis vs model gap: `https://raw.githubusercontent.com/linx2568/dp-research-01-evidence/main/docs/DP-RESEARCH-01-charts/basis-vs-model-gap.png`

## SHA256

See `docs/DP-RESEARCH-01-MANIFEST.json` for the authoritative file list and per-file SHA256. The public copy of the manifest adds only `public_repo`, `raw_base` and `public_paths`; the research artifacts themselves are byte-identical to the local set.

## Sanitization

The public set contains no production SSH address, hostname, credentials, trading keys, user-home path or private repository content. Source labels use `%TEMP%` placeholders. No production Shadow state was read or written for this study.

## Isolation

- No SSH to production VPS.
- No read/write of production Shadow files.
- No `dp-shadow` restart or redeploy.
- No `dp-live` start.
- No Kill Switch change.
- No trading credentials loaded.
- No real orders.
- Main project repository remains uncommitted and unpushed.
