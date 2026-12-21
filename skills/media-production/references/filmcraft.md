# FilmCraft • editable cuts

Source review, [0.21.1 CLI](https://github.com/storytold/filmcraft/blob/v0.21.1/apps/filmcraft-cli/src/main.rs). Examples use staged paths.

```sh
filmcraft-cli --project cut.fcproj inspect sequence
filmcraft-cli commands timeline --json
filmcraft-cli --project cut.fcproj run edits.jsonl --save-as next.fcproj
filmcraft-cli --project next.fcproj render --seconds 2 --out check.png
filmcraft-cli --project next.fcproj export proof.mp4
```

- Inspect the active sequence, rate, tracks, source links, mute/solo and in/out before writing. Use `describe ID` against that project to see parameters and current enablement. `probe` top-level duration is ticks at 254016000000 per second. Plan cuts on the sequence's rational frame grid. Check both sides of each cut and linked audio offsets.
- Supply one `{"id":"…","params":{}}` per line. Background jobs normally finish before the next line. Avoid `wait:false` for dependencies. Default failure stops and skips final save. `--keep-going` can leave a partial edit. Inspect earlier side effects even if no project was saved.
- Confirm range and active sequence again after reopening. Offline sources can produce a playable file with placeholders, `offlineMedia`, stderr warnings and exit 1. Reject that proof, relink originals, save a new revision and rerender affected intervals. Reserve `--allow-offline` for intentionally incomplete previews. Try `--gpu-rendering off` to isolate rendering discrepancies.
