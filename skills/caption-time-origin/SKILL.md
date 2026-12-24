---
name: caption-time-origin
description: Resolve caption timestamps when delivering a trimmed video.
---
# Caption time origin: TRIM-CLOCK
A cue timed to the full recording is not necessarily timed to a trimmed export. Require the clip's exact source start and end, exported duration, and the cue time origin. For source-relative cues fully within the clip, candidate clip time equals source time minus source start. Do not shift a cue already relative to the clip. For crossing cues, hold for a listening check rather than guess missing words. Require every retained cue to have start < end and lie within the actual export duration. If origin is undocumented, return HOLD even when numeric times appear plausible.

Fictional example: source clip spans 20.000 to 32.000 seconds. A source-relative cue 21.250 to 23.000 translates to 1.250 to 3.000. The same cue labelled export-relative would be out of bounds for a twelve-second cut; do not silently translate it. A claimed twelve-second export actually measuring ten seconds is not complete.
