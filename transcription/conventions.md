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

## Tables

- **Decimal points.** Raised (centred) decimal points are written as ordinary full stops
  (`·707` → `.707`). (p. 616 / PDF 636)
- **Bold row labels.** A table's row labels, printed bold, are marked with
  `tabular/@row-headers="yes"` when they form the first column. PreTeXt has no markup for
  a header column anywhere else (such as the right-hand angle column of a two-way table
  read upwards), so such a column stays as plain cells, with an XML comment that explains
  how the table reads. Do not imitate the boldface with `alert`. (p. 617 / PDF 637, Table D)
