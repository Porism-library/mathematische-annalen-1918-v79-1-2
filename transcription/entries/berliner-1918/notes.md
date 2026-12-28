# Notes: berliner-1918

H. Berliner, *Über zwei neue projektive natürliche Geometrien*, printed pp. 13–39, PDF 17–43.
File: `source/entries/berliner-1918.ptx`. `./scan validate`: clean, every reference has a target.

## What was done

- Pass 1: read the OCR of PDF 17–43 and every page image; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against 300-dpi zooms; all mathematics from zooms
  (600 dpi where it was dense). Page comments `<!-- page N (PDF M) -->` at each page start.
  Eight sections (§ 1–§ 8), equations (1)–(68) with `number="yes"`, primed labels by hand.
  Five footnotes. No figures, tables or bibliography. No macros added to `main.ptx`.
- Pass 3: `./scan validate` clean. Displays counted against the page images: 72 `md`
  (61 with one numbered row, 7 with two, 7 hand-tagged primed, 4 unnumbered), matching the
  scan's 68 numbered + 7 primed + 4 unnumbered displays.
- The OCR's line list misses the foot of some pages: (10) on PDF 22 appears only in the image.

## Renumbered divisions

None. § 1–§ 8 become sections 1–8.

## Conventions to add

- **Old not-equal sign** (= with a vertical stroke, PDF 29, 30, 32, 33, 34): `\neq`.
- **Small 0 set over ∞** ("0 or ∞", PDF 43): `\overset{0}{\infty}`.
- **Angle sign ∢** (PDF 20, 21, 24): `\sphericalangle`.
- **tg, arctg**: `\operatorname{tg}`, `\operatorname{arctg}`.
- **Capital chi Χ** (PDF 37): `\mathrm{X}`.
- **Displays set side by side on one line** with two labels ((3)/(3′), (4)/(4′), (5)/(6),
  (37)/(38)): split into separate displays, since one row takes one label.
- **Shared brace with "(λ = 1, 2, 3)"** to the right of two or three numbered lines: brace
  dropped, the parenthesis put at the end of the last line.
- **Two-column dual statements** (PDF 36): `sidebyside` of two `p`, with the lines that
  span both columns as ordinary paragraphs.

## In the original, kept as printed (each confirmed on a zoom)

- PDF 18: "ans (1) oder (2)" for "aus".
- PDF 23: "f₁(t) : f₂(t) : f(t)", third f without a subscript.
- PDF 25: "χ(t). die überall …", a full stop where a comma is expected.
- PDF 26: "Punkt der Kure" for "Kurve"; footnote *): "ϱ x̄ = k_λ x_λ", x̄ without a subscript
  (PDF 28 prints x̄_λ for the same transformation).
- PDF 28: "Fußnote auf S. 10" twice. The footnote meant is on printed p. 22 (PDF 26).
  Kept as printed, as the text of an `xref` to `berliner-1918-fn-gestalt`.
- PDF 29: in (28), first line, the exponent's denominator is "φ(t) − z" without a subscript.
- PDF 29: "π₁ = π₃ = π₃ = π ≦ 0" in the first chain (the second chain reads π₁ = π₂ = π₃).
  See the questions below.
- PDF 30: "dω/dτ = χ(t)" (not χ(τ)).
- PDF 31: (29) has π_{λ+1} + π_λ in both members; the first bracket of the parity criterion is
  [σ + r_{λ+1} − r_{λ+2}] and the second [ϱ + …], as printed.
- PDF 32: (31), d^ν τ̄ / d s̄ without the exponent ν in the denominator; "in gerader nᵗᵉʳ
  Ordnung"; "nach (86)": the article has no (86), probably (32) is meant. Kept as plain text.
- PDF 39: "φ(t) ≡ φ(t)" (no bar on either side); "ψ̄(t) ≡ ψ(t) + m" (ends in m at the line end).
- PDF 40: in (62) the exponent of e is i(α_{0,λ} + κ_λ), not divided by k + 1 as in (41).
- PDF 36: in (49) the left side is "ν y_λ", the same letter as (48) (line coordinates
  might be expected to have another letter); kept.

## Faint marks read at their sensible reading (comment in the source)

- PDF 20: the bar over P′P″ in the first line of (8) is faint; read as the overline of (7).
- PDF 21: "im Systeme von P′P′" at the line end, second prime of P″ lost; read P′P″.
- PDF 22: the mark after (9) is a blurred dot; read as a comma before (10).
- PDF 23: (12), second line: subscript of the second z broken, upper limit 3 faint.
- PDF 27: a speck over the z_λ of (23).
- PDF 29: "óder", speck over the o.
- PDF 30: "genommen" with a broken m.
- PDF 33: "besitzt" with a broken t.
- PDF 34: the absolute-value bars of (41) are faint; read as in (40).
- PDF 41: (67), second line: the subscript of z_{ν+2} is broken.
- PDF 42: (14′), second line, lower limit of the second product faint; read λ = 1.

## Judgments for the reviewer

1. **Product index n or κ.** In (7), (8) (PDF 20), (13), (14), (18) (PDF 24), (19) (PDF 25),
   (51) (PDF 37), (54) (PDF 38), (13′), (14′) (PDF 42), the index of ∏(z_{•+1} − z_{•+2})
   has the two arches of italic n at 600 dpi. In (45) (PDF 35) the same product clearly has
   the x-shaped κ (the curvature letter of PDF 25). Each kept as seen: n there, κ in (45).
2. **PDF 29, "π₁ = π₃ = π₃"**: the two subscripts after π₁ look alike at 600 dpi, both 3.
   The parallel chain at t = ∞ reads π₁ = π₂ = π₃. Kept as seen; please check the scan.
3. **PDF 37, (51)**: the exponent of [φ′(t)] in the second line is blurred, and 2 and 3 look
   alike in this type. Read 2 (as in the analogous squares elsewhere).
4. **PDF 38, (57) first line**: the exponents are read −ψ̄(t)/φ̄′(t), with bars over ψ and φ′.
   The bars are faint (visible over the first exponent), and they change the mathematics.
   (58) on PDF 39 prints ψ̄, φ̄′ in the corresponding place.
5. **PDF 35**: in "μ y_λ = x_λ · e^{s/(τ − z_λ)}" no bar of its own is visible over the τ of
   the denominator (only the fraction bar). Read τ.
6. **δ (PDF 34, 40, 41)**: the axis coordinates have a loop with a tail to the right, like
   ϑ. Read as δ, the partner of d (pole), as the text names them "Achse (δ_λ)".
7. **ϱ**: written `\varrho` (book convention for Hausdorff's open-tailed rho); the glyph is
   the same here.
8. **PDF 34–35, "folgende Sätze"**: the statements are run into the prose in roman type with
   no heading or italic. Kept as paragraphs, not `theorem` blocks.
9. **PDF 21**: the book title "Involutionssysteme in der Ebene des Dreiecks" is in quotes in
   the original; marked `<q><pubtitle>…</pubtitle></q>`, with an `XREF: outside this book`
   comment.
10. **PDF 22 (8)**: the long denominator, broken over two lines on the page, is a `gathered`
    block inside one fraction.
11. References "§ N" are `xref`s to the sections; "§ 2 (Ende)" (PDF 25) has a comment naming
    the place. "§§ 4 und 5", "§§ 6 und 7" (PDF 43) are custom-text `xref`s.
