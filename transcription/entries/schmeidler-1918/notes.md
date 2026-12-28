# Notes: schmeidler-1918, "Zur Theorie der primären Punktmoduln"

PDF 60–79, printed pages 56–75. The file is `source/entries/schmeidler-1918.ptx`. `./scan validate` is clean, and every reference has its target.

## What was done

- I read every page image once for layout. The prose comes from `./scan pagetext`, checked against the image. All the mathematics and every footnote were read from 300-dpi zooms, and from 600–1200-dpi zooms where a subscript or a glyph was in doubt.
- Page comments `<!-- page N (PDF M) -->` mark the start of each printed page, 56–75.
- Displays: I counted them on every page against the file and the counts agree (PDF 61: 1, 62: 5, 63: 3, 64: 1, 65: 3, 66: 3, 67: 2, 68: 5, 69: 3, 70: 5, 71: 6, 72: 6, 73: 3, 74: 5, 75: 8 labels, 76: 5, 77: 8, 78: 0, 79: 0).
- 20 footnotes, ids schmeidler-1918-fn-1 … fn-20, in order of the page.
- No figures, no macros added, `main.ptx` untouched.

## Renumbered divisions

| printed | PreTeXt number | xml:id |
|---|---|---|
| I. | section 1 | schmeidler-1918-part-1 |
| § 1. (in I) | subsection 1.1 | schmeidler-1918-part-1-sec-1 |
| § 2. (in I) | subsection 1.2 | schmeidler-1918-part-1-sec-2 |
| II. | section 2 | schmeidler-1918-part-2 |

The references in the text ("in § 1", "In § 2" on PDF 61, "in I § 1" on PDF 77) are `xref`s with `text="custom"` and the printed words. The divisions are untitled (`<title/>`), as the original prints only the numeral or §.

## Judgments for the reviewer

1. **Einleitung** (PDF 60): an `introduction` with no heading word, as bohr-1918 does. PreTeXt allows no title there.
2. **Equation numbers restart in Part II** (PDF 75). So every display is hand-tagged (`\tag{n}`), with ids eq-I-n and eq-II-n.
3. **(1) and (2) on one line** (PDF 75): the page sets "(1) 𝔐 = 𝔐(x₁, …, x_m) und 𝔑 = 𝔑(y₁, …, y_n) (2)" on a single line. I made it two `mrow`s, each with its own tag.
4. **(8) and (9)** on PDF 75, and **(10)–(12)** on PDF 76, are each one `md` with a tagged `mrow` per line.
5. **Statements**: the original sets the Sätze and Definitionen in italic. I left them plain, since PreTeXt styles the blocks itself. The Hilfssatz statement is upright in the original. The parenthesis "(Vgl. Satz I.)" at the end of Satz III is upright in the original.
6. **Footnote on a heading** (PDF 64): the footnote **) on "Definition I." is hung on the statement's first words "Es seien".
7. **Zusatz** (PDF 69) is a `corollary` titled "Zusatz". **Hilfssatz** (PDF 74) is a `lemma` titled "Hilfssatz".
8. **Kronecker product sign** (PDF 74, and in A × B, P × R …): the page has a wide, flat ×. I wrote `\times`.
9. **Not-equal** (PDF 70 (15), PDF 71 "|c_ik| + 0"): the page has an equals sign with a vertical stroke (an old ≠). I wrote `\neq`.
10. **Fraktur letters** read on zooms: ℭ (Fraktur C, not 𝔈) for the group of ℜ (PDF 75, 77, 78). ℜ (with a tail) versus 𝔑 in (7), "ℜ = (𝔐, 𝔑)" (PDF 75). 𝔷 (3-shaped) versus italic z (PDF 69–73). In Satz VII (PDF 72) the left sides z₁ … z_r = f(…) are italic z, while on PDF 73 the corresponding left sides are 𝔷. 𝔱 versus t (PDF 71). ℌ, 𝔎, 𝔏, 𝔖 on PDF 78.
11. **Italic M, N, A, B** on PDF 78 ("Modul M", "Modul N", "Gruppen A und B", "A B zu ℭ") are italic Latin in the print, not Fraktur. Kept so.
12. **Page reference** "(S. 65)" (PDF 79): an `xref text="custom"` to the paragraph on printed page 65 (PDF 69) that begins "Wir gehen zum Beweise vom Modul 𝔐 aus", which gives r = r₁ linear combinations forming a full Hauptsystem erster Dimension (id schmeidler-1918-p65-proof).
13. **"Siehe im übrigen S. 5."** (footnote **), PDF 61): the page clearly prints "S. 5." This is probably the article's own p. 59 (the proof that 𝔐 is primary), or a page of another work. Kept as printed, with a comment, and with no link.
14. **Citations of works outside the book** (Macaulay pp. 74, 77, 82; Fuß Satz VI and S. 68f.) carry `<!-- XREF: outside this book … -->`. "Diss. …" references are kept as words.

