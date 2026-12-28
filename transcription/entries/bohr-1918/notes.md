# Notes: bohr-1918

Harald Bohr, *Zur Theorie der allgemeinen Dirichletschen Reihen*, printed pages 136-156,
PDF 140-160. The entry runs from the title on PDF 140 (below the end of König's article)
to the last line of PDF 160. Hausdorff's article begins on PDF 161.

## What was done

- Pass 1: I read every page image with the OCR text beside it and wrote `manifest.md`.
- Pass 2: I wrote `source/entries/bohr-1918.ptx`. The prose comes from the OCR, checked
  line by line against 300-dpi zooms. All the mathematics comes from zooms, at 450-600 dpi
  where it is dense (PDF 148 foot, 149, 155). The OCR's mathematics was useless and was
  not used.
- Fig. 1 (PDF 150) is cropped as `assets/bohr-1918-figure-1.pdf/.svg`, box (88, 103, 93, 68) pt.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays per page, counted on the scan and in the file, agree: 140:3, 141:7, 142:5, 143:9,
  144:3, 145:8, 146:6, 147:8, 148:8, 149:6, 150:3, 151:7, 152:9, 153:3, 154:6, 155:5,
  156:9, 157:9, 158:10, 159:10, 160:6.
- No macros were added to `main.ptx`.

## Judgments for the reviewer

1. **Blocks and the shared counter (PDF 140-160): the main judgment.** The article prints
   four numbered statements, Satz 1-4. It also prints, without a heading or number: italic
   Sätze (PDF 142, two; PDF 160, one), definitions (the Basis with properties I-III,
   PDF 140-141; the ganzzahlige Basis, PDF 142; "Definition:", PDF 158), and examples
   ("Beispiel 1:", "Beispiel 2:" twice, PDF 141-143; "Beispiel:", PDF 148; "Beispiel.",
   PDF 159). In this book every block shares one counter. If each of these were a block,
   Satz 1 would print as "Satz 8" and Satz 4 as roughly "Satz 13".
   - I kept the page's numbers: only Satz 1-4 are `theorem` blocks, numbered 1-4.
   - The unnumbered statements, definitions, examples and "Bemerkung zu Satz …" stay as
     paragraphs. Italic text is `<em>`, and spaced run-in words ("Beispiel 1", "Definition",
     "Bemerkung zu Satz 2") are `<em>`.
   - This departs from the standing rule that an unheaded statement is still a theorem
     block. Please decide which rule should win in this book.
   - The Bemerkungen I-IV of § 6 (PDF 158-159) are `remark` blocks titled with their Roman
     numerals, so they show "Bemerkung I" … "IV" and take nothing from the counter.
2. **"Einleitung." heading (PDF 140):** PreTeXt allows no `title` on a chapter's
   `introduction`, so the heading word "Einleitung" is not printed. The text is the
   chapter's `introduction`, with a comment. A better form would be a convention for the book.
3. **Basis properties I-III (PDF 140-141):** set as an `ol` with marker "I.". The li
   have ids, and "(nach I)" is an `xref` to item I.
4. **Proofs:** "Beweis:" / "Beweis." after Satz 1, 2 and 3 are `proof` elements inside the
   theorem. Satz 4 has no "Beweis", so its argument is a plain paragraph. Kronecker's theorem
   (PDF 148) is printed in italics inside the proof of Satz 1. It is a paragraph with `em`,
   since a proof can hold no theorem.
5. **Small type (PDF 148-150):** the example from "Beispiel:" to the end of § 3 is set in
   small type. A comment records this; nothing else marks it.
6. **Footnote on a display (PDF 144):** the mark *) stands at the end of the display
   ℜ(x_1) = β_1σ_0, …. The `fn` is placed right after the `md`.
7. **Footnote marks:** following the Berliner entry, the ")" of a printed "*)" mark is not
   kept after the `fn`.
8. **Spaced inside italic (PDF 144):** "unabhängig voneinander" is spaced inside the italic
   definition of U. One `em` covers the whole sentence; the extra emphasis is not marked.

## Letters and marks settled on the glyph (reviewer, please check)

- **ν or n, PDF 143:** in λ_ν/r = 1/(nr) (n = 1, 2, 3, ⋯), the subscript of λ has the
  pointed, hooked shape of Greek ν, while the range and the right side use n. It is
  transcribed λ_ν, as printed. A misprint for λ_n is possible.
