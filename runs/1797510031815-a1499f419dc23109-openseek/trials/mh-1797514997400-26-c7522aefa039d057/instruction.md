# A single unsupported shape prevents previewing an entire PPTX presentation

## Current behaviour

When I use `layout_presentation` to preview a PowerPoint file, it raises `Unsupported` as soon as it encounters something it cannot draw. Even a single table, rounded rectangle, glow effect or gradient fill can prevent me from viewing the entire presentation, including otherwise supported slides.

There's no way to request a partial preview or find out which elements would be missing from it. This is particularly frustrating since the DOCX layout already allows me to display supported content and report unsupported features separately.

## Expected behaviour

I'd like to be able to opt into a best-effort preview with `skip_unsupported=true`, while keeping strict layout as the default.

In preview mode:

- All slides and supported content should remain available, even when an unsupported object appears inside a group.
- Unsupported effects should not cause text to disappear. Shapes with unsupported geometry and visible text should retain their text and use their bounding box as an approximation.
- Gradient fills should use the most opaque colour stop, preferring the first when equally opaque. This should also work for inherited backgrounds.
- Tabs should appear as spaces rather than making the entire text box unavailable.
- Objects that cannot be displayed, such as tables, shapes with unsupported right-to-left paragraphs, or shapes with invalid positioning data, should be omitted without affecting neighbouring content.
- Unsupported geometry with no visible text, including shapes with an empty text body, should be omitted rather than displayed as a misleading rectangle.
- Omitted shapes should leave no partial drawing, unused fonts, font substitutions or misleading approximation warnings behind. The resulting page model should remain valid, with balanced graphics operations.

## Reporting preview limitations

I'd like `PresentationLayout.unsupported` to tell me what was approximated and what was omitted, so I can show meaningful warnings alongside the preview. For example:

```text
slide 1, omitted: unimplemented table in /ppt/slides/slide0.xml, object 2
slide 2, approximated: shape effects in /ppt/slides/slide1.xml, object 4
approximated: gradient fill in /ppt/slideLayouts/layout.xml
```

Each finding should expose the one-based slide number, outcome (`Approximated` or `Omitted`) and descriptive detail separately. The outcomes should be publicly accessible, comparable, pattern-matchable and JSON-serializable.

Issues with shared layout or master artwork should be reported only once, against the part that defines the artwork, without attributing them to an individual slide.

## Error handling

Strict mode should continue to reject unsupported features and invalid shapes with descriptive errors, and successful strict layouts should have an empty findings list.

Preview mode should still surface genuine package, slide XML and font errors, including `MissingFont`. I only expect recoverable issues with individual presentation elements to be tolerated.

---
Repository: moonbitlang/office.mbt (MoonBit). The code is in the current directory. Run tests with `moon test`. There is no network access.
