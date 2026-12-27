# Notes: bernstein-1918, "Quelques remarques sur l'interpolation"

Serge Bernstein, printed pages 1–12, PDF pages 5–16. French; the closing
"Bemerkung der Redaktion" is German.

## What was done

- Pass 1: read every page image; manifest in `manifest.md`.
- Pass 2: transcribed into `source/entries/bernstein-1918.ptx`. The Tesseract text
  (`./scan pagetext`) is very poor on these pages (it reads "Serae BERNSTEIX", "fonetion",
  and garbles every formula). For the prose I used the library's own OCR layer
  (`transcription/library.txt`, much better here) as a second reading, and checked each line
  against the zooms. All mathematics was read off zooms at 300 dpi, and the doubtful small
  glyphs at 500–800 dpi.
- Pass 3: `./scan validate` is clean and every reference has its target. No HTML or PDF build
  (left to the worker and reviewer).
- I counted the displays on each page and the file has the same number: PDF 6: 3, 7: 7,
  8: 8, 9: 6, 10: 6, 11: 5, 12: 4, 13: 2, 14: 10, 15: 9, 16: 2.
- Structure: numbered paragraphs 1.–8. → `section` with `<title/>`
  (`bernstein-1918-art-1` … `-art-8`). The italic statements without a heading are blocks
  (standing rule): Runge's theorem (`theorem`, PDF 5), "la proposition suivante"
  (`proposition`, PDF 5), "un lemme préliminaire" (`lemma`, PDF 6), "une première
  proposition que voici" (`proposition`, PDF 12). PreTeXt will print headings
  ("Théorème", "Proposition", "Lemme") that the original does not have.
- Equations (1)–(8) are `number="yes"` and form one run for the article. (8^(bis)) on PDF 16
  is `\tag{8^{(\text{bis})}}`.
- Language: the chapter has `xml:lang="fr-FR"`, and the editors' note has `xml:lang="de-DE"`.
- The editors' note "Bemerkung der Redaktion" (PDF 16) is a `note` with that title inside the
  chapter's `conclusion`. A chapter allows no titled `paragraphs` after its sections, so
  PreTeXt will add its own "Note"/"Anmerkung" label.
- Byline "Par Serge Bernstein à Charkow": `<author>Serge Bernstein</author>`. The place
  "à Charkow" is kept only in a comment.

## Renumbered divisions

None. Sections 1–8 keep their printed numbers.

## Conventions to add

- **ρ (Bernstein)**: his ρ, ρ₁, ρ′ have the same open-tailed shape as Hausdorff's ϱ, so I
  wrote `\varrho` throughout. PDF 6, 7, 12.
- **≧**: the barred ≥ (PDF 7, "h/2n_k ≧ c′") is `\geqq`, matching the existing `\leqq` rule.
- **ε vs c**: on PDF 6 the small ε in an exponent is told from c by its shape (see below).
- **δ** in this typeface has a curled top like ∂ (PDF 7). It is written `\delta`.

## Readings a reviewer should check

1. **PDF 6, exponent of ρ**: `\varrho = ((1-2c)/(3+2c))^{1/2 - c + ε}`. The last symbol of the
   exponent is tiny and blurred. Even at 600 dpi it cannot be resolved, and its shape differs
   from the c beside it, so I read it as ε. This is the one doubtful glyph that matters.
2. **PDF 7, exponent "nk/2"**: in the first H_i bound the exponent is printed nk/2, with n and k
   on one level. The next display prints n_k/2 with a subscript k. I kept "nk" as printed and
   added a comment. It may be a misprint for n_k.
3. **PDF 8, denominators**: Q_n has (4e)^n/n^3, while the bounds have 2^{2n+1}π/n², 8π/n² and k/n².
   The exponents were read on zooms, and the computation agrees (2^{2n+1}π/n² · (1/4)^{n−1} = 8π/n²).
4. **PDF 9, end of the page and PDF 10, top**: e^{λ²/n}/(8n³) and e^{nx²}/(8n³). Both
   denominator exponents are small; I read 3.
5. **PDF 15**: 2/10^9 and 2/10^8. The digits are small; the computation with n = 5 agrees.
6. **PDF 16**: 4/(8[3+2√2]^9). The first 3 is broken and looks like 5. I read 3, as in the
   second fraction of the same line.
7. **PDF 8, "l'énoncé du théorème (1)"**: I linked "(1)" to the proposition of no. 1
   (`bernstein-1918-proposition-equidistant`), because the restriction meant is the
   polynomials P_{n_k}(x, α). It could instead be read as equation (1). This is a judgment.
8. **PDF 13, "(cos kπ/2^{n+1}, sin (k−1)π/2^{n+1})"**: the page prints "sin" in the second
   end-point. I kept it as printed, though cos would be expected.
9. **PDF 11, |B_n(x)| ≦ …**: the first sign's lower bar is faint, but at 800 dpi it is there,
   so it is `\leqq`, the same as the sign on the next line.

## What looks wrong in the original (kept as printed)

- PDF 9: "pour reconnaître que |P_{2n}(x), croît": the closing bar is missing and a comma
  stands in its place. Transcribed `<m>|P_{2n}(x)</m>,`.
- PDF 12: "|f(α) − R_{n_k}(α)| < ρ^{n_k}", "(1−α)/(x−1) ≦ ρ" and "donc f(α) est analytique":
  each is α on the zoom, where x might be expected. Kept as α.
- PDF 13: "soint tels que" (for "soient"), confirmed at 600 dpi.
- PDF 13: "ou P_{2n+1}(x) est le polynome": "ou" has no accent where "où" is meant. Kept.
- PDF 14: "Σ_{i=0}^{i=n+1} A_i P_{2n+1}(a_i)": the upper limit is printed n+1, where every
  other sum has n. Confirmed at 600 dpi.
- PDF 7: the footnote sets the Stirling formula on a line of its own. A footnote can hold no
  display, so it is inline. The first radical is printed short ("V2πn"); following the second,
  whose bar covers 2π, I read it as √(2π).

## Faint marks read at their sensible reading (comments in the file)

- PDF 5: "doït", "Rungé" → doit, Runge.
- PDF 9: a speck in "pour.reconnaître". PDF 10: specks after "distribuer" and "pour".
  PDF 12: "bornés·". PDF 16: a speck after "lesquelles". All left out.
- PDF 13: "degŕé" → degré. Damaged letters in "supposent" and "analytique" (the OCR reads
  "snpposent" and "anajytique"). "approximation" in the footnote has a broken x.
- PDF 14: a speck under the + in 3+2√2.
- PDF 6: the word "assez" in the lemma: its italic z looks like s at low resolution, but at
  600 dpi it is a z.

## Typography not reproduced

- PDF 5: in the italic statement of Runge's theorem, "(nœuds)" is set in roman. PreTeXt
  sets the whole statement in its own style.
- The spaced (letter-spaced) heading "Bemerkung der Redaktion", and the small type of the
  editors' note and the footnotes.
- "Max" (PDF 10) is upright in the original and is written `\mathrm{Max}`.

## References

- External ones are kept as printed, each with an XREF comment saying it is outside the book:
  "formule (6) de mon article …" (PDF 14) and the Kharkow footnote (PDF 13).
- Internal ones are `xref`s to equations (1), (3), (4), (5), (6).
- "du numéro précédent" (PDF 11, meaning no. 4) is plain words.
