# Notes: Chapter VIII, Physical Applications (ch8)

## What was done

- Pass 1: read the OCR text of PDF 308–351 (`./scan pagetext`) and every page image; wrote
  `manifest.md`.
- Pass 2: transcribed the whole chapter into `source/entries/ch8.ptx`, page by page: prose from
  the OCR checked against the page image, all mathematics from zooms (300 dpi; 600 dpi where a
  letter, prime or exponent was in doubt). Zooms are in `zoom/`.
- Fig. 73 cropped by hand: `./scan crop 345 78 89 175 278 1` → `assets/ch8-figure-1.pdf/.svg`
  (checked by reading the PDF: both drawings whole, caption "Fig. 73." left out of the crop).
- Pass 3: `./scan validate`: clean; every reference has its target.

Structure follows ch5's notes (the finished chapters' conventions): each article a `section`
titled with its printed heading and `<!-- Original: Art. N -->`; "*Ex.* N." an `example`; each
"EXAMPLES. N" set an `exercises` titled "Examples. N"; every display an `md`; numbered rows
`number="yes"` with the printed number in an `Original` comment; page comments
`<!-- page N (PDF M) -->` where each printed page begins.

## Counts

18 articles (115–132), 4 exercise sets (XXXVI 1–7, XXXVII 1–13, XXXVIII 1–18, XXXIX 1–19:
57 exercises), 57 worked examples (three of them unnumbered "Ex.": Arts. 117, 124, 130),
4 theorems (Art. 123 1°, 2°; Art. 129 1°, 2°), 7 footnotes, 1 figure, no tables.
Displays were counted page by page against the page images.

## References into other entries (plain text + XREF comment)

All to ch7: Art. 113; Art. 111 (and Ex. 1, Ex. 2); Art. 104 (and Ex. 2); Art. 106, Ex. 1 and
Ex. 2; Art. 107; Art. 101; Art. 98; Art. 105, Ex. 3; Art. 114, Ex. 1. References inside the
chapter (articles, examples, equations) are `xref`s; "Art. 115, Ex. 1", "Art. 121, (1)" and the
like use `text="custom"` with the printed words.

## Renumbered divisions

None.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 347 (p. 327), Art. 131 (7): the left-hand sides are printed x̄², ȳ² (mean squares) without
  primes, though they refer to the ellipse (zoom `p347-e.png`).
- PDF 347 (p. 327), Art. 132 (3): the ellipsoid is printed x²/a′² + y²/b′² + z²/c′² = 1, the
  numerators without primes (compare Art. 131 (3), which has x′², y′²) (zoom `p347-d.png`).
- PDF 346 (p. 326), Art. 131 Ex. 1: the display begins with "=" (no left-hand side), as printed.
- PDF 345 (p. 325), Art. 131 (3) and (4): a comma (resp. semicolon) is printed before the dot
  leader and another comma after the equation number; one mark kept (comment in the source).
- PDF 310 (p. 290): "(as it appears to be, approximately,)" with the comma inside the bracket.

## Damaged or faint marks, kept at their sensible reading (comment in the source)

- PDF 311, XXXVI 5: a speck before "A disk"; not transcribed.
- PDF 317, Art. 119 (4): a speck under the sign of p = kx; read "=" (zoom `p317-c.png`).
- PDF 324, Art. 121 (9): an ink blot on the C of ¼C; letter legible.
- PDF 336, Art. 127: a speck after "following"; PDF 350, XXXIX 12: a speck after "distance,".
- PDF 337, Art. 127 (2): exponent of ⅔r² worn; read 2.
- PDF 347, Art. 131 Ex. 3: the bar over the second y² is broken to a short mark over the y; read
  as the mean-square bar (zoom `p347-c.png`).

## Judgments a reviewer should check

1. **Greek α against italic a.** The angle letter is read as α wherever the text defines an
   angle 2α (Art. 117 (2) and the semicircle line, PDF 313; Art. 118 Ex. 5 (11), PDF 315; Art. 120
   Ex. 1 limits α, β, Ex. 2 and Ex. 4, PDF 321–323; Art. 121 Exs. 6, 7, PDF 325–326; Art. 124 Ex.,
   PDF 330; XXXVII 6, XXXVIII 3, XXXIX 7, 8). The glyph is round with a tail, against the
   straight-backed italic a of the radius on the same lines. Two places are small and worth a
   look: PDF 325 (p. 305), Art. 121 Ex. 6, "½(r + r cos α), = r cos² ½α" (zoom `p325-c.png`, read α
   by shape and because the next line says "α is the semi-angle"); PDF 349 (p. 329), XXXIX 8, the
   denominator of sin²α/α² (zoom `p349-d.png`, read α; the factor a² in front is italic a).
