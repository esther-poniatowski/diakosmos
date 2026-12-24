# Diakosmos task list

This list identifies the next work on Diakosmos.

- [ ] Keep `diakosmos-cards` usable without Scholia. When a document first draws a Scholia block in the Diakosmos look, add a separate adapter module that registers the card style as a Scholia skin through `\AddToHook{package/scholia-core/after}`.
- [ ] When Scholia's repository releases `semeia`, delete `\diakosmosTaperArrow` from `diakosmos-tikz`, because the pic `semeia taper arrow` of `semeia-shapes` replaces it. Keep the three-dimensional axes, the page canvas, the layered shadow of the panels and the tuned styles.
- [ ] Name the dashed panel variant by the word `provisional`, which Scholia uses for content that is not final.
