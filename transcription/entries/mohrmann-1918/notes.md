# Notes: mohrmann-1918

Mohrmann, "Über die Graßmannschen Doppelverhältnisse von vier geraden Linien im Raum",
printed pages 180–197, PDF 184–201. Entry file `source/entries/mohrmann-1918.ptx`; manifest in
`manifest.md`; zooms in `zoom/` (`dummy.png` there is a stray test zoom, of no use).

## What was done

- Pass 1: read every page image with the OCR beside it, wrote the manifest.
- Pass 2: prose from the OCR checked line by line against zooms (italics and spaced type read
  on the image); every formula read from zooms at 250–1200 dpi. Figure cropped from PDF 191 →
  `assets/mohrmann-1918-figure-1.pdf/.svg` (checked: the whole drawing, all labels).
- Pass 3: `./scan validate`: clean; every reference has its target.
- Display count per page checked against the file (PDF 185: 2, 186: 3, 187: 5, 188: 3, 189: 1,
  190: 3, 191: 4, 192: 3, 193: 2, 194: 3, 195: 8, 196: 2, 197: 4, 198: 3, 199: 7, 200: 1).
- No macros added to `main.ptx`.

## Structure (judgments)

- **Einleitung and Schluß headings not printed.** PreTeXt allows no title on a chapter's
  `introduction`/`conclusion` and no titled `paragraphs` inside them (validation refused it).
  The words "Einleitung." (PDF 185) and "Schluß." (PDF 201) are kept only in comments, as the
  Bohr entry did. A book-wide convention is needed (see below).