## What looks wrong in the original (kept as printed, marked `As printed` in the source)

- PDF 67, Satz IV: the first line of the g-system has a_{m1}(y_m − η_m). The last line (a_{m1}(y₁ − η₁) + … + a_{mm}) and the determinant (row index first) call for a_{1m}. Confirmed at 600 dpi.
- PDF 68, Satz IV: 𝔑(y₁, …, y_n), where the variables are y₁, …, y_m. On a 600-dpi zoom the subscript reads as n; the reviewer should check it.
- PDF 70, (14): the last line has "b_{mr}𝔷_r + ⋯ + b_{mr}𝔷_r". The first term should be b_{m1}𝔷₁. Confirmed at 600 dpi.
- PDF 72, Satz VII module: no comma after the first line's "…))" or between "⋯" and F_{m−r}. The O^{h+1} has x_r − ξ_r rather than x_m − ξ_m.
- PDF 75, (3): no comma after F″_α.
- PDF 76: "indem wie als Matrix A" (for "wir").
- PDF 77: l_γ = Σ(φ(m,α)φ(n,β) − r_α s_γ). The second line has r_α s_β. Confirmed at 800 dpi.
- PDF 60, footnote *): "Definition des primären Modul" (dative without -s). PDF 74: "Wir stellen ein Hilfssatz an die Spitze" (for "einen"). Both are kept, with no comment.

## Faint or worn marks (kept at the sensible reading, each with a comment)

- PDF 64 "𝔐(x₁; …", PDF 68 "𝔵₁; …", PDF 71 "𝔷₁, …; 𝔷_m", PDF 71 "l₁(t₁, …; t_r)": a speck like a semicolon, read as a comma.
- PDF 60 footnote **): "447—465. 557—578": a full stop between the ranges, kept.
- PDF 66 footnote: its opening reads "* (Vgl.", with an unclosed parenthesis. Read as the mark *).
- PDF 72 "umfaßt also, alle": a speck after "also", omitted.
- PDF 74, matrix A × B, last entry a_{lk}b_{n1}: the b subscript is worn and could be read k1. I wrote n1, which the pattern of the matrix gives. In matrix A, the subscript l of a_{l1} … a_{lk} is thin and could be taken for 1.
- PDF 75 (4): the primes of G′_β, G″_β are blotted.
- PDF 76, "in (10) (11)": no comma visible after "(10)" at the line end.

## Conventions to add

- Kronecker product (Schmeidler, PDF 74): a wide, flat × → `\times`.
- Old not-equal (= with a vertical stroke, read "+ 0" by the OCR), PDF 70–71 → `\neq`.
- Schmeidler's further Fraktur letters: 𝔶 `\mathfrak{y}`, 𝔷 `\mathfrak{z}` (3-shaped, against italic z), 𝔱 `\mathfrak{t}`, 𝔓 𝔔 ℜ 𝔖 (modules), ℭ (Fraktur C, the third group, not 𝔈), ℌ 𝔎 𝔏 (classes).
