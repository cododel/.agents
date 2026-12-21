# EffectCraft • compositing

Source review, [0.27.0 CLI](https://github.com/storytold/effectcraft/blob/v0.27.0/apps/effectcraft-cli/src/main.rs). Check local support before running a batch.

```sh
effectcraft-cli info --project scene.ecproj --json
effectcraft-cli props Main '#1' --flat --project scene.ecproj
effectcraft-cli run --commands edits.json --project scene.ecproj --save-as v2.ecproj
effectcraft-cli render-frame --project v2.ecproj --comp Main --time 1 --transparent --out proof.png
```

- Explicitly select the project or start with `--empty`. Ordinary CLI defaults to demo, MCP to empty. Resolve the composition and current layer after reordering. Quote selectors containing `#`. Sample `get` at the intended time to distinguish a key, an expression and a static value.
- `commands --filter TEXT` lists engine operations. UI-only actions need a frontend. `run --commands` takes an array or JSON Lines of `{"command":"…","params":{}}`. Inline pairs run first. Reopen the saved file to verify the changed properties. Treat exports already written before a failure separately.
- MCP contact sheets do not imply a CLI `times` parameter. Loop over `render-frame` at key times. For delivery set comp, range, resolution, channels and audio deliberately. Relative render output resolves from the working directory. Missing footage normally fails movie rendering. Repair paths instead of using `--allow-missing`. Test alpha in the actual destination over two backgrounds.
