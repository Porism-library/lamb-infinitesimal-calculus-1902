# Notes: Chapter V, Integration (ch5)

## What was done

- Pass 1: read every page image of PDF 185–227 together with the OCR text (`./scan pagetext`);
  wrote `manifest.md`.
- Pass 2: transcribed the whole chapter into `source/entries/ch5.ptx`, page by page, prose from
  the OCR checked against the image, all mathematics from zooms (300 dpi, 600 dpi where a
  subscript, exponent or sign was in doubt). Zooms are in `zoom/`.
- Pass 3: `./scan validate`: clean; every reference has its target.

Structure follows the finished chapters (ch2, ch13): each article a `section` titled with its
printed heading and `<!-- Original: Art. N -->`; "*Ex.* N." an `example`; each "EXAMPLES. N" set an
`exercises` titled "Examples. N" (roman numeral); sub-cases 1°, 2° as paragraphs starting
`1<degree/>.`; every display an `md`; numbered rows `number="yes"` with the printed number in an
`Original` comment; page comments `<!-- page N (PDF M) -->` where each printed page begins.

## Counts

15 articles (71–85), 8 exercise sets (XX–XXVII, 149 exercises), 29 worked examples,
13 footnotes, no figures, no tables.

## References into other entries (plain text + XREF comment)

Art. 56 (ch3); Art. 31, 36, 37, 38 2°, 39 (and 1°, 2°), 41, 44 (ch2); Art. 20, 23 (ch1);
Art. 95 (ch6). References inside the chapter are `xref`s, including "p. 173"
(→ `ch5-p-173-rule`) and "the footnote on p. 173" (→ `ch5-fn-173`), and the standard forms
"Art. 72 (I)", "(N), (O)", "(P), (Q)" (→ `ch5-eq-72-*`).

## Renumbered divisions

None.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 192 (p. 172), Art. 74: no equation (6); the numbers run (5), (7), and the text later
  cites "the last form in (7)". The display is `number="yes"`, so PreTeXt numbers it in sequence.
- PDF 211 (p. 191), Art. 81, 3°: the last line of the working prints "sin^{m+1} cos^{n−1} θ"
  without θ after sin^{m+1} (zoom `p211-miss.png`).
- PDF 195 (p. 175), Examples XXI 7: the integral has no dx.
- PDF 205 (p. 185), Examples XXIII 4: no full stop at the end.

## Damaged or faint marks, kept at their sensible reading (comment in the source)

- PDF 188, (J): ink spot on "cosh"; letters legible.
- PDF 191, XX 5: "3 − 2x", the x broken.
- PDF 192, Art. 74: second sign of "(x + ½p)² + (q − ¼p²)" looks like ÷ (upright broken to
  two dots); read + (`p192-plus.png`).
- PDF 196, XXI 10: worn exponent of (x + 4)², read 2 (`p196-ex10c.png`).
- PDF 199, XXII 4: full stop printed low.
- PDF 202, Art. 76: tiny exponent of (1 + a²t²) in the middle line before (13), read ½
  (`p202-exp3.png`); the working requires ½.
- PDF 206, XXIII 11: worn exponent of tan³x.
- PDF 210, Art. 80 (14): θ of dθ broken.
- PDF 220, XXV 2: very small exponents, read 5/3, 3/2, 1/6 (`p220-ex2*.png`); they agree with the
  partial fractions.
- PDF 222, XXV 31: minus in (x − 1)² damaged (looks like ÷); XXV 34: minus printed as two
  short dashes.
- PDF 225, Art. 85 Ex. 4: "resu.t" (broken l), transcribed "result".

## Judgments a reviewer should check

1. PDF 223 (p. 203), Art. 85 (4): the mark between the arguments of
   F((t² − a)/b ? t) is a small low dot; written as a comma (F(x, X) has two arguments),
   with a comment (`p223-comma3.png`). If it is meant as a product dot the formula changes.
2. PDF 224–225 (pp. 204–205), Art. 85 (9)–(12), (14)–(17) and "where α, β are real": the
   letter is read as Greek α (round, no hook), not italic a, which the same lines use for the
   coefficient ("If a be negative"); zooms `p224-alpha.png`, `p224-a2.png`, `p225-a.png`.
3. PDF 208–209, 213: e^{αx}, 1/α in Art. 79 3°, Art. 80 1°, Examples XXIV 25 read as α
   (same round glyph as in "αP − βQ").
4. PDF 188–189, Art. 72: the two-column table of standard forms is one `md`, with
   `\tag{A}` … `\tag{Q}` on the rows that carry the letters; the bracketed conditions
   "[except for n = −1]", "[x² < a²]", "[x² > a²]" are rows of their own as printed.
   The footnote marks (after (H) on p. 168; after (N) and (O) on p. 169, one footnote
   for both marks) cannot sit inside mathematics: the two `fn`s follow the display,
   with comments saying where the marks are.
5. Footnote marks printed after an equation number ((7) on p. 172, (3) on p. 180, (2) on
   p. 187, the display on p. 181): the `fn` follows the `md`. The footnote of p. 181 and that
   of p. 187 contain a displayed formula, set inline (an `fn` holds no `md`).
6. PDF 198 (p. 198): the footnote mark stands before the first word ("*It only remains…");
   the `fn` is placed at the start of the paragraph.
7. PDF 196 (p. 176): Art. 75's title is the formula; written `Form <m>\dfrac{ax + b}{\sqrt{Ax^2 + Bx + C}}</m>`
   (the radical is printed with a vinculum, no parentheses).
8. PDF 223, Art. 85 Ex. 1: radical printed short over x in "√x + 1"; read as covering x only,
   which the working confirms.
9. PDF 214: one paragraph ("The student will find, however, …") is in small type; not marked,
   as in the other chapters (comment in the source).
10. Lines that the page sets as one display with "or" or "and" at the left (Art. 75 (5)) keep
    the word as `\text{or}` in the row.

## Conventions to add

- Hand-tagged letters of a table of standard forms: `\tag{A}` etc., with `xml:id`s
  `ch5-eq-72-A`…, cited as `<xref text="custom">(<m>I</m>)</xref>`.
- `\lesseqgtr` for the three-tier sign "< over = over >".
