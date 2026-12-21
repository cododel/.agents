# Mix and measurement

[FFmpeg filters](https://ffmpeg.org/ffmpeg-filters.html), local help 9.0.2. Use SoX for supported standalone effects or Python for sample-level analysis. Check sample type, axis order and channel layout before arithmetic.

- Resample to a common clock and align by timestamps or measured transients. Resetting each stream independently can erase intentional offsets. Check dialogue at the start and end, gaps, fades and mono compatibility.
- `amix` sums signals, while separate output maps retain selectable tracks. In 9.0.2 `amix` normalizes by default and changes gain as inputs end. Choose weights, duration and dropout behavior deliberately. With normalization off leave peak headroom. Accumulate in float before quantizing.
- Measure the delivered encode. Example for the first track with illustrative targets only.

```sh
ffmpeg -hide_banner -i out.m4a -map 0:a:0 -af loudnorm=I=-16:TP=-1.5:LRA=11:print_format=json -f null -
```

Read **input** integrated loudness and true peak from stderr. For two passes feed input I, TP, LRA and threshold into corresponding measured fields plus target offset as `offset`. Keep upstream processing identical. Check whether linear mode fell back to dynamic and set output sample rate explicitly. Silence or very short audio may give non-finite measurements. Inspect samples for clipping and listen across joins. A compliant peak cannot rule out distortion baked into the source.
