# Notes: reye-1918

Th. Reye, "Die Symmetrieachsen des Nullraums und seines linearen Strahlenkomplexes",
printed pages 198–200, PDF 202–204.

## What was done

- Pass 1: read the OCR (`./scan pagetext 202 204`) and the page images. Wrote `manifest.md`.
- Pass 2: transcribed the whole article into `source/entries/reye-1918.ptx`. I checked the prose
  paragraph by paragraph against 300-dpi zooms, and checked the doubtful glyphs at 600 dpi.
  Page comments are at the start of each printed page (198/PDF 202, 199/PDF 203, 200/PDF 204).
- Pass 3: `./scan validate` reports the book clean and every reference with a target.

The article runs from its heading at the top of PDF 202 to the dateline on PDF 204. The rest of
PDF 204 is blank. It has no divisions, no displays (0 on each page, 0 in the file), no figures
and no tables. There is one footnote and one unheaded italic statement, which is marked up as a
`theorem` under the reviewers' standing rule (PDF 203). The list "1. … 2. … 3." (PDF 203) is an
`ol marker="1."` inside the paragraph that introduces it. No macros were added.

## Looks wrong in the original (kept as printed)

- PDF 202, para. 1: "Symmentrieebenen" for "Symmetrieebenen", confirmed on a zoom. It is kept,
  with an `As printed` comment.

## Faint marks (kept at their sensible reading)

- PDF 202: "Symmetrieachsę," has a speck under the final e, read as "Symmetrieachse,".
- PDF 203: in "sind also paarweise" a dot sits below the baseline after "also". I read it as a
  speck, not a comma (a comma would sit on the baseline). There is a comment in the source; the
  OCR read a comma there.
- PDF 203: "Kɔmplexes" (broken o) is read as "Komplexes", and there is a speck after Γ in
  "Komplex Γ sich".

## Judgments to check

- PDF 202–204: the points A, A₁ are printed in upright sans-serif capitals. They are written
  `\mathsf{A}`, `\mathsf{A}_1`.
- PDF 202: "die unendlich ferne Gerade v" is Latin italic v (rounded, with a looped top
  right). The correlation "ν" (PDF 202, 203) is Greek nu (pointed bottom, serif at upper left).
  I compared the two on 600-dpi zooms.
- PDF 204: the angle "Neigungswinkel ϱ" is the open-tailed rho, written `\varrho` (the same
  reading conventions.md gives for Hausdorff in the same typeface).
- PDF 203: the angle "2φ", "Winkel φ" is the looped form, written `\varphi`.
- PDF 204: "r · tang ϱ" is written `r \cdot \operatorname{tang} \varrho`.
- PDF 203: the theorem is unnumbered in print; PreTeXt will print a "Theorem" heading.
- The byline "Von Th. Reye in Straßburg i. E." is kept in a comment; the `author` holds "Th. Reye".
- The dateline "Straßburg, den 22. März 1918." (letterspaced "Straßburg") is a plain closing `p`.
- Footnote: "Geometrie der Lage" is a `pubtitle`. The place cited is outside this book, so it
  has an XREF comment.

## Conventions to add

- Points printed in upright sans-serif capitals (Reye's A, A₁): `\mathsf{A}`.
- The upright Γ of a line complex: `\Gamma`.

## Renumbered divisions

None.

## Unreadable

Nothing.
