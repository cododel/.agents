# Artwork interchange

- Keep a live-text SVG master. Resolve fonts, external images, CSS and referenced symbols in the target renderer. Embed only permitted assets. For portable outlines create a derivative after checking shaping, bidirectional order, ligatures and line breaks.
- Specify viewBox, intrinsic size and intended physical units. Check whether the recipient fits the page or crops to drawing bounds. Shadows, filters, markers and thick strokes extend past geometric paths. Compare a full page with a tight export before batching icons.
- Use local Inkscape help for page, object ID and drawing export options. Check whether other objects overlapping the export region are included. Namespace IDs when combining fragments, including clip, mask and gradient references.
- Cairo is useful for deterministic drawing to multiple surfaces. Verify transparency groups and effects after PDF/SVG export. Zoom in to detect rasterized text or paths and render at final display size to catch hairline loss.
