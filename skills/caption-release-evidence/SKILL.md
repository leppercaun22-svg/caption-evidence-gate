---
name: caption-release-evidence
description: Gate caption proof for a delivered video using explicit observations.
---
# Release evidence: DELIVERY-PROOF
Separate the source script, candidate SRT, rendered video, and listener/visual reviews. A manifest or receipt records what was retrieved or built, not whether the final audio was heard or text was legible. Require exact file identifiers, actual rendered duration and complete decode, cue bounds and order, transcript comparison, actual audio/visual review, and approved rights before calling a release ready. Any unknown item is a HOLD, not FAIL or PASS. Do not overwrite an approved version with an unreviewed edit; output a new candidate and preserve the original.

Fictional example: source 30 seconds, candidate has all text and ordered cues, rendered file is 25 seconds. It is not complete. If all text and timestamps pass but nobody has listened to the rendered audio, mark AUDIO UNKNOWN and HOLD release. A local tool may prove its own deterministic checks, not legal rights or audience response.
