# Notes: dingler-1918, "Über wohlgeordnete Mengen" (Hugo Dingler)

Printed pages 40-55, PDF 44-59. Transcribed into `source/entries/dingler-1918.ptx`.

## What was done

- Pass 1: read the OCR (`./scan pagetext 44 59`) and every page at 300 dpi in zooms, with 600-dpi
  zooms where a glyph was in doubt; manifest in `manifest.md`.
- Pass 2: the whole entry, from the heading (PDF 44) to the date and footnote (PDF 59). Prose from
  the OCR, read line by line against the zooms; all mathematics from the zooms. Page comments
  at each printed page; byline in `<author>` with the printed byline in a comment.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Displays: PDF 48 has 1, PDF 49 has 9; the file has these 10 and no others. No other page sets a
  formula on its own line. ("Summe: Λ = L₁ + K₂ + K₃ + ⋯" on PDF 48 and "lim e_n = A_ω" with
  n = ω under it on PDF 49 stand in the text line after words, so they are inline.)
- Footnotes: 3 (PDF 44, 45, 59). No figures, no bibliography, no macros added.

## Structure (judgments)

- Untitled opening (PDF 44-46) → the chapter's `introduction`, with the two quoted results and
  the definitions 1.-12. as `ol`s.
- The paragraph "Ist R Limes von Reihen X ... Der Limes 1. Ordnung heißt „ω“." (PDF 46) follows
  item 12 with a paragraph indent and no number. Kept inside item 12, as a continuation of the
  definitions; "Sonst wird ..." is outside the list.
