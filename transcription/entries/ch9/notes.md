# Notes: Chapter IX, Special Curves (ch9)

Printed pp. 332–393, PDF 352–413. File `source/entries/ch9.ptx`; figures
`assets/ch9-figure-74` … `-113` (.pdf, .svg). Manifest: `manifest.md` beside this file.

## What was done

- Pass 1: read every page image of PDF 352–413 with `./scan pagetext` beside it; wrote
  the manifest (divisions, numbering, figures).
- Pass 2: transcribed article by article. Prose from the OCR, checked against the page
  image; every formula from the page image, zoomed (300–800 dpi) wherever it was dense or
  a sign or fraction was small. All 40 figures (74–113) cropped by hand with
  `./scan crop`, each with an empty caption (the book prints only "Fig. N.") and a
  description written from the picture.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts in the file: 21 divisions (17 articles as `section`, 4 `exercises`), 277 `md`,
  168 numbered rows, 40 figures, 6 footnotes, 99 exercises, 34 examples, and 62 page
  comments (pp. 332–393).
- No macros were added to `main.ptx`.

## Looks wrong in the original (kept, or read sensibly with a comment)

- PDF 357, Art. 133 Ex. 6: "the 'cissoid." The page prints no closing quotation mark.
  `<sq>` supplies one, and a comment records this.
- PDF 377, Art. 138 Ex. 1: "Fig, 92": the page prints a comma after "Fig". It is read as
  "Fig. 92" (the xref text), with a comment.
- PDF 373, Art. 137: the first d of "additive" is a broken letter. Transcribed
  "additive", with a comment.
- PDF 393, Art. 143 Ex. 6: the i of "in" ("Substituting in (21)") is damaged. Transcribed
  "in", with a comment.
- PDF 385, Examples XLI, Ex. 21: a stray dot stands before "(a² + ab + b²)/(a + b)". It is
  not transcribed (comment in the file).

## Judgments a reviewer should check

1. **PDF 370, Art. 136: Fig. 85 shows the cases "k = ½a, k = a, k = 3/2 a".** The survey
   (from OCR) gives "2a". A 600–800 dpi zoom shows a 3 over a 2, so I wrote
   `\frac{3}{2}a`.
2. **PDF 393, (24): "r² = a² sin 2(θ − α)".** On the zoom, the last letter has no top
   hook like the italic a of a² in the same line, so I read it as α. The α of the
   preceding line also fits that reading. Please check it.
3. **PDF 383, 409, 411: the stacked relation sign is read as ≶ (`\lessgtr`):**
   "m ≶ 1", "k ≶ c" and "b² ≶ 2a²". The 600-dpi zoom on PDF 409 shows < above >.
4. **PDF 401 (Art. 146 (1)) and PDF 407 (Art. 149 (6)): the "difference" sign ~ is
   `\sim`.**
5. **Small type.** Lamb sets some paragraphs and examples in smaller type. Following ch6,
   each one is marked with an XML comment ("set in small type"). Places: PDF 370, 374,
   378, 380, 382–383, 387, 388, 390, 392, 398–402.
6. **Footnote marks printed after an equation number**: Art. 137 (12)* on PDF 373 and
   Art. 139 (3)* on PDF 380. A `fn` cannot stand inside a display, so the footnote comes
   right after the `md`, with a comment.
7. **Footnotes holding a display or two paragraphs** (PDF 355, 366) are each one run of
   text with inline math, as in ch10, with a comment.
8. **Example headings.** A heading that is a name becomes the example's `title`:
   "The 'cardioid.'", "The 'four-cusped hypocycloid.'", "The magnetic curves." A heading
   that is a statement becomes the example's first paragraph: Art. 138 Exx. 2, 3;
   Arts. 144, 145, 148 and 149 Exx. 1–3.
9. **Art. 146, "1°. Peaucellier's Linkage." and "2°. Hart's Linkage."**: these are
   italic run-in heads, made titled `paragraphs`.
10. **"(a)" to "(e)" in Art. 133 Ex. 2** are plain paragraphs that begin "(<m>a</m>)" and
    so on, as printed.
11. **Fig. 85 (PDF 369)** is printed sideways on its page. The crop keeps that
    orientation, since `./scan crop` cannot rotate. A later redrawing should turn it.
12. **Raised decimal points** in Examples XLII, Ex. 18 (PDF 395), "1·2408a" and "·4389a",
    are written with full stops, following the book's table convention.
13. **Crops** were made from the boxes read off the 150-dpi images. I checked one
    (Figs. 76–77) by zooming on its box, but I could not render the others. A reviewer
    should look at them on the contact sheet or in the build. The tightest are Fig. 76
    (top of the upper branch) and Fig. 85.
14. **Equation numbers.** Numbered rows use `number="yes"`, so the build prints 9.n
    rather than the printed (n), which restarts in each article. This is the book-wide
    practice, as in ch10.

## Cross-references

References to other entries are printed text followed by `<!-- XREF: … -->`. The
targets are:
- ch1: Arts. 14, 15
- ch2: Art. 45
- ch3: Arts. 50, 54, 55
- ch4: Art. 68
- ch7: Arts. 109, 110
- ch10: Arts. 161, 163 Ex. 1, 164, 168, and Fig. 134, p. 438

References inside this entry are xrefs, among them "p. 350 ante" (to the Proctor
footnote, `ch9-fn-350`) and "p. 361" (to Figs. 96–99).

## Renumbered divisions

None beyond the book's convention: articles are sections, numbered 9.1–9.17 by PreTeXt.

## Conventions to add

- The stacked sign ≶ is written `\lessgtr` (PDF 383, 409, 411).
- The "difference" sign ∼ (as in "ON² ∼ PN²", "r ∼ r′") is written `\sim` (PDF 401, 407).
- The case labels 1°, 2°, 3° are written `1<degree/>.` and so on, as other chapters
  already do; the validator warns against a typed °.
- A footnote whose mark is printed after an equation number goes immediately after the
  `md`, with a comment saying so.