2. **Theorems without headings.** Art. 123 1°, 2° (PDF 327–328) and Art. 129 1°, 2° (PDF 341–342)
   are `theorem`s titled 1°, 2°; the argument after each is plain paragraphs (no "Proof" printed).
   The italic words *surface*, *arc*, *volume*, *area* in the Pappus statements are `em`.
3. **Where an example ends.** Examples are in small type; an example is closed where the type
   returns to the body size. Some body-text paragraphs are themselves in small type (Art. 118
   "Thus, with the same integrations…", Art. 119 "An example of this occurs…", Art. 125 two
   paragraphs, Art. 130 p. 323–324, Art. 131 "A particular case…"); they are plain paragraphs
   with a comment, not marked, as in the other chapters. Art. 127 Ex. 5 is taken to run to (10)
   on p. 318 (all in small type, continuing the same calculation).
4. **Footnotes.** p. 319 (Art. 128): the mark stands after the equation number of (1); the `fn`
   follows the `md`, and its displayed pair of formulas is set inline (an `fn` holds no `md`).
   p. 324: the mark is on the heading of Art. 131; PreTeXt allows no footnote in a title, so the
   note hangs on the first words of the article ("two dimensions"). p. 314: the dagger note after
   "we have" (Art. 126 Ex. 1) sits before the display.
5. **Braced displays.** Art. 118 (10) and Art. 119 (6) print two lines joined by a right brace with
   one number: one numbered `mrow` holding `\left.\begin{aligned}…\end{aligned}\right\}`.
6. **Displays with words.** Art. 123 Ex. 1 ("The surface is … ; and the volume is …") and Art. 130
   (6)/(7) ("or" at the left of (7)) keep the words as `\text{}` in the rows; elsewhere "whence",
   "since", "where", "we have" printed at the left of a display are set as prose before the `md`.
7. **Art. 129 (1)** is printed "x₃ = x̄ + ξ₃, …, …(1),"; the second run of dots is taken as the
   leader, so the row ends "x₃ = x̄ + ξ₃, …,".
8. **Multiplication dots.** A full stop on the line used as a product sign (a cos θ . a dθ,
   Σ(p . δA)) is `\,.\,`; the one raised dot in Art. 121 (12) ("3π/16 · sin α/α . a") is `\cdot`.
9. **Fig. 73** is a figure with an empty caption (the book prints only "Fig. 73."), width 68 %
   of the text block, described in a `description`. The survey's caption ("circle and square into
   ellipse and parallelogram") does not match the drawing: it is a circle on a ten-by-ten square
   grid and its image, an ellipse on a grid of rectangles.
10. **Hint in brackets.** XXXVII 7 prints "[Put x = a sin⁴θ, y = b cos⁴θ.]" at the right of the
    answer line; kept at the end of the paragraph with its brackets.
11. Line-end hyphens resolved by the chapter's own spelling: "co-ordinate" → "coordinate" (the
    chapter prints "coordinates" mid-line), "equi-valent" → "equivalent", "subse-quent",
    "perpen-dicular", "approxi-mated", "decom-position", "indepen-dently", "elementary". Kept as
    compounds: "mass-centre", "semi-undulation", "pressure-intensity", "volume-density",
    "surface-density", "line-density", "semi-circular" (printed hyphenated mid-line).
12. Single quotation marks of the original are `sq`; "*i.e.*" and "*vice versâ*" are italic in
    the original and `em` here; "A.D." (small capitals) is `abbr`.

## Conventions to add

- Raised decimal points in the text (·4244, ·589a) written as full stops, as the conventions
  already fix for tables.
- Mean values: `\bar{x}` for a single letter; mean squares with the bar over the whole square,
  `\overline{x^2}`, `\overline{x'^2}`, as printed (Art. 128 defines the distinction).
- Squared subscripted letters written `{p_1}^2`, `{k_x}^2` (the book sets the exponent after
  the subscript).
- The summation sign Σ (printed as a plain capital before a bracket) is `\Sigma`, not `\sum`.
