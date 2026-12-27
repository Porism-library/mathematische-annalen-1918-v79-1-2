# Manifest: bernstein-1918, "Quelques remarques sur l'interpolation"

Printed pages 1–12, PDF pages 5–16. In French; the closing editorial note is in German.
Text sources: the Tesseract layer (`./scan pagetext`) is very poor on these pages;
the library's own OCR (`transcription/library.txt`) was used as a second reading for
the prose. Every line was checked on the page images and zooms.

## 1. Front matter

- Title (PDF 5): "Quelques remarques sur l'interpolation." (final period dropped, PreTeXt supplies none in a chapter title).
- Byline (PDF 5): "Par Serge Bernstein à Charkow." → `<author>Serge Bernstein</author>`; "à Charkow" is the affiliation, not kept in the author element (recorded in a comment).
- No abstract, date, keywords. Closing "Bemerkung der Redaktion" (PDF 16) states the paper was received July 1914.

## 2. Divisions

The article is numbered paragraphs 1.–8., without titles. Each is a `section` with `<title/>`.

| printed | page (PDF) | xml:id |
|---|---|---|
| 1. | 1 (5) | bernstein-1918-art-1 |
| 2. | 2 (6) | bernstein-1918-art-2 |
| 3. | 5 (9) | bernstein-1918-art-3 |
| 4. | 6 (10) | bernstein-1918-art-4 |
| 5. | 7 (11) | bernstein-1918-art-5 |
| 6. | 8 (12) | bernstein-1918-art-6 |
| 7. | 9 (13) | bernstein-1918-art-7 |
| 8. | 11 (15) | bernstein-1918-art-8 |
| Bemerkung der Redaktion | 12 (16) | bernstein-1918-redaktion (`paragraphs` in the chapter's `conclusion`) |

## 3. Numbered and unnumbered items

Unnumbered italic statements (no heading printed; marked up as blocks per the standing rule):

| what | page (PDF) | class | xml:id |
|---|---|---|---|
| Runge's theorem ("théorème fondamental suivant") | 1 (5) | theorem | bernstein-1918-theorem-runge |
| "la proposition suivante" | 1 (5) | proposition | bernstein-1918-proposition-equidistant |
| "un lemme préliminaire" | 2 (6) | lemma | bernstein-1918-lemma-preliminary |
| "une première proposition que voici" | 8 (12) | proposition | bernstein-1918-proposition-extrapolable |

Equations (printed numbers, one run for the article):

| printed | page (PDF) | xml:id | numbering |
|---|---|---|---|
| (1) | 4 (8) | bernstein-1918-eq-1 | number="yes" |
| (2) | 5 (9) | bernstein-1918-eq-2 | number="yes" |
| (3) | 7 (11) | bernstein-1918-eq-3 | number="yes" |
| (4) | 10 (14) | bernstein-1918-eq-4 | number="yes" |
| (5) | 10 (14) | bernstein-1918-eq-5 | number="yes" |
| (6) | 11 (15) | bernstein-1918-eq-6 | number="yes" |
| (7) | 11 (15) | bernstein-1918-eq-7 | number="yes" |
| (8) | 11 (15) | bernstein-1918-eq-8 | number="yes" |
| (8^(bis)) | 12 (16) | bernstein-1918-eq-8bis | `\tag{8^{(\text{bis})}}` |

Footnotes (all marked "*)"): PDF 5 (Runge), 6 (quasi-analytiques), 7 (Stirling), 10 (Jackson), 12 (nœuds), 13 (Weierstrass), 14 (Markoff).

## 4. Numbering

Journal volume, `porism.numbering="article"`; equations numbered 1–8 in one run; 8 bis hand-tagged.

## 5. Macros and notation

No new macros. `\mathrm{Max}` for "Max". Relation signs per conventions: ≦ → `\leqq`, ≧ → `\geqq`, < plain.
Greek: α (arbitrary node), ρ (written `\varrho`: the typeface's open-tailed rho, as in the book's convention for Hausdorff), λ, δ, ε.

## 6. Bibliography

No bibliography; references are in footnotes and text (Runge 1901; Bernstein, Mém. Acad. Belgique 1912; Jackson, Trans. AMS 1913; Bernstein, Comm. Soc. Math. Kharkow t. 13; Bull. Acad. Belgique 1913; Encyklopädie II A 2).

## 7. Figures and tables

None.

## 8. Render risks

`\leqq`, `\geqq` (amssymb; MathJax has them).

## 9. Unreadable

None outright; doubtful small glyphs are listed in notes.md.

## 10. What looks wrong in the original

See notes.md.

## 11. Judgments

See notes.md.
