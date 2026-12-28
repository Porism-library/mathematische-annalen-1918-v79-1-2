# Notes: hausdorff-1918, "Dimension und äußeres Maß" (Felix Hausdorff)

Printed pages 157–179, PDF 161–183. The entry runs from the title on PDF 161 to "Greifswald, März 1918." and the footnote on PDF 183; the rest of PDF 183 is blank (the faint "Inhalt" there is show-through from the next leaf).

## What was done

- Read the skill, `scans.md`, `pitfalls.md`, `identifiers.md`, the conventions and the survey; wrote `manifest.md`.
- Read every page image, then zoomed every paragraph and display at 300 dpi, and single glyphs at 600–1000 dpi where they were in doubt. Prose was taken from `./scan pagetext` and corrected against the zooms; all mathematics was read from the zooms.
- Wrote `source/entries/hausdorff-1918.ptx`: an `introduction` (the untitled opening paragraph), then the numbered paragraphs 1.–13. as `section`s with `<title/>`, page comments for printed pages 157–179, and `Original` comments.
- Cropped the interval diagram on PDF 173 as `assets/hausdorff-1918-figure-1` (box 47, 174, 262, 46 pt). I checked the crop: it runs from the "0" to "ξ₀." with nothing cut off.
- `./scan validate`: clean, and every reference has its target.
- No macros added to `main.ptx`.

## Counts

- Sections 13, plus the introduction. Footnotes 8 (PDF 161 ×2, 166, 167, 171, 173, 179, 183).
- Numbered equations (1)–(13), all `number="yes"` (the article's own run). Hand-labelled rows (α)–(ε) (PDF 171) and (ζ), (η), (ϑ), (ι) (PDF 172) use `\tag{$…$}`.
- Theorem blocks 3 (PDF 163, 165, 176). One figure (PDF 173).

## Judgments for the reviewer to check

1. **Theorem blocks and the printed "Definition 1/2"** (PDF 163, 165, 167, 170, 176). The page has three statements with no heading. Two are set in italics: PDF 163 "Diese Mengenfunktion erfüllt …" and PDF 176 "Die Menge A ist also von der Dimension [λ(x)]." The third, on PDF 165, is the statement introduced as "den Satz", set in roman. Under the standing rule all three are `theorem` blocks. The definitions print as "Definition 1." and "Definition 2." in spaced type. All blocks share one counter, so as `definition` blocks they would show as Definition 3 and Definition 4, against the printed numbers, and the text cites them as "Definition 1" and "Def. 2". I therefore kept them as paragraphs whose run-in words are `<em>Definition 1.</em>` and `<em>Definition 2.</em>`, with ids `hausdorff-1918-def-1` and `-def-2` for the references. This is the same choice the Bohr entry made. Please check this trade-off. The PDF 165 statement is set in roman, so a reviewer may prefer it as plain paragraphs. The PDF 176 sentence is a one-line conclusion, so it could be read as emphasis rather than a theorem.
2. **Formulas set beside text on the same line** ("…, so ist  L(A) ≦ L(A₁)+⋯" in condition III on PDF 162; "stets  hL(A) ≦ M(A) ≦ kL(A)  gilt"; "positive ε  M(A) ≦ εL(A)  gilt"; "wobei", "also", "folglich", "Durch", "Daher folgt", "demnach", "Vermöge der Abbildung", "Die inverse Funktion", "Die Abbildung", "die Forderung (1)", "Ersetzt man (2) durch"). The page sets each of these apart from the words, centred, with wide space around it, so they are displays (`md`), with the words as text before or after. On PDF 165 "ein äußeres Maß." stands to the right of the display and follows it as text.
3. **Lines left inline:** "*Dimensionen niedriger als* (1): λ(x)/x → ∞." and "*Dimensionen höher als* (1); λ(x)/x → 0." (PDF 171) are indented lines of text that carry a formula, so they are kept as paragraphs. The three "entweder / oder / oder" lines beneath them are an unmarked list (`ul marker=""`).
4. **Lists.** Conditions I.–V. (PDF 162) are an `ol marker="I."`. The properties A), B) of Nr. 4 and the examples A)–G) of Nr. 6 are `dl`s, with references as `xref text="custom"` ("A)", "G)"). The Nr. 6 list is split in two by the paragraph "Hiervon sind d und Δ …" that the page prints between C) and D). The statements α), β), γ) of Nr. 3, 7 and 12, and the cases A), B), C) of Nr. 10, are paragraphs that begin with their label. They are set in roman, and each is followed by its proof in running text.
5. **The interval diagram** (PDF 173) is made of type and rules. I cropped it as a figure with an empty caption, which PreTeXt will number "Figure 1" although the page prints no number. It could instead be redrawn, or set as a display with over- and underbraces.
6. **ε** is `\varepsilon` throughout. It is the small two-bowl epsilon (PDF 162, 163, 168), distinct from the italic s of "s₀", "ss₁ : tt₁" on PDF 168, which I compared at 900 dpi.
7. **z, not s:** "z = f(x, y)" and "z-Achse" on PDF 168 use the descending ʒ-shaped italic z, unlike the italic s of "Punkt s".
8. **Subscripts on PDF 171.** In the log-scale display, the second factor's subscript and exponent are blurred; I read them as l₂ and p₂, which the run l, l₂, …, l_k requires. In "das nächste nichtverschwindende p_k < 0" and "p_k > 0" the subscript reads as k (zoomed), as distinct from the p_i of "das erste nichtverschwindende p_i".
9. **Radicals:** "√10 L(M+ε)" on PDF 182 prints a short radical over "10", which I read as √10, as in the line above.
10. **Page reference** "in dem S. 166 erklärten Sinne" (PDF 177) is an `xref text="custom"` to the paragraph on printed page 166 (PDF 170) that defines higher and lower dimension through μ/λ → 0 (`hausdorff-1918-p166-order`).

