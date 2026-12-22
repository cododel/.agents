# Localizing a finished video

Keep graphics, voice and mix independently replaceable on the source presentation clock. Preserve excerpt offsets and intentional delays. Prefer editable layers and stems when available. For burned-in graphics, infer which surface carries the lettering, what lies behind it and what passes in front. Work from original frames throughout revisions.

## Plan the work

1. Confirm which elements to localize and which to preserve. Keep recurring decisions in the project or channel profile. Record target locale, terminology, names, jokes, unit conversions and rounding, pronunciation, voice and visual style. Reconcile spoken and printed forms. Language alone does not determine units.
2. Inventory the entire source. Split at cuts, link observations within each shot by content, predicted position and style, and keep repeated instances distinct. Inspect apparent gaps for handwriting, small signs, moving credits and brief flashes. Bridge gaps only with evidence of continuity.
3. Translate complete phrases in context. Classify each track by surface, depth, motion, lighting, reveal and occlusion. Identify when those conditions change. Test a representative sequence including a difficult transition before scaling up.
4. Render from the source, review the encoded result and recheck corrections in context. For a graphics-only request keep audio work out of scope.

## Choose a reference

| Decision | Read |
| --- | --- |
| What moves together and what stays fixed? | [Tracking and geometry](localization-tracking.md) |
| How can the original scene survive removal of the lettering? | [Background and layer restoration](localization-restoration.md) |
| How should the translated text appear, move and disappear? | [Typography, animation and credits](localization-animation.md) |
| How should voice, effects and timing be compared? | [Dubbing and mix](localization-dubbing.md) |
| How can missed text, visible repairs and timing errors be found? | [Verification and review](localization-qa.md) |

## Scale across revisions

- Keep observations, source times, transforms, confidence, repair choices and style presets separate from translated copy. In automatic runs derive the baseline from footage and record manual overrides separately. Keep implementation code in the working project.
- Reuse templates for recurring layouts after checking geometry and timing. A wording change can reuse motion analysis. A changed source, cut, mask or transform may invalidate dependent repairs and renders.
- Render affected ranges with enough neighboring frames for tracking, fades and effects. Check joins against the source clock. Preserve the comparison version and reproducible inputs. Release disposable caches only after verifying delivery and recoverability.
- For scaling studies report automatic coverage against a reviewed sample, time per stage, paid usage and manual correction time per delivered minute. Separate first runs from cached revisions.
