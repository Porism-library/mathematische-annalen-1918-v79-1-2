# Manifest: mohrmann-1918

H. Mohrmann, "Über die Graßmannschen Doppelverhältnisse von vier geraden Linien im Raum",
Math. Ann. 79 (1918), printed pages 180–197 = PDF 184–201 (printed = PDF − 4). The entry
begins at its title on PDF 184 (the top of that page is show-through only; Hausdorff's article
ends on PDF 183) and ends with the place and date on PDF 201 (Reye begins on PDF 202).

## 1. Front matter

- Title (PDF 184), as printed.
- Dedication and byline in one block (PDF 184): "Herrn Professor Dr. Max Noether zu seinem
  fünfzigjährigen Doktorjubiläum am 5. März 1918 gewidmet von Hans Mohrmann in Karlsruhe i. B."
  → `<author>Hans Mohrmann</author>` plus a byline comment; the dedication is the first `p` of
  the introduction.
- "Inhalt." (PDF 184): the article's own table of contents with page numbers → titled
  `paragraphs` with a `tabular`; page numbers are `xref`s to the divisions.
- Closing line "Karlsruhe i. B., d. 27. Februar 1918." (PDF 201).

## 2. Divisions

| printed | element | xml:id | page |
|---|---|---|---|
| Einleitung. | `paragraphs` in the chapter's `introduction` | mohrmann-1918-einleitung | 181 |
| I. Analytischer Ansatz. | section 1 | mohrmann-1918-part-1 | 181 |
| II. Beziehungen … zweiter Ordnung. | section 2 | mohrmann-1918-part-2 | 183 |
| III. Die sechs linearen Kongruenzen … bilden. | section 3 | mohrmann-1918-part-3 | 184 |
| IV. Quadrupel … kovariante Komplexe. | section 4 | mohrmann-1918-part-4 | 186 |
| IV A. | subsection 4.1 | mohrmann-1918-part-4-a | 187 |
| IV B. | subsection 4.2 | mohrmann-1918-part-4-b | 188 |
| IV C. | subsection 4.3 | mohrmann-1918-part-4-c | 189 |
| V. Quadrupel … kovariante Kongruenzen. | section 5 | mohrmann-1918-part-5 | 190 |
| V A. | subsection 5.1 | mohrmann-1918-part-5-a | 190 |
| V B. | subsection 5.2 | mohrmann-1918-part-5-b | 194 |
| V C. | subsection 5.3 | mohrmann-1918-part-5-c | 196 |
| Schluß. | `paragraphs` in the chapter's `conclusion` | mohrmann-1918-schluss | 197 |

Articles 1.–18. run straight through the divisions (bold run-in numbers). 1.–17. are
`paragraphs` titled with the number (mohrmann-1918-art-N); 18. sits inside the Schluß
`paragraphs` (no nesting allowed) as a `p` beginning "18." with id mohrmann-1918-art-18.
Text before the first subsection of IV and V (arts 6, 10) goes in the section's `introduction`.

## 3. Numbered items

Sätze 1–8 → `theorem` (mohrmann-1918-satz-N), PDF 188, 189, 192, 192, 193, 197, 199, 200;
"Korollar:" (PDF 200, unnumbered) → `corollary` mohrmann-1918-korollar.

Displays: (1)–(11) are the article's run → `number="yes"` (mohrmann-1918-eq-N); (5') hand
tag; a second "(8)" inside Satz 2 (PDF 190) hand tag `\tag{8}`; (12a), (12b), (13a)–(13c),
(14a), (14b), (15), (16), (17), (18a), (18b), (18c), (19), (20), (21), (22a), (22b), (22c) hand
tags (mohrmann-1918-eq-12a etc.). Unnumbered displays: PDF 186 (∏, ∑), 187 (F = C), 188 (k ≡),
190 (V² − W²), 191 (W² − UV; U = V), 194 (W² − UV; U + V), 195 (ε; cross ratio; pencil;
ε), 196 (two lines), 197 (two lines; general formula; Satz 6 values), 198 (system of three),
199 (UV − W²; cos/sin; tg; schema), 200 ((λ)).

Figure: one uncaptioned figure, PDF 191 → mohrmann-1918-figure-1 (asset figure-1).
Table: PDF 201, uncaptioned → bare `tabular` in the Schluß.

## 4. Numbering

Journal mode (porism.numbering="article"): theorems 1–8 match Satz 1–8.

## 5. Macros

None needed; `\mathrm{tg}` written in place.

## 6. Bibliography

No reference list; works are cited in footnotes (`pubtitle`).

## 7. Figures

PDF 191, top of page: triangle I, II, III, circles q₁–q₃, lines p₁–p₃, t₁–t₃, points G₁–G₃,
circle k. Cropped from the scan.

## 8. Render risks

`\varrho`, `\varepsilon`, `\varphi`; brace-stacked h over h in cross ratios.

## 9–11. See notes.md.
