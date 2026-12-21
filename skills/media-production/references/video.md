# Stream preservation and timing

[FFmpeg stream selection](https://ffmpeg.org/ffmpeg.html#Stream-selection) and [ffprobe](https://ffmpeg.org/ffprobe.html). Local reference build 9.0.2.

```sh
ffprobe -v error -show_streams -show_format -show_chapters -of json input.mkv
ffmpeg -v error -xerror -i delivery.mp4 -map 0:V -map '0:a?' -f null -
```

- Compare input and output stream inventories including languages, dispositions, rotation, sample aspect, color tags and HDR side data. Automatic selection can drop tracks. Uppercase `V` excludes attached pictures. Map mandatory audio explicitly without `?`. Map filtered outputs by label. Check subtitle, attachment and chapter support separately.
- Prefer stream copy for compatible remuxes. Exact cuts between keyframes usually need decoding and re-encoding. Check the first displayed frame and audio onset. With variable-rate material inspect presentation timestamps around edits. Average rate alone cannot establish cadence. Avoid forcing a rate unless required.
- For concat, match codec configuration, time bases and stream order or normalize segments first. For filter concat reset segment timestamps while preserving deliberate A/V offsets. Check drift at the end.
- For overlays compare decoded counts with `ffprobe -v error -count_frames -show_entries stream=nb_read_frames -of compact FILE`. A two-second 24 fps test produced 49 frames after compositing. Inspect timestamp rounding, filter EOF policy and output synchronization. In that equal-length test `overlay=shortest=1` with `-fps_mode passthrough` restored 48. A shorter overlay would truncate the main video with that policy.
- Inspect `-h encoder=NAME`, `-hwaccels` and supported filters. Test actual decode → filter → encode on the host. Device transfers, depth conversion and software fallbacks can erase speed gains. Compare wall time, gradients, motion and tags against software. If acceleration fails, retain the target format and try software.