- **ν, PDF 154-155:** φ_ν^{(m)}, "bei jedem festen ν", θ_ν, φ_ν are read as Greek ν. The
  glyph at "festen ν" (PDF 154) has a pointed foot and a hook.
- **v, PDF 159:** the exponents in λ_n = log n = v_1 log p_{n_1} + … and in
  z_{n_1}^{v_1} … are round-bottomed. They match the Latin v of |v − u| (PDF 146), so they
  are transcribed as Latin v. If the reviewer sees ν, change all eight places on PDF 159
  together.
- **ε/3, PDF 147:** in the second "< ε/3" (the display after "sowie für alle reellen t"),
  the 3 is worn and looks closed, like an 8, at the scan's resolution. The same 3 is open in
  "2ε/3" on the same page, and the argument needs 3. Transcribed as 3, with a comment.
- **ε/3, PDF 148:** in |f(σ_0+it_0) − u| < ε/3 + 2ε/3 = ε, the first denominator is worn
  and could pass for a 2. Transcribed as 3, with a comment.
- **ε̄_1, PDF 148:** a speck over ε_1 in |μ_m − φ_m − 2πG·g_m| < ε_1. Read as ε_1.
- **≦ in the intervals, PDF 149-150:** −1 ≦ ξ_1 ≦ 1, −1 ≦ ξ_2 ≦ 1. On PDF 149 the bars of
  the first pair are faint; all are written `\leqq`, as the conventions read PDF 150.
- **Faint marks, kept at their sensible reading with comments:**
  - the last digit of "1913" in footnote 1 (PDF 140);
  - a speck after y_1' in F(x_1', x_2', ⋯) = G(y_1', y_2', ⋯) (PDF 145);
  - the broken "=" in |ξ_3| = 1 (PDF 150);
  - the minus in |f_L(s) − g(s)| < M (PDF 153), printed with a small stroke below it;
  - the lower limit "n = 1" of the second sum in the ∼ display (PDF 158), which looks
    like "q = 1";
  - the subscript of λ_n in Σ b_n e^{−λ_n s} (PDF 160, first display).
- **Old not-equal sign:** "λ_n =|= 0" (a + with two bars) is written `\neq` throughout,
  as scans.md directs.

## What looks wrong in the original (kept as printed)

- PDF 143: Beispiel 2 prints B = {log 2, log 3, ⋯, log p_n, ⋯} without log 5. That is
  fine as printed and needs no correction.
- PDF 148: the exponent list gives λ_9 = log 3 and λ_10 = 1 + log 2, but the general term
  λ_{n+10} = (n+1) log 3. The coefficients on PDF 149 (a_9 = −3/4, a_10 = −1/8) agree with
  this order, so the list is consistent with itself.
- PDF 153 and 157: "λ_1 < λ_2 ⋯ < λ_n ⋯" (PDF 153) and "λ_1 < λ_2 < λ_3 ⋯ < λ_n ⋯"
  (PDF 157) each lack one "<" before the dots, as printed.
- PDF 155: "Bemerkung zu Satz III" and PDF 148: "womit der Satz I bewiesen ist" print
  Roman numerals for the Sätze numbered 1 and 3. They are kept as the link text of `xref`s
  to Satz 1 and Satz 3.
- PDF 159: "die Zerlegung von n im Primfaktoren" ("im" for "in"), as printed.
- PDF 151: "bei jedem beliebig kleinem δ > 0", as printed.

## Renumbered divisions

None. § 1-6 are sections 1-6, and the Einleitung is the chapter's introduction.

## Conventions to add

- ℜ (Fraktur R, real part, Bohr PDF 144 ff.): `\Re`.
- An unnumbered "Einleitung." heading before § 1: how to keep the heading word, given
  that `introduction` has no `title`.
- Small type for an example: no markup, only a comment (PDF 148-150).
- Unheaded italic Sätze and unnumbered Beispiele/Definitionen in an article whose numbered
  Sätze must keep their printed numbers: see judgment 1.

## References

- Within the entry: § 1 and § 5, equations (1)-(7), Satz 1-4, Fig. 1 and Bemerkung item I
  are all `xref`s. "Paragraphen 3 und 4" links to the two sections.
- Outside the book: Bohr 1913 (Göttinger Nachrichten), Schoenflies 1913 (S. 180) and
  Carathéodory 1918 (S. 57). Each has an `<!-- XREF: outside this book ... -->` comment.
- "die in der Einleitung zitierte Abhandlung" (PDF 147) stays as plain words.
