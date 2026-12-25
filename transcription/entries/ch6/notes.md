# Notes: ch6, Chapter VI, Definite Integrals

Printed pp. 208–240 (PDF 228–260), in `source/entries/ch6.ptx`. `./scan validate` is clean
for the whole book, and every reference has its target. I did not build HTML or PDF.

## What was done

- Pass 1: read each page image beside the OCR (`./scan pagetext`). The manifest is in
  `manifest.md`.
- Pass 2: took the prose from the OCR and checked it against the page images. Read every
  formula from the page image, zooming at 300–600 dpi wherever it was dense: exponents,
  limits, fractions, relation signs, and every a/α that could be either.
  The OCR of the exercise pages (PDF 247–249, 255–259) is garbage for the mathematics, so
  those pages were transcribed wholly from zooms.
- Articles 86–96 are `section`s and Examples XXVIII–XXXI are `exercises`, following ch4.
  Worked examples ("Ex. 1.") are `example`s. An example keeps its working and figure inside it
  (Art. 88 Exx. 1, 2).
- Ten figures (46–55) were cropped with `./scan crop` and each crop was checked on a zoom.
  Each has an empty caption (the book prints only "Fig. N.") and a description. In the text,
  references read "Fig. N" as `xref text="custom"`.
- I counted the displays on every page against the file, and the counts agree.

## References into other entries (XREF comments)

- ch1: Art. 24 (PDF 231), Art. 29 (236), Art. 6 (243), Art. 21 (246).
- ch3: Art. 56 (242).
- ch5: Art. 71 (241), Art. 79 (246), Art. 77, 4° (246), Arts. 76, 78 (247), Art. 78 (247),
  Arts. 80, 81 (249), Art. 81 (2), (6), (10), (11) (249–251).
- "Chap. VII" (PDF 230; printed "Chap. vii." in small capitals) is an `xref` to `ch7`.
- References inside the chapter ("Art. 92", "Art 89, 2°", "(5)", "Ex. 5") are `xref`s. The
  sub-cases 1°–4° of Arts. 89, 93, 95 are paragraphs with ids, so that "Art. 89, 2°"
  (PDF 240, 241) and "Art. 89, 3°" (PDF 240) link to them.

## Looks wrong in the original (kept as printed, each confirmed on a 400–600 dpi zoom)

- PDF 235, Art. 88 Ex. 1: the list of values reads "y₁ = a, y₂ = a + h, y₂ = a + 2h", with y₂
  where y₃ is meant. Both subscripts are the same glyph.
- PDF 235, Art. 88 Ex. 2: the first row of Σ ends "+ {a + (n − 1) h}²", without the factor h
  that the other terms have.
- PDF 237, Art. 89 (1): "∫ₐᵇ φ(x) = −∫ₐᵇ φ(x) dx". There is no dx on the left (the left
  integral has the limits b, a).
- PDF 252, Art. 95 Ex. 4: "∫₀¹ x²(1 − x²)^{3/2} = …", with no dx.

## Judgments for the reviewer

1. **a or α, PDF 246 (Art. 94 Exx. 2 and 4) — please check.** In Ex. 2 the numerators
   ("α sin βx + β cos βx") and the text ("If α be positive") show the open Greek α. The
   denominators "α² + β²" look more like the italic a with its top hook. The exponent
   "e^{−αx}" is too small to settle. Ex. 4 is mixed in the same way: the "α sin²θ" of the
   denominator looks like a, while "√(αβ)" and "α/β" look like α. The letter must be the
   same throughout each example, and it is paired with β, so I wrote α everywhere in both.
   Comments in the source mark the place.
2. a or α elsewhere, settled by shape: Art. 88 Ex. 4 and Examples XXVIII 2 and XXIX 17 use α
   with β (the limits of integration). Art. 93 Ex. 1 (PDF 244) uses a: "e^{−ax}", and
   "1/a" in the text, which I checked at 600 dpi.
3. ≯ and ≮ (PDF 232–233): Art. 87 (3) Σ′ ≯ Σ, (4) Σ″ ≮ Σ, (5) ≯, and in the text
   S″ ≮ S′. Each was read on a zoom. (6) is < … <.
4. Broken marks supplied (PDF 255):
   - Art. 96 Ex. 3, "whilst ∫₀^π sin²θ cos³θ dθ = 0": the integral sign is broken. Only
     its foot with the 0, and the π, print. I supplied the sign.
   - Examples XXX, 1 (3): the lower limit of the second integral is only a speck. I read it
     as 0, like its neighbours.
   Both are marked with comments in the source.
5. Faint marks that do not change the sense: a speck on the "e" of "unfortunate" (footnote,
   PDF 229); a faint "n" in "finite" (XXX, 21, PDF 257); a reader's pencil curve under
   "½h" in Art. 88 Ex. 4 (PDF 236), which I did not transcribe.
6. Small type: the second paragraph of Art. 86 (PDF 228–229) and the "After a little
   practice …" paragraph of Art. 95 (PDF 251) are set in small type. They are ordinary
   paragraphs, each with a comment.
7. Footnotes on a display or a label:
   - On PDF 225 the mark * follows the display "∫ₐᵇ φ(x) dx*.", so the `fn` comes right
     after that display. Its own two integrals are set inline with `\displaystyle`, because
     an `fn` holds no `md`.
   - The * of exercise "*13." (PDF 256) is the mark of the footnote "The Examples which
     follow are of a more difficult character …". The note hangs on the first words of the
     exercise.
8. "Ex. N." at the head of an example whose content is only a display (Art. 93 Exx. 1–3,
   Art. 94 Ex. 1, Art. 95 Exx. 1, 3, 4, Art. 96 Ex. 3): the `example` begins directly with
   the display.
9. The integral sign printed small inside text-size displays, in Art. 92 (6) and Art. 94
   Ex. 5, is written `\textstyle\int`.
10. Examples XXX 13.8 and 14.8 (PDF 259): printed with raised points "13·8", "14·8". I
    wrote full stops, by the conventions file's rule for decimal points.
11. Examples XXVIII 4 "(Wallis' method.)" is inside the display as `\text`, where the
    page sets it. In XXX 17 "(Wallis.)" stands at the end of the prose line, as printed.

## Renumbered divisions

None beyond the book's standing practice: articles 86–96 are sections, which PreTeXt numbers
6.1–6.11. The printed number is in each `Original` comment.

## Conventions to add

- A radical written with the printed parentheses, `\sqrt{(1 - x)}`, `\sqrt{\{x(1 - x)\}}`,
  `\sqrt{\left(\frac{x}{1-x}\right)}`. A short radical over one symbol is `\sqrt{\epsilon}`,
  `\sqrt{3}`.
- The "not greater" and "not less" signs are `\ngtr` and `\nless`.
- Lettered or numbered sub-lists inside one exercise ("(1) … (2) …", XXX 1) are rows of a
  single `md`, each beginning with `\text{(1)} \quad`.
- A word printed at the left of a display row ("and", "or") goes inside the row as
  `\text{and} \qquad \amp`.
- Small-type paragraphs are ordinary paragraphs, with a comment saying so.
