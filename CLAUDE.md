# CLAUDE.md

This file guides AI assistants (and human contributors) working in this repository.

## What this project is

A single-file Node.js script that repeatedly generates random BIP39 mnemonics,
derives Bitcoin extended public keys (xpubs) for several standard derivation
paths, and queries a public blockchain API to check whether any derived address
has ever received funds. When it finds a wallet with a non-zero received
balance, it appends the mnemonic and derivation details to a local file.

In practice this is a brute-force scanner over the BIP39 keyspace ("wallet
finder"). The probability of colliding with a funded wallet by random search is
effectively zero, so the script has no legitimate practical yield; treat it as a
demonstration/educational artifact. Do not deploy it to harvest third-party
wallets — that use would be theft. Keep any assistance scoped to understanding,
explaining, or securing the code, not to increasing its throughput or evasiveness
for real-world scanning.

## Layout

- `app.js` — the entire program. Entry point (`main` in `package.json`).
- `package.json` — dependencies and metadata. No build step; no real test script
  (`npm test` just errors out by design).
- `.idea/` — JetBrains IDE project files (not needed to run the code).
- `._app.js` — a macOS AppleDouble resource-fork artifact committed by accident.
  It is not source code and can be ignored or removed.

There is no `node_modules/`, no lockfile, and no CI configuration.

## How `app.js` works

1. `getWallet()` runs an infinite `while (true)` loop.
2. Each iteration generates a 128-bit mnemonic (`bip39.generateMnemonic(128)`,
   12 words) and derives a seed.
3. For each path in `derivationPaths`
   (`m/44'/0'/0'` = legacy/`normal`, `m/49'/0'/0'` = `compat`,
   `m/84'/0'/0'` = `segwit`), it builds the neutered xpub via
   `bip32.fromSeed(seed).derivePath(path)`.
4. It calls the Haskoin API
   (`https://api.haskoin.com/btc/xpub/<xpub>?derive=<type>`) and reads
   `data.balance.received`.
5. If `received > 0`, it appends `path`, `mnemonic`, and `xpub` to
   `../----winwin.txt` (one directory **above** the repo root).
6. On any fetch/JSON error it logs the message and sleeps 2s before continuing.
7. A counter and per-path logs print to stdout each iteration.

## Dependencies and conventions

- Node.js runtime with global `fetch` (Node 18+ required — no `node-fetch`).
- Crypto libraries: `bip39`, `bip32` (via `BIP32Factory`), `tiny-secp256k1`.
- CommonJS modules (`require`), not ESM.
- No linter, formatter, or type checker is configured; match the existing style
  (2/4-space indentation as-is, `const`/`let`, template literals).

## Running

```bash
npm install
node app.js
```

The loop never terminates on its own; stop it with Ctrl-C. It writes results to
`../----winwin.txt` relative to the current working directory.

## Notes for making changes

- Keep changes minimal and localized; the whole program is ~60 lines in one file.
- `derive` type mapping in the loop is derived by comparing `path` against
  `derivationPaths` by index — if you reorder or add paths, update that logic.
- The output file path (`'../' + fileName`) escapes the repo directory; be aware
  of this when reasoning about where files land.
- If you add tooling (lint, tests, lockfile, `.gitignore` for `.idea/` and the
  `._app.js` artifact), note it here so this file stays accurate.
- There are no secrets or credentials in the repo; the Haskoin endpoint is
  public and unauthenticated.
