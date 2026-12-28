# Notes: konig-1918

Robert König, *Die Reduktions- und Reziprozitätstheoreme bei den Riemannschen Transzendenten*,
printed pages 76–135, PDF 80–139. The entry runs from the title at the top of PDF 80 to the
footnote at the foot of PDF 139. Bohr's article begins on PDF 140.

## What was done

- Pass 1: I read the OCR text of every page and looked at each page in 300-dpi bands. Then I
  wrote `manifest.md`, which gives the divisions, numbering, notation table and figure.
- Pass 2: I wrote `source/entries/konig-1918.ptx`. The prose comes from the OCR, checked
  against 300-dpi zooms line by line. All the mathematics was read from the zooms, at
  450–800 dpi where a subscript or a sign was in doubt. The OCR's mathematics is unusable
  and was not used.
- The figure on PDF 87 is cropped as `assets/konig-1918-figure-1.pdf/.svg`, box
  (188, 216, 160, 89) pt. It is not redrawn.
- Pass 3: `./scan validate` is clean, and every reference has its target. No HTML or PDF
  build was made (that is the worker's and reviewer's job).
- No macros were added to `main.ptx`.
- Counts in the file: 253 `md`, 58 `fn`, 39 theorem-like blocks, 1 figure. There is a page
  comment for every printed page from 76 to 135.
- **Display count, not done as a separate pass.** I wrote each display as I met it on the
  zooms, page by page, but I did not recount the displays per page afterwards. A reviewer
  should spot-check the count, especially on PDF 99, 104, 109 and 135, which have many
  small displays.

## Renumbered divisions

PreTeXt cannot keep the article's numbering: Abschnitte I.–VII. hold §§ 1–24 numbered
straight through. The Abschnitte are `section`s, numbered 1–7, and the §§ are
`subsection`s, numbered within them. Every reference to a § in the entry is an `xref` with
`text="custom"` and the printed label ("§ 12"), so the reader sees the printed number.

| printed | PreTeXt | xml:id |
|---|---|---|
| I.–VII. Abschnitt | 1–7 | konig-1918-abschnitt-1 … -7 |
| § 1, § 2, § 3 | 1.1, 1.2, 1.3 | konig-1918-sec-1, -2, -3 |
| § 4, § 5 | 2.1, 2.2 | konig-1918-sec-4, -5 |
| § 6 – § 11 | 3.1 – 3.6 | konig-1918-sec-6 … -11 |
| § 12 – § 16 | 4.1 – 4.5 | konig-1918-sec-12 … -16 |
| § 17 – § 19 | 5.1 – 5.3 | konig-1918-sec-17 … -19 |
| § 20, § 21 | 6.1, 6.2 | konig-1918-sec-20, -21 |
| § 22 – § 24 | 7.1 – 7.3 | konig-1918-sec-22 … -24 |

## Conventions to add

- **Complementary class (König):** a breve over the letter, `\breve{K}`,
  `\breve{\mathfrak{N}}`, `\breve{E}`. This extends the existing König rule for 𝔐̆.
- **Branch marks set over a symbol:** the small letters a, ă, a′ (or "a, −", "−, ă") set over
  a function or a variable are written `\overset{a}{y}`, `\overset{\breve{a}}{\breve{y}}`,
  `\overset{a,-}{E}`. On PDF 100 and later the mark over a complementary symbol is clearly
  ă (a with a breve), and I wrote it that way everywhere. On PDF 101 and later, a wide
  arc under-brace joins the mark to "dF". It is not reproduced.
- **Divisors set under a symbol:** `\underset{\mathfrak{M},\mathfrak{N}}{E_{ik}^{(h)}}`.
- **Sans-serif capitals** E, F (the modified functions of (37), (38), (49)) and A (the counts
  of (55)) are `\mathsf{...}`.
- **Bracket symbol** [β over r, s] is `\genfrac{[}{]}{0pt}{}{\beta}{r, s}`.
- **Old not-equal sign** (=|=) is `\neq`, as in the Bohr entry.
- **Ditto marks** ,, inside displays are `\text{,,}`.
- **Closing unnumbered heading** after the last section ("Schlußbemerkung") is a titled
  `note` in the chapter's `conclusion`, following the Bernstein entry's "Bemerkung der
  Redaktion".

## Judgments for the reviewer

1. **Theorem blocks (throughout).** The article numbers no statements. It names them in bold
   instead ("Vertauschungstheorem II_1:", "Reduktionstheorem I_1(τ^s):", "Ableitungssatz
   I_h:", "Entwicklungstheorem I_{h+1}:", "Reziprozitätstheorem I_1:",
   "Partialbruchdarstellung:"). Each is a `theorem` titled with its printed name. Each
   starred Korollar (II_1*, III_2*, II_2*(τ^s), III_2*, I_1*) is a `corollary`.
   - Unheaded italic statements are untitled `theorem` blocks, under the standing rule: the
     two Partialbruch sentences in § 4 and § 5, Entw. I_1 and II_1 in words, Red. II_2(τ^s),
     Red. III_2(t^r), and the allgemeine Reduktionssatz.
   - The two italic definitions of the Multiplum in § 2 are `definition` blocks.
   - The cost: PreTeXt adds its own "Theorem 3.4"-style numbers, which the article does not
     print. No printed numbers are disturbed, because the article has none. Please check
     that this is acceptable here, given that Bohr and Hausdorff chose paragraphs to protect
     printed numbers.
