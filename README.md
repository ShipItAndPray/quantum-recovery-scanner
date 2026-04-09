# Quantum Recovery Readiness Scanner

Local-only MVP for scoring whether a Bitcoin wallet portfolio is operationally ready for a future post-quantum migration path that depends on strong recovery artifacts.

## Live Demo

https://shipitandpray.github.io/quantum-recovery-scanner/

## Why this exists

Most Bitcoin post-quantum discussion stops at protocol theory. This project focuses on the uglier operational question: if migration pressure arrives, which wallets are actually recoverable, and which ones only look fine until you need to rebuild them under stress?

## What it does

- Scores `Quantum exposure` from script type, public-key exposure, and address reuse
- Scores `Recovery confidence` from seed backups, passphrase handling, descriptors, xpubs, derivation notes, cosigner metadata, and drill recency
- Blends both into `Migration readiness`
- Adds a three-mode stress test: `Advisory`, `Migration Window`, and `Emergency Freeze`
- Ranks wallets by urgency and lets you inspect one focused wallet deeply instead of reading a long flat list
- Ships with three editable sample portfolios
- Re-runs automatically after input edits pause briefly
- Runs entirely in the browser with no dependencies and no backend

## How to use it

1. Start with one of the included sample portfolios.
2. Paste or edit your own wallet inventory JSON.
3. Switch between `Advisory`, `Migration Window`, and `Emergency Freeze`.
4. Use the ranked wallet focus view to see which wallet deserves attention first.
5. Copy or download the generated report.

## Run it

From this directory:

```bash
python3 -m http.server 4278
```

Then open:

```text
http://localhost:4278
```

The app is a single static `index.html`, so GitHub Pages can serve it directly.

## Input shape

Use a top-level object with a `wallets` array. Each wallet can include:

- `label`
- `seedBacked`
- `bip39PassphraseUsed`
- `passphraseDocumented`
- `descriptorsBackedUp`
- `xpubBackedUp`
- `derivationPathDocumented`
- `cosignerMetadataBackedUp`
- `recoveryDrillMonthsAgo`
- `accounts`

Each account can include:

- `label`
- `balanceBtc`
- `address`
- `scriptType`
- `pubkeyExposure`: `none`, `possible`, `known`
- `addressReuse`: `none`, `low`, `medium`, `high`
- `notes`

If `scriptType` is omitted, the app infers it from the address prefix when possible.

## Product direction

This is not meant to be a generic dashboard. The useful wedge is operational triage:

- which wallet is most exposed if migration urgency appears
- whether seed-based recovery is actually believable
- what the next concrete operator actions should be
- how different assumptions change the ranking

## Tech

- Single-file static app
- No build step
- No backend
- Browser-only persistence via `localStorage`

## Caveats

- This is a heuristic operator tool, not a chain indexer.
- It does not verify addresses or seeds cryptographically.
- It does not replace wallet-specific recovery testing.
- Scenario modes are product assumptions for planning, not protocol predictions.
