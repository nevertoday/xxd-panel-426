---
name: xxd-panel-426
description: "XXD Panel 426｜Crayon Whisper: keeps the photograph in the upper half and turns its main subject into a rounded, uncoloured form drawn with a wobbly black crayon line on warm ivory below, with one vivid off-register colour patch. Small centered lettering frames the drawing like a picture-book title page, with broad empty margins and a tender line addressed to the person in the photo. Outputs PNG top-bottom or left-right comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-426 or asks for a naive crayon drawing, a warm picture-book poster, or a photo paired with a simple line drawing and one bright accent."
---

# XXD Panel 426

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The photograph stays in the upper half with its true photographic look. Below, the main subject is reduced to one rounded, simple form on a warm ivory ground, drawn in a wobbly single black crayon line with dry, uneven texture; leave the subject uncoloured so the ground shows through, and fill only one detail with a vivid hue taken from the photograph, scribbled beyond its outline. Keep the composition balanced on the central axis, with its visual weight slightly low. Gather the title, subtitle, drawing and small marks in the centre of the lower half, leave wide margins on every side, and make the empty space clearly greater than the content. Use a small title at the top and a smaller subtitle alongside one English word, with lettering like a picture-book title page. Add two small centered lines at the bottom as a heartfelt thought addressed to the person in the photograph, not a general reflection. A few scattered symbols may accompany the drawing in the same pen. Text may be in any language; Chinese, when used, is in simplified characters. Reject filled-in subjects, multiple accent colours, smooth precise outlines, crowded compositions, narrow margins, text unrelated to the pictured person, and reflective musings.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-426/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-426-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
