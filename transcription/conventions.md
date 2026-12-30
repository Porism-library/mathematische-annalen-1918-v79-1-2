# Transcription conventions: Mathematische Annalen, Volume 79, Numbers 1 and 2

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/mathematische-annalen-1918-v79-1-2-glyphs.png`.

## Glyphs

- **≦ / <**: the non-strict sign has two horizontal bars under the angle (≦); the strict sign < has none. Write leqq and geqq for the barred forms, < and > for the plain ones. Write: `\leqq, <`. (see PDF 87, 150)
- **a / α**: italic a is narrow with a closed bowl and a short upright stem/tail; α is wider, rounder and open to the right, with the two strokes crossing at the right (fish shape). Write: `a, \alpha`. (see PDF 87)
- **𝔵 / x / ξ**: Schmeidler's residue classes are Fraktur 𝔵 (a 'r'-like stroke with a hooked top and a descender), set next to italic x for the variables; Greek ξ (Hausdorff) is stacked from two to three curls with a curled tail. Write them as given under latex. Write: `\mathfrak{x}, x, \xi`. (see PDF 62, 173)
- **Bohr's ξ_n**: in Bohr's article the variables ξ_1, ξ_2, ξ_3 (introduced as ξ_n = cos(i x_n) on PDF 149; G(ξ_1, ξ_2, ξ_3), -1 ≦ ξ_1 ≦ 1 on PDF 150) are Greek ξ: a short flat top stroke over stacked curls ending in a tail, the same build as Hausdorff's ξ (PDF 173), unlike Schmeidler's r-like Fraktur 𝔵 with no top bar (PDF 62). Use xi throughout the article. Write: `\xi`. (see PDF 150)
- **𝔐 (Schmeidler)**: Fraktur M, the module; distinct from italic A, X on the same line. Write: `\mathfrak{M}`. (see PDF 62)
- **𝔐 / 𝔑, σ / τ, breve (König)**: Fraktur M (two arches with a closing stroke) and Fraktur N (one arch); paired with σ (round, with a flat top stroke) and τ; a breve over a letter marks the complementary class. Write: `\mathfrak{M}, \mathfrak{N}, \sigma, \tau, \breve{\mathfrak{M}}`. (see PDF 91)
- **𝔘 / U, 𝔙 / V (Hausdorff)**: Fraktur 𝔘 (two open strokes, like 'll') is the system of sets, italic U a member; Fraktur 𝔙 (closed, B-like loops) is a second system, italic V its members. Not 𝔄 or 𝔅: the text names 'jede Menge U' and 'jede Menge V'. Write: `\mathfrak{U}, U, \mathfrak{V}, V`. (see PDF 163)
- **ϱ / ε, 𝔖 (Hausdorff)**: Hausdorff's small positive number is the open-tailed rho ϱ, not ε; 𝔖 (Fraktur S) is the sum of a sequence of sets. Write: `\varrho, \mathfrak{S}`. (see PDF 163)
- **∼ (asymptotic)**: a single wavy line on the axis between two expressions ("is asymptotic to") is `\sim`; not `\approx` (two waves) or `\simeq`. Write: `\sim`. (see PDF 15)

## Front matter of an entry

- **Byline**: the printed byline "Par / Von NAME à / in PLACE" goes into `<author>` as the name alone (a chapter's `author` holds a name, with no institution or location), and the whole printed byline is kept in an XML comment just above it: `<!-- Byline as printed: "Par Serge Bernstein à Charkow." -->`. (see PDF 5)

## References

- **Places in works outside this book** (a page, section or formula of a cited memoir): keep the printed words and add after them `<!-- XREF: outside this book (what and where) -->`; no `xref`. A reference in words to another part of the same entry with no printed label ("du numéro précédent") stays as plain words. (see PDF 10, 14)

## Corrected misprints

- An apparent misprint is corrected in the text, with a footnote at the spot (`xml:id="…-corrected-k"`,
  shown as "corrected") that gives what the original prints (the library's transcription policy). This is
  done only where the page is clear, only one correction works, the surrounding text or mathematics forces
  it and nothing else has to change, and only when a second reviewer who is not shown the correction
  arrives at it too.
- Everything else stays as printed, with a comment: unusual or inconsistent notation, old spelling, slips
  of punctuation, and anything that may be an error of the author's mathematics rather than of the printing.
