# Media production

## Install and invoke

Copy the entire [media-production directory](../skills/media-production/) into `~/.agents/skills/` for personal use or `.agents/skills/` at a project root. Choose one location and check for an existing copy first. If this checkout is already at `~/.agents`, the skill is in place. Other Agent Skills clients can use the same directory under their own skill root.

In a new Codex session check `/skills` and try `$media-production Convert this MKV to MP4 keeping both audio tracks`. Natural-language selection is enabled. No package installation, setup command, MCP server or plugin is required to load the skill. Actual production work needs a suitable tool for the requested format.

## Design and sources

The [Agent Skills specification](https://agentskills.io/specification) and [Codex discovery rules](https://developers.openai.com/codex/skills/) inform the single entry point and direct links. The 13 cards include eight media domains, four editor interfaces and one short recovery guide with platform sections. Ordinary work can skip all cards. Reference links are provenance, not required fetches.

Reviewed [Storytold's router](https://github.com/devsolux/storytold/blob/main/skills/craft/SKILL.md), [application cards](https://github.com/devsolux/storytold/tree/main/skills/craft/references/apps), [handoffs](https://github.com/devsolux/storytold/blob/main/skills/craft/references/workflows/cross-app-handoff.md) and [verification evidence](https://github.com/devsolux/storytold/blob/main/docs/verification.md). Borrowed the practice of staging copies, checking persisted artifacts and reconciling uncertain writes. Rechecked command syntax, failure and save behavior against release sources linked in [FilmCraft](../skills/media-production/references/filmcraft.md), [EffectCraft](../skills/media-production/references/effectcraft.md), [PhotoCraft](../skills/media-production/references/photocraft.md) and [DesignCraft](../skills/media-production/references/designcraft.md).

The [domain cards](../skills/media-production/references/) cite FFmpeg, ffprobe, Pillow, Sharp, OpenCV, Remotion, Typst, ReportLab, qpdf, Poppler and PyMuPDF. Additional references include [Blender command order](https://docs.blender.org/manual/en/latest/advanced/command_line/render.html), [Inkscape export options](https://wiki.inkscape.org/wiki/Using_the_Command_Line) and the [package sources and manager documentation](../skills/media-production/references/install.md).

## Acceptance snapshot

Codex CLI 0.177.4 returned the enabled user skill through a fresh `skills/list` scan. The entry point measured 512 whitespace-separated words including metadata and Markdown. A single domain or editor adds roughly 150–280 words. The entire reference set stays outside initial discovery. These are file sizes, not measured model token consumption.

| Scenario | Evidence and limits |
| --- | --- |
| Simple conversion and partial success | FFmpeg 9.0.2 copied a two-second MKV to MP4. Automatic selection exited successfully with one of two audio tracks. Explicit mapping preserved both and passed a full A/V decode. |
| Multitrack edit | A timed overlay and two audio streams exposed an extra frame. Adjusted EOF and timestamp handling restored 48 frames at 24 fps. Inspected three output frames. Measured loudness on one track. No listening test or editable NLE round trip. |
| Animated infographic | A data bar driven by frame index was inspected at frames 0, 24 and 47 for start, progression and endpoint. |
| Layered PSD | Renamed a layer in a controlled two-layer RGB fixture. Checked reopened names, composite and all raw channel bytes. Pillow 11.3.0 returned black for the blue second layer via seek in this fixture. Cause unresolved. This test does not establish mask, type or Photoshop compatibility. |
| PDF report | ReportLab 4.4.10 produced two pages. pypdfium2 5.13.0 extracted both expected values and rendered both pages for visual review. |
| Image batch | Pillow converted two same-name inputs in separate directories to distinct WebP files. Both decoded at expected size. A corrupt third input was identified separately. |
| Missing executable and simpler alternative | Four editor CLIs were absent from PATH. Used installed FFmpeg for a rendered edit and ReportLab for a PDF. Checked Homebrew listings without installing software. |
| Declined installation | Walkthrough only. For a refusal with editable PSD required, retain the master, avoid new downloads and disclose an unsupported edit if no suitable local editor exists. |

The mapping comparison isolates an export decision. It does not measure agent performance. Automatic selection on multilingual prompts, actual context reads, cross-platform installation and live editor behavior still need separate trials. Next, compare identical tasks in fresh sessions with and without the skill, recording property failures, retries, reads and interruptions. For editor qualification use a licensed layered PSD, a timeline with a deliberately missing source, a composition with transparency and a linked layout moved to a clean directory.