- "Satz:" → `theorem`, "Beweis:" → its `proof`, "Definition:" → `definition`, "Axiom:" →
  `axiom`, "Corrolar:" → `corollary`, "NB." → `note`. None is numbered in the original; PreTeXt
  numbers them. "Corrolare:" (PDF 56) with two statements is one `corollary` with two
  paragraphs. A Satz that continues with more unlabelled italic statements (PDF 51 "Ist ein Ding
  wohlbestimmt ...", PDF 52 two more "Ist die Basis ...") keeps them as more paragraphs of the same
  statement.
- Unlabelled upright paragraphs right after a definition, continuing it, are kept in that
  definition: PDF 50-51 ("Jede Gruppe von Bestimmungen ...", "Besteht keine Bestimmung ...");
  PDF 52-53 ("Dabei sollen ...", "Dann heiße ...", "Die Tätigkeit ..."); PDF 55 ("Ist W eine
  Limesreihe ..."), and "Dabei sollen ... / Dann heiße ..." of the konstruktive W-Reihe definition.
  "Ein Abschnitt ... Λ definierende Fundamentalreihe" (PDF 48) and "Die Angabe ... Anhängung"
  (PDF 48) are likewise kept in their definitions.
- The proof of the Satz on PDF 48 runs to "Wir füllen damit die erwähnte Lücke aus." (PDF 50),
  just before "II.". Cases 1.-3. (PDF 49) are an `ol`; case 3 holds the displays up to "usw.";
  "Wir nennen diese Operation ..." and "Wird dabei ..." follow the list as paragraphs of the proof.
  "die obigen Fälle 1. und 2." and "im Falle 2." are `xref`s to the list items.
- "a) das erste Element, b) die Erzeugungsregel." (PDF 51), set side by side, is an `ol`
  with `marker="a)"` and `cols="2"`.
- The date "Augsburg, Dezember 1917." is the last paragraph of part III.
- Words in „...“ are `<q>`; where the quoted words are italic on the page they are
  `<q><em>...</em></q>`. Satz statements are italic on the page and left plain (PreTeXt sets
  them italic). Titles of Dingler's and Hessenberg's books → `<q><pubtitle>...</pubtitle></q>`.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| I. | section 1 (empty title) | dingler-1918-part-1 |
| II. | section 2 (empty title) | dingler-1918-part-2 |
| III. | section 3 (empty title) | dingler-1918-part-3 |

The one reference to a part, "Teil II" (PDF 58), is `Teil <xref ref="dingler-1918-part-2" text="custom">II</xref>`.

## Conventions to add

- **≺ / <** (Dingler): the order of *elements* is printed with the curved precedes sign ≺
  (x ≺ e, x ≺ t, e₁ ≺ e₂, l ≺ x, x ≺ q: PDF 45, 47, 48, 52, 54, 55); comparisons of *series*
  and limits use the straight < and > (P′ < P, G < R, G₁ < G, i < k, L_i < L_k, R < R′,
  A(e₁e₂) < R, A_ω > R, A_ω < R, lim e_n > L: PDF 46, 48, 49). Write `\prec` and `\lt`/`\gt`.
  Read on each instance at 300 dpi, the doubtful ones (PDF 48 line 2) at 600 dpi.
- **⊢** for appending the next element (A ⊢ x, PDF 48 ff.): `\vdash`.
- **Z(II)** (Cantor's second number class; PDF 44, 56, 57, 58): a heavy Z, perhaps a sans-serif or
  bold face, then upright (II). Written `Z(\mathrm{II})`, the plain form.
- ***ω** (type of the inverse ω-series): an asterisk at the upper left of ω: `{}^*\omega`.
- **A(e₁e₂)** (Deckungslimes): italic A, not Δ or Λ (600 dpi, PDF 47). Λ (upright Lambda, PDF 48) is
  a different symbol, the Grenzreihe.
- **„B-bestimmt“, „W-Reihe“, „G-Ableitung“**: the italic capital is written `<m>B</m>-bestimmt`,
  `<m>W</m>-Reihe`, as Berliner and others write such compounds.

## Readings a reviewer should check

- PDF 50, line 3: "durch das Symbol A(e₁e_n)": the second subscript is small and blurred and
  looks like an x even at 600 dpi; read as n, which looks the same at that size in the e_n of
  PDF 49 (and the OCR there gave the same shape). Comment in the file.
- PDF 49, display "A(e₁e₁₁) ⊢ e₁₂; A(e₁e₁₂) ⊢ e₁₃ ⋯ A(e₁e_{k−1}) ⊢ e_{1k} ⋯": the third term's
  subscript is printed k−1, not 1,k−1 (checked at 600 dpi). Kept; possibly a misprint.
- PDF 49, display "A_ω ⊢ e₁₁: A_{ω1} ⊢ e₂₁; ...": after e₁₁ a colon, after the others semicolons.
  Kept as printed.
- PDF 49, display "E_{n−1}, 2E_{n−1}, ⋯, KE_{n−1}, ⋯": capital K (600 dpi), where the like display on
  PDF 48 has n (nE₂). Kept.
- PDF 49 "Ebenso bilden wir: A(e₁e₃) und A(e₁e₃) ⊢ e₄": both are e₃ as printed.
- PDF 54: "Sei dann F der durch die Fundamentalreihe F bestimmte Limes": the same plain italic F for
  the limit and the series (600 dpi). Kept.

## Faint marks (kept at the sensible reading, no question)

- PDF 46: "Ist ·R Limes von Reihen X": the R is printed upright, with a stray dot before it; read
  as the italic R (comment in the file).
- PDF 49: "reihe von L.": a speck by the L (the OCR read "J."); the page shows L.
- PDF 55: "folgen·": a raised point at the end of a paragraph, read as a full stop.
- PDF 55: "W-Reihe gegeben, indem": a comma with a speck.
- PDF 57: "auf anderen Wegen als": a speck after "Wegen" (the OCR read a full stop); no stop.
- PDF 57: a mark after "Überlegungen" at the line end (OCR "Überlegungen’"): a speck.
- PDF 58: "gesetzloses" (OCR "gesetzlosee"): the last letter is this face's round s.

## Looks wrong in the original (kept as printed)

- "Corrolar", "Corrolare" (for Korollar), throughout (PDF 47, 53, 56).
- PDF 56: "Jede konstruktive W-Reihe hat ein endliche Abbruchreihe" ("ein" for "eine").
- PDF 59: "Entwickelunganstöße" (no linking s).
- PDF 52: "wenn ein Element der Reihe nicht bestimmt ist auch kein folgendes": no comma (the
  repeat on PDF 55 has one).
- PDF 52: "(B-bestimmt gegeben, hergestellt)": no comma after "B-bestimmt", twice.
- PDF 57: "(... liegt ihre systematische Behandlung sehr im Argen)." The full stop is outside
  the bracket.
- PDF 47: "dem (e₁ und) e₂ angehört": as printed.
- The OCR's misreadings ("Batze", "aur", "su", "Lamesaufbau", "ezistenzmäßigen", "Albruchelementen",
  "g" for q on PDF 54, "AR" for R on PDF 45) are not in the page; the transcription has what the
  page prints.

## Hyphenation

Words broken at a line end are joined (Limesreihe, Fundamentalreihe, Limesaufbaues, Kurvenbegriff,
W-Reihen at "W-/Reihen" on PDF 57, ...). "nicht-gegeben" (PDF 57) is hyphenated mid-line and kept.
"Limesauf bau" with a gap in the type is one word.

## References outside the book

"l. c." (Dingler's Habilitationsschrift, München 1912) at VI. 32, 33, 34, 17, 24, II. 16 and
"Teil (B)": each with `<!-- XREF: outside this book (...) -->`. No reference to another entry.
