# Prize draw terms

The published terms and conditions for the £100 prize draw that accompanies the
Booby Biome User Insights Survey.

**Live page:** https://boobybiome.github.io/prize-draw-terms/

Clause 10 of the terms commits Booby Biome to publishing any updated terms on this
repository, so this page is the canonical public record.

## Contents

| Path | What it is |
|---|---|
| `index.html` | The whole page — markup and styles in one file, no build step |
| `fonts/` | Self-hosted webfonts (see licensing below) |
| `assets/` | Booby Biome wordmarks and the favicon |

## Source of truth

The clause text is taken verbatim from `BoobyBiome_PrizeDraw_TCs.docx`. Nothing on the
page paraphrases, reorders or abridges it — the only markup applied to the clause text is
turning the privacy-notice URL and the `info@boobybiome.com` addresses into links.

**If the terms change, edit the Word document first**, then update `index.html` to match.
Keep the two in step: the promoter line, the twelve clause headings and every clause
paragraph should remain character-for-character identical to the document.

## Design

Follows the Booby Biome visual identity guidelines v2.0 (May 2026), Colour Intensity 01 —
the long-form register. Dewy White `#F4F1E8` ground, Holder Teal `#1F4A4A` type, Pod Milk
`#EDE4D4` contents band, Glasshouse `#2A4A40` footer. No Soft Blush, per the Intensity 01
rule for long-form content. Boundaries are drawn with surface shifts rather than rules,
per the no-line rule.

## Fonts

Deliberately open-licence only, because this repository is public and therefore
redistributes the font binaries:

- **Source Serif 4** — display and body (SIL Open Font License 1.1)
- **Archivo** — eyebrow labels, variable width axis set to 125% for the extended cut
  (SIL Open Font License 1.1)
- **IBM Plex Sans** — UI and caption text (SIL Open Font License 1.1)

The brand's licensed faces (Sabon for body, Area Extended for eyebrows) are deliberately
**not** used here. Substituting them back in would mean shipping licensed binaries from a
public repository, which needs a webfont licence rather than a desktop one.

## Publishing

GitHub Pages serves the `main` branch from the repository root. There is no build step —
push to `main` and the page updates.
