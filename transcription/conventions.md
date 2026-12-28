# Transcription conventions

Book-wide rules for *An Elementary Course of Infinitesimal Calculus* (Lamb, 1902).
Each rule gives a reference page (printed / PDF).

## Divisions and numbering

- **The appendix.** The printed heading "APPENDIX." over "NUMERICAL TABLES." becomes an
  `appendix` whose `title` is "Numerical Tables"; PreTeXt supplies the word "Appendix" and
  its own letter. The generated letter is an accepted numbering difference, and an XML
  comment records the printed heading. (p. 616 / PDF 636)
- **Lettered tables.** A printed table headed by a letter ("A.", "B. 1.") is a `table`
  whose `title` begins with the printed letter exactly as printed, e.g.
  `<title>B. 1. Table of Square-Roots …</title>`, preceded by `<!-- Original: Table B. 1 -->`.
  The "Table N" label PreTeXt adds is an accepted numbering difference. Do not drop the
  printed letter, and do not replace `table` with a bare `tabular` to avoid the label.
  (pp. 616–618 / PDF 636–638)

## References

- **References into other entries.** A printed reference to an article, equation,
  figure or page of another entry ("Art. 11", "Art. 29, 2°", "Fig. 7, p. 14") stays as
  printed plain text, followed with no space by `<!-- XREF: … -->` naming the target and
  its entry, so it can be linked once that entry is merged. Do not write an `xref` to an
  id in another entry: entries are transcribed in parallel and the target may not exist.
  References within the entry are `xref`s. (p. 66 / PDF 86)

## Displays

- **Punctuation after an equation number.** A comma or semicolon printed after the
  number of a row that is not the last row of a display ("D(u + v) = Du + Dv ……(19),")
  goes at the end of that `mrow`, inside the mathematics. Punctuation after the last row
  goes at the end of that row too, inside the mathematics, as in every chapter. (p. 78 / PDF 98)

## Tables

- **Decimal points.** Raised (centred) decimal points are written as ordinary full stops
  (`·707` → `.707`). (p. 616 / PDF 636)
- **Bold row labels.** A table's row labels, printed bold, are marked with
  `tabular/@row-headers="yes"` when they form the first column. PreTeXt has no markup for
  a header column anywhere else (such as the right-hand angle column of a two-way table
  read upwards), so such a column stays as plain cells, with an XML comment that explains
  how the table reads. Do not imitate the boldface with `alert`. (p. 617 / PDF 637, Table D)

## Corrected misprints

- An apparent misprint is corrected in the text, with a footnote at the spot (`xml:id="…-corrected-k"`,
  shown as "corrected") that gives what the original prints (the library's transcription policy). This is
  done only where the page is clear, only one correction works, the surrounding text or mathematics forces
  it and nothing else has to change, and only when a second reviewer who is not shown the correction
  arrives at it too.
- Everything else stays as printed, with a comment: unusual or inconsistent notation, old spelling, slips
  of punctuation, and anything that may be an error of the author's mathematics rather than of the printing.
