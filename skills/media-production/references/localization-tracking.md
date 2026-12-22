# Tracking and geometry

## Choose the frame of reference

Compare motion of the letters, nearby surface features and distant background across clear frames. A title may stay on screen during a camera zoom. A label may follow a moving object while another label follows a different plane. A brief impact can move both before the title settles.

- Use a stable layout for stationary type. OCR bounds change as letters appear or highlights pass. Estimate the full layout on clear frames and clip it at the visible edge.
- For shared motion, track features distributed across the relevant plane. Exclude changing lettering, pointers, effects and foreground objects. Start with translation and scale. Add rotation, perspective or separate depth planes when independent features show systematic error.
- For several boards in perspective, locate each surface separately. Lay out the translation in that surface's coordinates, then project it into the frame. Use a shared transform for labels fixed to the same surface.
- Keep subpixel precision through compositing. Map the removal mask and replacement through the same surface transform. Register any donor image separately to that surface. Apply local text animation after establishing its anchor.

## Diagnose drift

Check independent landmarks before, during and after motion. Compare the label's displacement with expected surface displacement and its width with predicted scale. Exclude clipped edges and changing reveals from size estimates.

Alternating residuals on a steady surface suggest measurement noise. Smooth the shared motion over a continuous segment or lock a settled pose. Preserve abrupt motion visible in the reference. Growing directional error suggests drift or the wrong plane. Re-anchor on clear frames, try local registration or flag ambiguity. Never smooth across a cut.
