# Notes: appendix (Appendix. Numerical tables), printed pp. 616-618, PDF 636-638

## What was done
- Read the OCR (`./scan pagetext 636 638`) and all six close-ups; zoomed the three places
  the close-ups cut off: the last row of table B.1 ("10 | 3·162", PDF 636), the foot row
  of table D (PDF 637) and the line under table F (PDF 638).
- Every number was read from the close-ups; the OCR was only a starting point (it loses
  or mangles most decimal points, reads 238 as "288", 139/137/135/132 as "189/187/185/182",
  333 as "833", 1·131 as "1°181", 247/223 as "947/993", 2·272/2·282 as "2-972/2-982",
  ·833 as "-8383"; all corrected from the image, which is clear).
- Spot-checked every table against computed values (squares; √1·4, √2·6, √7·7; 1/5·7,
  1/7·9; sin/cosec/tan at 4·5°; e^1·5, e^-1·3, cosh 2·3, sinh 1·9, tanh 1·6, tanh 1·7;
  ln 2·3, ln 3·1, ln 3·3, ln 9·7): all agree with the rounding. Nothing looks wrong in
  the original.
- Written `source/entries/appendix.ptx`; manifest in `manifest.md`.
- `./scan validate`: clean, every reference has its target. No HTML/PDF build (not this
  job's).

## Judgments for the reviewer
1. **Title** (PDF 636). The page prints "APPENDIX." above "NUMERICAL TABLES.". The title
   is "Numerical Tables" (capitals as ordinary case), since PreTeXt prints the word
   "Appendix" (with a letter) itself; "Appendix. Numerical tables" would print the word
   twice. The `xml:id` and root element are unchanged.
2. **Decimal points.** The book prints a raised (centred) point (·316, 1·000). Written
   as an ordinary full stop (.316, 1.000), under the standing rule "clarity over exact
   typography". Leading zeros are not added (".316" as printed "·316"). This needs to be
   one choice for the whole book: see "Conventions to add".
3. **Tables as `table` blocks.** Each lettered table is a `table` whose title is the
   printed heading with its letter ("A. Table of Squares ...", "B. 1. Table of ...").
   PreTeXt also numbers them (expected Table A.1 to A.7), so the caption shows both. The
   final period of each heading is dropped (PreTeXt supplies it).
4. **Table D** (PDF 637) is printed to be read both ways: headings at the top
   (θ/½π, sin θ, cosec θ, tan θ, cot θ, sec θ, cos θ, blank) and at the foot (blank,
   cos θ, sec θ, cot θ, tan θ, cosec θ, sin θ, θ/½π), with a last column of complementary
   arguments (1·00, ·95, ... ·50). Kept as two header rows, the foot one as the last row.
   "cosec" is `\operatorname{cosec}`.
5. **Line under table F** (PDF 638), "log 10 = 2·303, log 10² = 4·605, log 10³ = 6·908.",
   is printed inside the table's frame between two rules; it is the last row of the
   tabular, one cell spanning all eleven columns.
6. **Rules.** Ruling is approximate: rule above and below each table, below the heading
   row, vertical rules between columns. The print's short rule segments in the heading
   rows are not reproduced (typography).
7. Row label "1" of table B.1 (PDF 636) is worn and looks like "I"; it is 1.
8. Bold type of row labels and column headings, and the bold "10" in the line under
   table F, are left to PreTeXt's header styling (typography).

## Renumbered divisions
Not divisions but blocks the text cites by letter ("Table E", "Tables A, B, C"; survey):

| printed label | PreTeXt number (expected) | xml:id |
|---|---|---|
| Table A | Table A.1 | appendix-table-A |
| Table B (1) | Table A.2 | appendix-table-B1 |
| Table B (2) | Table A.3 | appendix-table-B2 |
| Table C | Table A.4 | appendix-table-C |
| Table D | Table A.5 | appendix-table-D |
| Table E | Table A.6 | appendix-table-E |
| Table F | Table A.7 | appendix-table-F |

A reference to "Table B" as a whole has no single target; point it at appendix-table-B1
(the first of the two). References from other entries should use
`<xref ref="appendix-table-E" text="custom">Table E</xref>` to keep the printed words.

## Conventions to add
- Decimal point: the printed raised point is written as an ordinary full stop, in text
  and in mathematics, with no leading zero added (·5773 → .5773).
- Lettered appendix tables: cited as `xref` to `appendix-table-X` with custom text.
- cosec: `\operatorname{cosec}`.

## Unreadable
Nothing.
