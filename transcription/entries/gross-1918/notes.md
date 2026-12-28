# Notes: gross-1918

Wilhelm Gross, "Eine ganze Funktion, für die jede komplexe Zahl Konvergenzwert ist",
printed pp. 201–208, PDF 205–212. Last entry of the volume: it runs from its heading on p. 201
to the foot of p. 208. There is no closing place and date.

## What was done

- Pass 1: read all eight pages beside the OCR (`./scan pagetext 205 212`). The OCR is poor on
  this scan (whole phrases are lost on PDF 206, 209 and 211), so the prose was read off 300-dpi zooms
  line by line, and every formula off zooms at 300–1000 dpi. Manifest: `manifest.md`.
- Pass 2: `source/entries/gross-1918.ptx`: sections `gross-1918-art-1` … `art-11` (empty titles,
  bare printed numbers 1.–11.), equations (1)–(19) all `number="yes"` (consecutive run),
  properties E. 1)–E. 4) and E. 1*–E. 4* as narrow `dl`s (ids `gross-1918-E1`…`E4`,
  `gross-1918-E1s`…`E4s`), cited with `xref text="custom"`. 10 footnotes. No figures, no macros added.
- Pass 3: `./scan validate` is clean, and every reference has its target. One warning on the first run
  (a degree sign in "n° 3") was fixed with U+00BA.
- Displays per printed page, scan vs file: 202: 4/4, 203: 3/3, 204: 10/10, 205: 4/4, 206: 8/8,
  207: 3/3, 208: 2/2. The formulas of the footnote on p. 203 are set on a line of their own in the
  original. A footnote cannot hold a display, so they are inline.

## Judgments for the reviewer

- **Index letter h, not k** (PDF 206–212): the index in Γ_1^{(h)}, l_h, M^{1/(h+1)}, φ_h, λ_h, 𝔊_h,
  "(h = 1, 2, ⋯)", "h + 2 Indizes" has the arched italic h of "(h = 1, 2, ⋯)" (zoomed at 800 dpi,
  PDF 208). Only h_k, β_k on PDF 211 have a true k.
- **Summation index beside the sigma** (PDF 209, 210, 211, 212): the page sets the n of "Σ β_{i_n}"
  at the sigma's upper right. It is written as `\sum_{n}`. On PDF 212 the same sums carry N above and
  n beside, so n is the summation index, not an upper limit. Clarity over typography.
- **l_{h−1} in the exponents** (PDF 207 footnote, PDF 208 § 5 and (6)): the "−1" is set small after the
  subscript h. At 1000 dpi it lies on the subscript's line, so it is read as l_{h−1}, not l_h − 1.
- **ζ_1 = i z_1^{2^{l_0}}** (PDF 207, footnote): the page prints a subscript 1 under the z. Kept as printed.
  The sense would give z with no subscript.
- **Worn absolute-value bars, supplied** (PDF 209, first display of § 7): the page shows
  "Φ(z) < Σ |φ_h(z) ." with only specks where the bar before Φ, the bar after (z) and the closing
  bar should be. Set as |Φ(z)| < Σ_0^∞ |φ_h(z)|, as in the next display, with a comment.
  Likewise on PDF 211, the closing bar in ℜΦ_1(z) > (√2/2) Σ β_{i_n}|φ_{i_n}(z)| is faint.
- **l_2 < l_3** (PDF 206, § 3): the third sign in l_0 ≦ l_1 ≦ l_2 < l_3 ≦ ⋯ has no bars (zoomed at
  1000 dpi). Kept as plain <.
- **𝔊_0 > 𝔊_1 > 𝔊_2 > ⋯** (PDF 207): the signs look straight-sided, so they are plain >, not ≻.
- **Footnote 9.*)** (PDF 210): the mark stands after the paragraph number. Hung on the first words
  "Es sei ferner", with a comment.
- **Footnote mark at the end of a display** (PDF 211): ",*)" closes the ℜΦ_1 display. The `fn` is put
  right after the display.
- **Footnote digits** (PDF 205): Iversen's dissertation "S. 23" and Sire's "1913" were read at
  600 dpi. The last digits have the flat-topped 3 of this face, not the round 8 of "S. 148".
- **α, not a** (PDF 208, (11)–(14); PDF 211, "Σα_n"): fish-shaped, open to the right, like the α on PDF 205.
- **ε** written `\varepsilon` (PDF 206, E. 2): the face's epsilon is the rounded form.
- "gibt,, so" (PDF 205): the page has a doubled comma. One is kept, with a comment.
- Hyphenation: "zentrisch-symmetrischen" (PDF 206) is hyphenated mid-line in the print and keeps
  its hyphen. "zentrisymmetrischen" (PDF 207) is as printed.

## Looks wrong in the original (kept as printed)

- PDF 209, footnote *): the four sums are printed "β_0' + β_1', β_0' + β̄_1'', β_0' + β_1'', β_0'' + β_1''"
  (zoomed at 900 dpi). The construction asks for β_0'+β_1', β_0'+β̄_1', β_0''+β_1'', β_0''+β̄_1''.
- PDF 211, first line of the chain of rays: "S_1(j_0 j_1 ⋯ i_{n−1} 0 …)" with i where the other lines
  have j (no descender at 600 dpi).
- PDF 210, § 9: "indem ich in (18) die Zeiger i_n …": the indices i_n are those of (19). Kept as (18).
- PDF 207, footnote: z_1 (see above).
- PDF 211: the chain uses an index p (j'_{p−1}, j'_{p+1}) that the text never introduces.

## Conventions to add

- Fraktur G for Gross's "Schar" of angular regions: `\mathfrak{G}` (PDF 207).
- Fraktur R for the real part: `\Re` (PDF 211).
- Old not-equal sign (=|=): `\neq` (PDF 207, 212). The skill's scans.md already says so.
- "n°" (numéro) in a citation: the ordinal indicator º (U+00BA), not a degree sign, since PreTeXt
  flags U+00B0 (PDF 205).
- A summation index printed beside Σ: written as a subscript, `\sum_{n}`.

## Renumbered divisions

None. The sections keep the printed numbers 1–11.

## References

All are outside this book: the four works in the footnotes of PDF 205 and "A. a. O." on PDF 206
(the Groß paper of the second footnote on PDF 205, recorded in a comment). The references inside
the entry are `xref`s: equations, E. labels, and "von 9." to `gross-1918-art-9`.