- **Inhalt** (PDF 184): a `tabular` in the introduction; the heading "Inhalt." is kept as the
  first row, beside "Seite". Its page numbers are `xref`s to the divisions. Its wording differs
  from the headings in the text (e.g. II "Beziehung … Linien … 2. Ordnung", V "weniger als
  sechs Werte", V C "Die Doppelverhältnisse sind sämtlich einander gleich"): each kept as printed.
- **Dedication + byline**: one `p` at the head of the introduction; `<author>Hans Mohrmann</author>`
  with the byline in a comment.
- **Articles 1.–18.** (bold run-in numbers, running through all divisions): written as the
  plain text "N." at the start of the article's first `p`, which carries
  `xml:id="mohrmann-1918-art-N"`. Titled `paragraphs` were tried first, but they are refused in
  section introductions (arts 6, 10) and in the conclusion (art 18); plain numbers were used for
  all eighteen for consistency. The bold weight of the number is lost.
- **Korollar** (PDF 200, unnumbered, "Korollar:") → `corollary`; PreTeXt will give it a number
  after Satz 8.
- Sätze 1–8 are `theorem`s numbered 1–8 by PreTeXt (journal mode), matching the print.
- **Displays**: (1)–(11) `number="yes"`; everything from (12a) on, (5') and the second "(8)" are
  hand tags. The **second "(8)"** (PDF 190, inside Satz 2, with g_i g_k g_l) is printed with the
  same label as (8) on PDF 188: kept as `\tag{8}`; the footnote "Formel (8)" (PDF 195) links to the
  first. "(18)" on PDF 196 (the group 18a–c) links to (18a).
- Formulas set at the display position with words before them on the same line ("Form
  F(…) = C", PDF 187; "Kreises q₃ W² − UV = 0", "Geraden p₃ U + V = 0", PDF 194; "Kreises q₃
  UV − W² = 0", PDF 199) are displays; "f(U : V : W) = 0," (PDF 187), which follows its words in
  the run of the line, is inline.
- "(s. Fig. S. 187)", "(s. Fig.)", "unsere Figur (S. 187)", "unsrer Figur": `xref`s to the figure.
  "des 5. Satzes", "unseres 1. Satzes", "des vierten Satzes", "unseren sechsten Satz": `xref`s to
  the theorem with the printed words. "Im IV. Abschnitt": xref to section IV. "Nr. 4": xref to
  art. 4. "(I)", "(II)" etc. in art. 18 name table rows: plain text.
- Spaced type inside italic statements (paarweise, entweder, oder, tripelweise, sämtlich,
  derjenigen, hyperbolisch, einem, primitiven, spezielle) is `em`. Two spaced words inside
  sentences already in `em` ("drei", PDF 194; "vier primitiven", PDF 196) cannot be marked
  again: noted in comments.
- Grassmann cross ratios with a brace stacking h over h (h₃′ over h₃′ etc.) are written
  `\left( g_1 g_2 g_3 \left\{ \begin{matrix} h \\ h \end{matrix} \right. \right)`.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| I. | section 1 | mohrmann-1918-part-1 |
| II. | section 2 | mohrmann-1918-part-2 |
| III. | section 3 | mohrmann-1918-part-3 |
| IV. | section 4 | mohrmann-1918-part-4 |
| IV A. | subsection 4.1 | mohrmann-1918-part-4-a |
| IV B. | subsection 4.2 | mohrmann-1918-part-4-b |
| IV C. | subsection 4.3 | mohrmann-1918-part-4-c |
| V. | section 5 | mohrmann-1918-part-5 |
| V A. | subsection 5.1 | mohrmann-1918-part-5-a |
| V B. | subsection 5.2 | mohrmann-1918-part-5-b |
| V C. | subsection 5.3 | mohrmann-1918-part-5-c |

The one reference to a part, "Im IV. Abschnitt" (PDF 194), is an xref with text "IV.".

## Conventions to add

- **Einleitung / Schluß headings** of an article (introduction/conclusion): how to keep the word
  (Bohr raised the same question).
- **Run-in article numbers inside titled sections** (Mohrmann's 1.–18. run through I–V and
  Schluß): plain "N." in the first `p`, which carries the id `…-art-N`.
- **Old not-equal sign** (= with a vertical stroke, PDF 189, 190, 193, 201): `\neq` (as proposed by Berliner).
- **ϱ (Mohrmann, PDF 199)**: open-tailed rho, `\varrho`; **ε** (third root of unity, PDF 190, 195 ff.): `\varepsilon`; **φ** `\varphi`; **tg** `\mathrm{tg}\,`.

## Looks wrong in the original (kept as printed)

- PDF 186, display (3), third line: printed **D₂′ = V/U = 1/D₃**; should be D₃′. Checked at 800 dpi:
  its subscript has the same shape as the 2 of the line above and differs from the 3 of D₃′ in (4).
  Comment in the file.
- PDF 188, footnote: "**Vg.** Study" for "Vgl.". Comment.
- PDF 200, Satz 7: "zu drei festen **Gerade** g₁, g₂, g₃ gehörigen Geraden g" for "Geraden". Comment.
- PDF 201, table row (IV): **+i** in all four places; by (16) the values are ∓i, ∓i, ±i, ±i. The
  print shows no lower bar; it may be lost. Comment. (Reviewer: please look.)

## Readings a reviewer should check

- PDF 187, display (6): denominator read **D₂** (U : V : W = 1/D₂ : D₁ : 1). The subscript is small; its
  shape matches the 2s of (3); D₂ is also what (3) and (4) give.
- PDF 188, display (9): the subscripts of (e e₂)/(e e₃) : (e₁ e₂)/(e₁ e₃) are tiny at the scan's
  resolution; read in the standard order, the same as (10) on PDF 189.
- PDF 195, (18b), first line, middle term: read **g₃ g₂ g₁** (the first subscript is worn; the second
  line clearly has g₃ g₂ g₁). PDF 196, (18c), second line: read **g₁ g₃ g₂** (last subscript worn;
  the first line has g₁ g₃ g₂).
- PDF 195: "die Punkte G₁, G₂ und G₃ aus G₃": a faint mark at the upper right of the first G₃ may
  be a prime; read as a speck.
- PDF 185: P₁ᵢ, P₂ᵢ and Q₁ᵢ, Q₂ᵢ: faint marks read as commas.
- PDF 190 footnote and PDF 192 Satz 3: "mit g_i g_k und g_l", "mit g_l g_i und g_k": no comma
  visible between the first two; kept so.
- PDF 190, Satz 2: "D₁, D₂, D₃·die Werte": a dot after D₃ taken for a speck.
- PDF 198, (21): a speck before the last 1 of the third row, ignored.
- PDF 186: "Vgl. Study, a. a. O. S. 215." (read at 800 dpi; the OCR had 216).
- PDF 200: Klein footnote "S. 33".

## Unreadable

Nothing left unread.

## References outside this book

All works cited are outside the book; titles are in `pubtitle` (Graßmann's Gesammelte Werke,
Leipz. Ber., Compt. Rend., Math. Ann., Jahresbericht d. Dtsch. Math.-Verein., Math. Zeitschrift,
"diese Ann.", Klein's Vorlesungen). "a. a. O." places carry `XREF: outside this book` comments.
