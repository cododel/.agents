# DesignCraft • layout

Source review, 0.23.0 [arguments](https://github.com/storytold/designcraft/blob/v0.23.0/apps/designcraft-cli/src/args.rs) and [execution](https://github.com/storytold/designcraft/blob/v0.23.0/apps/designcraft-cli/src/commands.rs).

```sh
designcraft-cli commands
designcraft-cli run --in layout.designcraft --scale 0.5 --all-pages proofs/ --export proof.pdf
```

- Use `run --help` for local export syntax. `--cmd ID=JSON` can reference previous results via `$N.path`. Protect the dollar sign from shell expansion. Inspect the whole threaded story before replacement. Check overset, page flow, substituted fonts and placed image links after reflow.
- Order matters. Put `--page` before the intended raster export, `--scale` before raster or all-pages output and `--pdf-options` before its PDF. Parse each JSON line, including `wrote` paths. For `script` failures reconcile `completed`, `results`, `failedIndex` and `failedCommand` before continuing from a verified copy. MCP batch validation gives no rollback guarantee here.
- Save a native revision alongside the PDF when editability matters. Treat placed graphics as potentially linked. Package assets or embed where supported and reopen in an isolated directory without access to the originals. Inspect the exported PDF independently, including page boxes and bleed.