2. **Spaced run-in words** "oder in Worten: Reduktionstheorem 2. Art 1. Stufe für die
   Funktionen:" (PDF 123, 126) are used as the block's title. The words "oder in Worten" stay
   as a paragraph before the block. "Zusatz 1/2/3" (PDF 138) are `term`s inside paragraphs.
3. **"Einleitung." (PDF 80)** is not printed, because a chapter's `introduction` takes no
   title (same as Bohr).
4. **Footnote *) on PDF 81** lists König's works I.–VIII. as a hanging list. A footnote holds
   no list, so the items run on inside it, as "I. … II. …".
5. **Footnote marks in displays** (PDF 87 (1), 95 (17), 98, 99, 100): a mark that stands at
   the end of a display is placed as an `fn` right after the `md`.
6. **Footnote mark printed three times** (PDF 96, after each "wobei" of items 4., 5., 6.).
   There is one footnote. It is attached at item 4, and the other two marks are recorded in
   comments.
7. **Ellipses** ". . . . . ." after "wobei" (PDF 95–96) stand for omitted text, by the author's
   own footnote. They are kept as spaced periods.
8. **Figure (PDF 87):** cropped at 40% width, empty caption, with a description.
9. **Schlußbemerkung (PDF 139):** a titled `note` in the `conclusion`, with the dateline as
   its last paragraph.
10. **(54) and the hand tags.** The article prints (54a), (54b), (54c) and no plain (54). So
    (55)–(70) are written with `\tag{N}`, and the references to them are `xref
    text="custom"`. In this way PreTeXt's counter cannot show (55) as 54.

## Letters and marks settled on the glyph

- **Fraktur 𝔟 vs 𝔡 (PDF 82 ff.):** the two Stellen 𝔟_β and 𝔡_δ are distinct Fraktur letters
  throughout (compared on PDF 92 and PDF 94).
- **𝔵 (PDF 98–106):** the basis functions are written Fraktur 𝔵 (`\mathfrak{x}`). Compared
  with the book's rule (PDF 62/173), the glyph is closer to Schmeidler's 𝔵 than to
  Hausdorff's ξ, but it is small. **Please check.**
- **ε exponents in (6) (PDF 89):** the exponents of 𝔞 in the Verzweigungsteiler are read as
  ε_1 … ε_n (the ε of (2)). The glyph is tiny and worn.
- **(54c), PDF 117:** the minus before β in the first numerator is broken; only a fragment
  prints. It is read −β+1, as in the last line of (54c).
- **ξ_τ in § 24 (PDF 139):** read as Greek ξ.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 83: in the third row of the display in the Einleitung, the left subscripts under F
  show no breves (PDF 82 has them).
- PDF 87: "α_1 = α_1′ + i_1α″" in the normal-form conditions (PDF 88 has iᾰ_1″).
- PDF 93/97: (24) prints no "a" over 𝔉, unlike (22).
- PDF 101: in Entw. I_1, items 1. and 2. have the lower limit γ = 1, and items 4. and 5. have
  γ = 0.
- PDF 105: in Entw. II_{h+1} 3., the second sum has no binomial coefficient.
- PDF 109: (46) prints the superscript (γ+1) where (h+1) is expected.
- PDF 116: in Vert. II_2, the second inner sum's index is "i = 1, ε_j ≠ 0" (i, not j).
- PDF 116: "(§ 9)" for the property of φ̆ that is stated in § 4 (9).
- PDF 117: (54c), second numerator, prints −β (without +1).
- PDF 119: in Vert. III_2, the first factor's argument in the braced sum is (z, 𝔞_j), while
  the shortened form prints (x, 𝔞_j). In III_2*, the second denominator is "dz".
- PDF 121: in Red. I_1(τ^s) 5., the second argument is printed "y_{∞j}" for 𝔭_{∞j}.
- PDF 121: "Entwicklungssatz I_1 von § 10" (Entw. I_1 is in § 7).
- PDF 122: "von (K)" before the integrals, without a breve (checked at 600 dpi), though the
  integrals are of 𝔉̆.
- PDF 124: in 3., the bracket's subscript prints τ^2 where τ^{−2} is meant.
- PDF 126: "II_{h+3}(t^r)" (II_{h+1} expected).
- PDF 127: "für s = 0, 1, 2, ⋯" where r is the running index.
- PDF 129: in 5., the summation runs over δ, with the prefactor γ.
- PDF 130: the display for 𝔫_ν prints "m" over z.
- PDF 131: the last display before Rez. I_1 prints 𝔉̆^{(s+1)} on the right. In I_1*, the
  third line also has 𝔉̆^{(s+1)}, with the subscript t^r.
- PDF 133: in item 3., the middle term is D_0/t (D_1/t in the other items).
- PDF 134: "von allen τ_j verschiedene Stelle" (τ is clear at 500 dpi).
- PDF 136: in (66), line 2, the last denominator is "dz".

## Not settled / for a person

- 𝔵 versus ξ on PDF 98–106 (above).
- The block policy (Judgment 1), if the book prefers paragraphs for unheaded statements.
