# Caption Evidence Gate — open-source Knowledge Pack

Three independent, original, portable workflow notes for preventing silent errors in video caption handoffs: TRIM-CLOCK (source/clip timing origin), TEXT-DELTA (meaning, numbers, negation), DELIVERY-PROOF (actual rendered evidence and release state). All examples synthetic; no client or studio assets, private data, copyrighted music, or account credentials. Published under the Apache-2.0 license (see LICENSE) and entered into the Knolo Open-Source Challenge on December 24, 2026 (submission: https://github.com/HiveForensics-AI/knolo-core/issues/294#issuecomment-8043584552). Built with AI assistance under Leppswares.

## Verified demonstration
- Knolo CLI 6.2.11, box 0.1.2 and MCP 0.2.4 (exact dependencies in tooling); local build and verify succeeded.
- Pack SHA-256: `4a7e3ba76d897db3a9ab235b4fdf287f0be22d4dec381e6f6966bb42c67174b2`
- State root: `sha256-c1bb6d56f88a1a72b6a26fed47e443f3b7b86658e22d6dfad30087d4c7d34eab`
- Independently mounted exported pack with no source roots in a fresh reader; three MCP `knolo_search` queries each returned the intended single note, with one receipt. Each redacted portable receipt verified and produced a citation against the exact image. A byte-altered image was rejected (byte digest mismatch).
- This verifies retrieval and pack integrity, **not** factual truth, actual media quality, legal clearance, or application of the rules by another agent. Not deployed in the studio.

## Reverify the supplied proof
From this directory, install the pinned tooling (no lifecycle scripts) using `npm ci --prefix tooling --ignore-scripts --no-audit --no-fund` in a disposable sandbox. Run:
```
for file in evidence/*.receipt.json; do
  tooling/node_modules/.bin/knolo receipt verify "$file" --pack skills.v5
  tooling/node_modules/.bin/knolo receipt cite "$file" --pack skills.v5
done
```
The three receipts and their original verification/citation outputs are included. SHA-256 and state root above are exact. Do not treat a successful receipt as proof of an answer sentence.

## References and contest status
- Challenge: https://github.com/HiveForensics-AI/knolo-core/issues/294
- Pack mount: https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/guides/pack-share-mount.md
- Receipt verification: https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/guides/receipt-bundle.md
- Public contest deadline December 28; five places ($400/$250/$150/$100/$100), judged competitive prize, no guarantee. Judging follows the December 28 deadline; no prize or payout is confirmed. No fee was paid and no private data was shared for this entry.
