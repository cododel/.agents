# Verification and review

## Establish coverage

Survey the whole source independently of the replacement list. Sample apparent gaps, cuts, short inserts and low-confidence areas. A filter showing only known text can hide missed scenes. Track which intervals were discovered, treated, intentionally preserved or left uncertain.

Use the final decoded video for acceptance. Inspect first and last visible frames of each track and the adjacent frames on both sides where available. Include one-frame appearances, camera starts and stops, rapid motion, overlaps and transitions between repair methods. A sparse OCR pass can miss a single frame.

## Look for failures

| Risk | Useful evidence | How to decide |
| --- | --- | --- |
| Original lettering survives | Source-script OCR, unchanged contours at known stroke positions, sudden matches between source and output | Inspect crops in context. Shared characters, digits, icons and retained names can trigger false alarms. |
| Translation missing or early | Visible source ink compared with translated ink and the intended reveal | Check surrounding frames, including partial words, fades and occlusions. |
| Visible patch or erased artwork | New straight edges, abrupt texture changes and broken lines on the clean background | Compare against the same source frame and a registered neighbor before adding type. |
| Sliding, jitter or flicker | Relative motion of text and independent landmarks, changes within aligned repairs | Separate intentional impacts and lighting changes from alternating jumps or accumulated drift. |
| Wrong layer order or color | A moving object disappears under type, or saturated lettering remains during a monochrome flash | Follow the object across the full overlap and compare local brightness and color with the source. |
| Layout error | Crowded margins, collisions, clipping, distorted proportions | Inspect the most constrained frame at delivery resolution and normal viewing size. |

Calibrate alerts on stable material at delivery resolution. Treat detections as review candidates. For same-script translation, compare expected wording and original contours. Inspect samples outside the flagged set to catch false negatives.

## Check speech and subtitles

Choose checks for the requested tracks. Include passages outside scenes with visible text.

- **Performance.** Compare the source, isolated voice, background and final mix on one timeline. Match perceived loudness when judging alternative takes. Check for missing, repeated or mispronounced lines against the approved script. Listen at normal speed across joins, quiet passages, changes of emotion and the ending. Check intelligibility at low volume and in mono where relevant.
- **Timing against picture.** Compare the audible word or action with its intended cue in the decoded video. Allow for deliberate offsets. Include starts, pauses, endings, overlaps and difficult cuts throughout the program. Distinguish measured onsets from estimated word timings. Check visible mouth movements separately when lip sync is required.
- **Timing through export.** Compare the decoded delivery with the approved mix at several points from start to finish using presentation times. For a constant offset, inspect stream start times. For growing drift, check time bases and sample rates. For a local jump, inspect the surrounding edits. Matching durations can hide all three.
- **Subtitles.** For captions of the dub, follow the final edited speech and approved spellings. Recheck affected cues after pickups or cuts. Look for omissions, leaked directions, unintended overlaps, unreadable timing, awkward breaks, early punchlines and collisions with graphics or credits in the target player.
- **Acceptance.** Verify the intended audio track, channel layout, loudness and true peak on the encoded file. Report what was measured, what was heard and which intervals remain unchecked. Give timestamps for unresolved issues.

## Review and handoff

- For long videos, a synchronized viewer can show source, previous version, mask, cleaned background and translation on one clock. Offer normal speed, slow motion, frame steps, text-only playback, searchable labels, suspect timestamps and enlarged crops. Keep skipped frames accessible on pause. Test seeking, synchronization and version changes.
- Check the output independently of the renderer's own tracking data. When delegation is authorized, a fresh reviewer can compare source and result before seeing the repair choices. Recheck fixes, neighboring frames, joins and other uses of shared templates.
- Verify timestamps, cadence, duration, stream selection and full decoding. Report automated coverage, visual samples, confirmed defects and remaining uncertainty separately. Give a time and affected label for unresolved issues. A clean scan alone cannot certify every frame.
