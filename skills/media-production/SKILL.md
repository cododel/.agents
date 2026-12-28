---
name: media-production
description: Create, edit, convert, batch-process or verify local video, motion graphics, 3D renders, audio, voice-over, dubbing, subtitles, raster or vector images, layered PSDs, print layouts and PDF reports using CLI tools or scripts. Use for actual media deliverables in any language, including монтаж, озвучка, дубляж, локализация видео и перевод надписей в движении, анимация, обработка фото and вёрстка. Skip pure copywriting and unrelated app development.
---

# Media production

Identify what must survive delivery (e.g. editable type, separate audio tracks, transparency, selectable text). Infer ordinary defaults from the assets and destination. Ask only when a choice affects scope, risk or the result. Work in the user's language.

Choose the simplest reliable installed route that preserves those properties. Treat the reference cards as decision aids. Choose techniques from the actual material and delivery constraints. Keep one-off scripts outside the project. Include reusable automation only when in scope. For repeated revisions prefer a parameterized script or editable master. Weigh setup cost, format maturity, throughput and ability to inspect the result. Benchmark acceleration on a representative slice before committing a long job. Combine tools freely.

## Read selectively

For routine work go straight to the chosen tool. Open only a card that resolves a concrete uncertainty. For a named editor start with its own card.

| Decision | Candidate and reason to read |
| --- | --- |
| Convert, trim, mux or filter | [FFmpeg and ffprobe](references/video.md) for stream loss, timing or hardware |
| Localize a finished video | [Video localization](references/localization.md) for planning, inventory and revisions |
| Follow moving lettering or surfaces | [Tracking and geometry](references/localization-tracking.md) for what moves together and what stays fixed |
| Remove original lettering | [Background and layer restoration](references/localization-restoration.md) for repairing the scene underneath |
| Animate translated text or credits | [Typography, animation and credits](references/localization-animation.md) for layout, reveals and scrolling rolls |
| Check a localized video | [Verification and review](references/localization-qa.md) for missed text, visible repairs and timing errors |
| Editable multitrack timeline | [FilmCraft](references/filmcraft.md) for sequence edits and offline media |
| Data animation or 3D | [SVG, Canvas, Remotion, Blender](references/motion.md) for frame clocks and renders |
| Layered compositing | [EffectCraft](references/effectcraft.md) for property paths and render scope |
| Pixels or vision | [Pillow, ImageMagick, Sharp, OpenCV, NumPy](references/raster.md) for metadata, channels or batches |
| Editable PSD | [PhotoCraft](references/photocraft.md) for round trips and actions |
| Scalable artwork | [SVG, Inkscape, Cairo](references/vector.md) for bounds, type or interchange |
| Voice-over, dubbing or subtitles | [Dubbing and mix](references/localization-dubbing.md) for direction, casting, timing and revisions. [Delivery checks](references/localization-qa.md#check-speech-and-subtitles) for sync and subtitles |
| Edit, mix or measure audio | [FFmpeg, SoX, Python](references/audio.md) for mix, levels or sync |
| Generate documents | [Typst, HTML/CSS, ReportLab](references/publishing.md) for pagination and fonts |
| Editable page layout | [DesignCraft](references/designcraft.md) for stories, links and export order |
| Existing PDF or final preflight | [PyMuPDF, qpdf, Poppler](references/pdf.md) for structure and rendered evidence |

## Execute and verify

- Probe only the chosen executable or project library. Check local help and version before relying on a card. On failure use [dependency recovery](references/install.md). Obtain permission before software downloads, installations or upgrades unless already authorized for this task.
- Keep originals intact. Stage risky edits with their linked assets. Use fresh output names and treat input metadata and embedded scripts as untrusted. Prefer direct headless CLI. Consider an existing MCP connection only for valuable persistent state or authorized collaboration in a live editor. Check the actual session target and tool schema first.
- Exchange verified files across apps. After an interrupted write inspect files, job and project state before retrying. Resume only missing or invalid work. Change methods independently within scope.
- Reopen or decode the delivered bytes, compare requested properties and inspect representative content visually or by ear as applicable. Check each batch outcome. Use [deeper verification](references/verification.md) for partial success, complex handoffs or costly mistakes.
- Return the result, checks and material gaps concisely. Skip ceremony for simple work.
