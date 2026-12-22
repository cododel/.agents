# Background and layer restoration

Inspect the source before repairing apparent gaps. A broken line or unusual shadow may already belong to the artwork. Identify background, lettering and foreground in the order they appear. Protect borders, seals, dividers, symbols and neighboring labels.

## Choose by evidence

| Surface or event | First approach | Check in motion |
| --- | --- | --- |
| Same surface visible elsewhere | Register a clean earlier or later frame, match exposure and transfer only the obscured area | Double edges, frozen objects, lighting changes |
| Flat field or gradient | Interpolate from uncontaminated pixels around the strokes | Rectangular seams, banding, color shifts |
| Paper, wood or masonry | Continue grain, folds, joints and ruled lines through the mask using aligned texture | Broken lines, repeated patches, lost detail |
| Complex artwork | Compare contour inpainting or content-aware fill (such as ArtCraft Content-Aware Fill) with a tracked clean plate | Dark letter silhouettes, halos, flicker |
| Hologram or animated light | Follow the underlying grid, glow and moving highlights separately | Opaque patches, stopped motion, incorrect brightness |
| Smoke, debris or fire | Recover moving boundaries and estimate local opacity from visible evidence | Missing particles, hard cutouts, letters floating above smoke |

## Composite and inspect

Include anti-aliasing, outline and cast shadow in the removal mask. Separate light emitted by the type from illumination already present in the scene. Use a search rectangle to locate strokes. Limit replacement to supported pixels so a uniform patch cannot cover an unrelated object.

Inspect the cleaned background alone in motion. Add translated lettering and its own effects, then restore foreground occlusions with their original timing and partial transparency. A hole in an object should still reveal the new lettering. Apply scene-wide exposure and color changes consistently across layers.

Keep the repair stable while conditions hold. Reassess when a surface burns away, folds, becomes occluded or changes lighting. Check the handoff between approaches on adjacent frames. If hidden detail has to be inferred, identify the uncertain area in review.
