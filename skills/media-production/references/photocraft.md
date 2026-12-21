# PhotoCraft • layered files

Source review, 0.24.6 [arguments](https://github.com/storytold/photocraft/blob/v0.24.6/apps/photocraft-cli/src/args.rs) and [batch implementation](https://github.com/storytold/photocraft/blob/v0.24.6/apps/photocraft-cli/src/batch.rs).

```sh
photocraft-cli info input.psd --detail
photocraft-cli run input.psd --out roundtrip.psd
photocraft-cli info roundtrip.psd --detail
photocraft-cli run roundtrip.psd --out composite.png
```

- For a complex PSD first qualify a no-edit round trip. Compare hierarchy, visibility, clipping, masks, smart objects, text runs, fonts, effects, mode and depth. Check the composite against a trusted preview. If features drift, keep the master intact and change the editor or agree on a reduced deliverable.
- Insert repeated `--cmd ID --params JSON` before `--out` using supported engine commands. Inspect each JSON result. Reopen and check the edited region plus unchanged layers. Avoid `--no-maximize-compatibility` for interchange. Merged-only readers can show a white placeholder. TIFF defaults to flat unless layer data is requested with `--tiff-layers`.
- `batch --help` describes actions and naming. Recursive inputs share one output directory. Precompute unique names including same-stem files. Format determines bytes even with custom extensions. Read successes, failures and skipped counts plus `--error-log`. `--stop-on-error` can leave later inputs unattempted. Retry a separate subset, preserving serial-name mapping.
