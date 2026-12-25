# Notes: ch7, Chapter VII, Geometrical applications

Printed pp. 241–287, PDF 261–307, in `source/entries/ch7.ptx`. Figures in `assets/ch7-figure-*`.

## What was done

- Pass 1: read every page image (PDF 261–307) against `./scan pagetext`; manifest in `manifest.md`.
- Pass 2: prose from the OCR text checked line by line against the page images; all mathematics read from
  the page images and 300–600 dpi zooms (`zoom/`). Type size (body or small) was settled with `./scan lines`
  (small type: line boxes 9 pt high, pitch about 9.5 pt; body type: 10 pt, pitch about 10 pt).
- Figures 56–72 cropped by hand with `./scan crop` and checked by viewing each crop; widths are the crop's
  share of the 264-pt text block. Fig. 56 (two diagrams) and Fig. 59 (three diagrams) are `sidebyside`
  panels, unlettered as in the original.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan: the count on each page matches the file.

Counts: 18 articles (`section`), 4 exercise sets (22 + 14 + 9 + 16 exercises), 25 worked examples,
17 figures (20 images), 16 footnotes, 137 numbered equations.

## Renumbered divisions

None beyond the book-wide practice: the articles 97–114 are `section`s that PreTeXt numbers 7.1–7.18, and the
printed number is kept in each `Original` comment (as ch4 does). Other entries refer to them through
`XREF` comments (for example ch14's "Art. 112 (8)", whose target is `ch7-eq-112-8`).

## Conventions to add

- Small-type paragraphs that are not worked examples (remarks set in the examples' type, e.g. PDF 267, 269,
  281, 287, 290, 297, 299, 305) are plain paragraphs, with a comment saying that they are in small type.
  The other chapters do not mark small type at all; a book-wide rule would help.
- A book title printed in roman type in the text (Euclid's "Elements", PDF 261) is still a `pubtitle`.
- The book's "varies as" sign (printed like ∞, PDF 272) is written `\propto`.
- A footnote whose text contains a formula set on its own line (PDF 288, fn †) has the formula written
  inline with `\displaystyle`, since `fn` holds no `md`.

## Judgments for the reviewer

- PDF 264: "If the axes of coordinates be oblique ..." (with display (13) and Fig. 57) is taken as body type,
  outside Art. 98 Ex. 3, from its line height (10 pt) against the 9-pt lines of the example above it. The
  hyperbola paragraphs before it ("This gives the area PAN ...", "In the case of the general hyperbola ...")
  are 9-pt, and stay inside Ex. 3.
- PDF 262, 265: the abscissa in Art. 98 Ex. 1 and the chord in Ex. 4 read as α (x = α, ∫₀^α, αβ),
  not italic a: round glyph without the italic a's tail, and paired with β.
- PDF 273 (XXXII, 6), 277 (Art. 104 Ex. 2), 283 (XXXIII, 9), 284 (XXXIII, 12, 14), 295 (XXXIV, 7),
  306 (Art. 114 Ex. 1): the angles read as α, the radius or edges as italic a; the glyphs differ on zooms
  (α rounder, without the stem of a). Worth a glance on XXXIII, 9 (PDF 283), where a and α stand side by side
  in "πa³ sin α ... 2πa³ α cos α".
- PDF 306, Art. 114 (14) and the sentence after it: the limits of the innermost integral are printed in
  upright roman (a, b), distinct from the italic a, b of the outer integral; written `\mathrm{a}`, `\mathrm{b}`.
- Footnotes on the headings "EXAMPLES*." (PDF 272, 282, 294) are hung on the first words of Ex. 1 of each set;
  the footnote on "*114." (PDF 302) on the first words of the article, as ch4 does for Art. 66*.
  The later two "See the footnote on p. 252." link to `ch7-fn-6` with the printed "p. 252".
- PDF 305: the footnote mark is printed after the label "(9)*." of display (9); the footnote follows the
  display in the same paragraph.
- PDF 268–269: the paragraphs after Art. 109 Ex. ("This cannot be expressed ...", "The calculation ...")
  are kept inside the example (small type continues).
- PDF 273 (XXXII, 8) and 301 (XXXV, 1): bracketed hints set on their own line are separate paragraphs of the
  statement, as in ch4.
- PDF 272 (XXXII, 5) and 293 (Art. 111 (10)): formulas set off on the line of the words that introduce them
  ("The curve", "If we put") are displays.
- PDF 298: the staircase display before (11) is a left-aligned multi-row `md`, indented with `\qquad`.
- PDF 275 (XXXII, 21): "(Holditch.)" printed at the right of the display is kept inside it as text.
- Chapter title in title case, "Geometrical Applications", as the other chapters do with the small-capital heading.

## Faint marks and damaged type (kept at the sensible reading)

- PDF 261: a star-shaped speck after "a case." has no footnote; omitted, with a comment.
- PDF 262: a speck in the right margin after "investigations of Art. 87." is not text.
- PDF 264: labels (12) and (13) of Art. 98 have broken figures; the sequence fixes them.
- PDF 268: Art. 100 (7) "πa²" with a damaged a; (8) "b²" with a damaged 2.
- PDF 277: the last letter of "aa′/h² x(h − x) sin α" is broken; read α.
- PDF 284: the semi-angle letter of XXXIII, 14 is broken; read α (the answer has cos⁴α).
- PDF 293: the denominator e of "2πab/e {sin⁻¹e + …}" is broken.
- PDF 265: the crop of Fig. 58 keeps a sliver of the top of the label "Fig. 58.", which lies level with Q.
- PDF 301: pencil strokes in the left margin by XXXV, 7–8 are a reader's, not the book's.

## What looks wrong in the original (kept as printed)

- PDF 277, Art. 104 Ex. 2: "Hence the volume = aa/h² sin α ∫ …" — the numerator lacks the prime of a′
  that the line above has (checked at 600 dpi). Kept as "aa".
- PDF 296, Art. 112: "to determine the coefficients A₁, A₂, … Aₙ₋₁" — the polynomial (2) begins with A₀.
  Kept.
- PDF 296, Art. 112 (3): "∫ y dx, = A₀x + …" with a comma before "="; and PDF 300, "90° − 57.296°, = 32.704°."
  Both kept.
- PDF 303, Art. 114 (2): the label is followed by a full stop, though the sentence runs on ("… (2). will give").
  Kept.
- PDF 307, Art. 114 (22): the inner lower limit of the first integral is printed "−a cos θ". Kept.
- PDF 280: "The volume included between any two planes perpendicular to x therefore = πbc ∫ …" (no verb before
  the display). Kept.

## References into other entries (plain text with XREF comments, per conventions)

ch1: Fig. 4, p. 7 (PDF 261); Fig. 22, p. 43 (PDF 273). ch2: Fig. 26, p. 66 (PDF 286); Art. 45 (PDF 303);
Fig. 30, p. 96 (PDF 305). ch3: Fig. 39, p. 126 (PDF 268, 289); Art. 53, Art. 56 (PDF 284–285); Art. 55
(PDF 288). ch5: Art. 79 (2) (PDF 273); Art. 75 (PDF 285). ch6: Art. 87 (PDF 262, 285, 302, 304);
Art. 94 (PDF 263, 269); Art. 94, Ex. 5 (PDF 279); p. 211 (PDF 267, fn); Fig. 52, p. 218 and Art. 89, 3°
(PDF 299). Whole-entry references are `xref`s: Chapter (IX) → ch9 (PDF 272 fn), Chap. XIII → ch13
(PDF 288), Chapter VIII → ch8 (PDF 305).
