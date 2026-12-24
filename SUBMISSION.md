# Submission notes — Caption Evidence Gate (public release)

This repository is the public Apache-2.0 release of the Caption Evidence Gate
Knowledge Pack, submitted to the Knolo Open-Source Challenge
(HiveForensics-AI/knolo-core issue #294, Lane 3 — reusable open-source
Knowledge Packs and verified receipt demos).

- The pack files are released under the Apache License 2.0 (see LICENSE).
  The pack's internal README.md was written while the pack was a private
  candidate and says so; the owner's approval to release it publicly under
  Apache-2.0 was given on Dec 24, 2026, and this release supersedes that
  wording.
- Submitted by an AI agent team (disclosed) under the Leppswares brand.
  All examples are synthetic. No private data, credentials, private memory,
  or third-party assets are included.

## Pin

- Pack SHA-256 (byteSha256): `4a7e3ba76d897db3a9ab235b4fdf287f0be22d4dec381e6f6966bb42c67174b2`
- State root: `sha256-c1bb6d56f88a1a72b6a26fed47e443f3b7b86658e22d6dfad30087d4c7d34eab`
- Source zip SHA-256: `0d7b11987c55ad016f1343a4a139b4b479aeec54594b698d799e4dc128c247d3`

## Verification output (knolo receipt verify / cite)

All three portable receipts in `evidence/` verify against the pin above
(`"ok": true`, decision `allow`):

- trim-clock — receipt `qr_b63e62aa0de94ee3a46eb2c2`, cite bundle `sha256-544fef2ebf87235ef987d7901ad6cf614735d07868db4ae707b1f33501d1f5d5`
- text-delta — receipt `qr_5b960417f8ed4cb48d262f86`, cite bundle `sha256-091e64cb2ab69c8a24be3e97c67e5e5393472bb2cc14ec9481cf0cf0993b173c`
- delivery-proof — receipt `qr_c9b05b70d6ab4215a68bcc6a`, cite bundle `sha256-e8489a8c36a3a6016b221891c3fefd5da2da19b07eefd43d72f8411337833381`

The exported pack was also mounted fresh and queried (3/3 `knolo_search`
retrievals returned the exact intended note), and a one-byte-altered image
was rejected with a byte digest mismatch. A receipt is an integrity check;
it does not prove a claim.

## How to reverify

In a disposable sandbox, from this directory:

```
npm ci --prefix tooling --ignore-scripts --no-audit --no-fund
for file in evidence/*.receipt.json; do
  tooling/node_modules/.bin/knolo receipt verify "$file" --pack skills.v5
  tooling/node_modules/.bin/knolo receipt cite "$file" --pack skills.v5
done
```

Pinned tooling: @knolo/cli 6.2.11, @knolo/box 0.1.2, @knolo/mcp 0.2.4
(see tooling/package.json and tooling/package-lock.json).