## What looks wrong in the original (kept as printed)

- PDF 170: no full stop after "von der Dimension [λ(x)]" before "Die Dimension [x^p] …".
- PDF 174: "d. h" with no final full stop, at the end of a line.
- PDF 179: "der äußeren Masse" with ss, where the article elsewhere writes "Maße".
- PDF 175, case C): "α* = u(η₂) − v(y₁) > u(η₂) − v(η₁) + u(y₂) − v(y₁)". At 900 dpi the sign is a plain >, though the argument gives only ≧. Kept as >.
- PDF 163 and 168: the citations "(S. 17 ff.)" and "(S. 21)" give page numbers that lie outside the page range 404–426 of the Carathéodory paper cited on PDF 161. Kept as printed; perhaps they refer to a separately paginated offprint.
- PDF 180: "inbezug" (one word) beside "in bezug" elsewhere. Kept.

## Faint or broken marks (sensible reading kept, with a comment in the source)

- PDF 161: a speck after "weder Null" that could be a comma; read as no comma.
- PDF 165: the comma after "affiner" is small and broken; kept.
- PDF 165: in the Satz display the arrow under "lim inf." does not print ("ϱ 0"); read as ϱ → 0.
- PDF 167: "+ ε" stands slightly beyond the right edge of the type area and is lighter, but it is printed.
- PDF 170: "jedes", whose j does not show at the start of the line.
- PDF 171: only two of the three dots before the last factor print; written \cdots.
- Broken letters read as the word: "Bëweis" (PDF 168), "U̶mfange" (PDF 174), "Kuɼve" (PDF 183), "habe•den" (PDF 175).
- A reader's pencil underline under "ergänzungsweise" (PDF 174) is not part of the text.

## Doubtful digits in footnotes

- PDF 166, Blaschke: "S. 12". The second digit is blurred and could be 9 (the OCR has 19).
- PDF 179, Radon: year "(1913)". The last digit is blurred; compared with the 3 and the 8 of "1438", it reads as 3 (the OCR has 1918). Pages "1295—1438". "S. 1343" is blurred; I read it as 1343, which lies in that range.

## Renumbered divisions

None. Paragraphs 1.–13. are sections 1–13. Cited as "Nr. N", they are `xref text="custom"` to `hausdorff-1918-art-N`.

## Conventions to add

- **ε (Hausdorff and others):** the small two-bowl epsilon is `\varepsilon` (PDF 162, 163, 168).
- **Page ranges in citations** ("S. 404—426") are written with `<ndash/>`, as in the Bernstein entry.
- **"lim inf." with its full stop** is written `\mathop{\mathrm{lim\,inf.}}`, with the limit as a subscript (below it in displays). It is kept apart from `\liminf` so that the printed full stop stays.
- **Greek-labelled displays** "(α)", "(ϑ)" use `\tag{$\alpha$}` and are cited with `xref text="custom"` "(α)". Run-in labels "α)" in the prose are cited the same way.
- **Spaced "Definition N."** as a run-in word, where a theorem block before it would throw off the shared counter (Bohr, Hausdorff): kept as `<em>` words in the paragraph.

## Cross-references

All references to other works are outside this book and carry `<!-- XREF: outside this book (...) -->` (Carathéodory 1914 and its S. 17 ff., S. 21, Satz 13; Fréchet; Blaschke; Jung; Radon and its S. 1343; Hausdorff's *Grundzüge*). There are no references to other entries of the volume.
