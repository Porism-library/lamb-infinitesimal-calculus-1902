# Notes: Chapter III, Applications of the Derived Function (ch3)

Printed pp. 100–143, PDF 120–163. File `source/entries/ch3.ptx`; figures `assets/ch3-figure-31` … `41`.

## What was done

- Read every page image (PDF 120–163) beside `./scan pagetext`; prose from the OCR checked against
  the image, all mathematics read from the image, with zooms (in `zoom/`) for every dense display and
  every doubtful glyph.
- Wrote the whole chapter: Arts. 47–62 as sections, Examples XIII–XVII as `exercises`, 11 figures,
  4 footnotes, 1 table, 117 numbered equations, page comments for all 44 printed pages.
- Markup follows the finished Chapter II (ch2.ptx) and `transcription/conventions.md`: articles as
  sections titled with the printed heading (no final period), `<!-- Original: Art. N -->` comments,
  `example` for each "*Ex.*", `exercises`/`exercise` for the Examples sets, `<sq>` for the book's single
  quotes, raised decimal points written as full stops, `\cdot` for product dots, punctuation after
  equation numbers inside the mathematics.
- References into other entries (ch1, ch2) are printed text plus `<!-- XREF: … -->`; references to whole
  chapters ("Chapter I.", "Chap. II.", "Chapter XIV.") are `xref`s to `ch1`, `ch2`, `ch14`; references
  inside the chapter are `xref`s (page references "Fig. 33, p. 105" and "Example 23, p. 119" are
  `xref text="custom"` to the figure / exercise on that page).
- `./scan validate`: clean; every reference has its target.

## Renumbered divisions

PreTeXt cannot keep the article numbers; each article is a section of Chapter 3.

| printed | xml:id |
|---|---|
| Art. 47 … Art. 62 | ch3-art-47 … ch3-art-62 |
| Examples XIII … XVII | ch3-examples-13 … ch3-examples-17 |

(PreTeXt numbers the sections 3.1, 3.2, … in order, with the exercises divisions among them, as in ch2.)
Equations `ch3-eq-ART-N` = "Art. ART (N)"; worked examples `ch3-art-ART-ex-N` = "Art. ART, Ex. N";
exercises `ch3-examples-R-N`. Other entries already point here with XREF comments: Art. 48, 49, 50, 51,
53, 53 (9), 54, 55, 55 Ex. 2, 56, 56 (8), 56 (9), 56 Ex. 2, 59, 60, 62, 62 1°, 62 (10) — all exist with
these ids. Note: ch10 cites "Art. 55, Ex. 2" for a maximum/minimum distance being normal: that is
`ch3-art-55-ex-2`.

## Judgments for the reviewer

- **Theorem blocks (PDF 123, 149).** The statements opening Art. 48 ("If φ(x) vanish for x = a and
  x = b, …") and Art. 56 ("If a function φ(x) be continuous, …") are set as plain roman paragraphs
  but are theorem statements followed by their proofs; per the standing rule they are `theorem`
  blocks (`ch3-thm-48`, `ch3-thm-56`). PreTeXt adds a "Theorem 3.x" heading. The arguments after
  them are plain paragraphs (no "Proof" printed). Each statement keeps its one italic word
  "*between*" as `em`.
- **Rolle's Theorem (PDF 125)** is named in running text, not set as a statement: left as prose.
- **Small type.** Several passages are in smaller type (e.g. PDF 122 "The geometrical meaning…",
  123 "The geometrical statement…", most worked examples, 144 "For example, in Dynamics…", 151
  "For instance…", 158 "The equation (10) shews…", 159 "This gives…" and "Thus, in determining…").
  Not marked, as in ch2.
- **PDF 125, Art. 49 Ex. 1.** "Now, for x = −∞, ½, 3, +∞, the signs of φ(x) are −, +, −, +,
  respectively": the page sets the x-values as a display and the signs on the next line, tabbed under
  them, after the words "the signs of φ(x) are". Transcribed as two displays with the words between.
- **Two-line displays with one number.** Art. 53 (7) (two rows joined by a right brace, PDF 142) is one
  numbered `mrow` with `\left.\begin{aligned}…\end{aligned}\right\}`. Art. 59 (5), (6) (PDF 156), each
  one identity run onto a second line, are one numbered `mrow` each with `aligned`.
- **Art. 53 (3)–(6) (PDF 142)** are one `md`, aligned at the first "=", with the unnumbered row
  "tangent = TP = MP cosec ψ" before (5).
- **Footnotes on equation numbers (PDF 146, 157).** The marks are printed after "(2)*" and "(6)*";
  the `fn` follows the display. Their displayed formulas are set inline, since an `fn` holds no display.
- **Equation numbers repeated (PDF 157).** Art. 60 prints (6) and (7) twice (Qδy (6), Q₀ (7), then
  δu = Pδx + Q'δy (6)*, δx = αδt … (7)); then (8)… The text's "the form which (6) assumes" means
  the second (6) and links to it (`ch3-eq-60-6b`, custom text "(6)"). Kept as printed in the comments.
- **Exercise answers** in square brackets are kept in the statement paragraph, as in ch2/ch11.
- **Examples XV introduction** ("[The following results may be assumed: (1) … (6) … .]") is an
  `introduction` with an `ol marker="(1)"`; the brackets are kept, the closing one in item (6).
- **"à fortiori" (PDF 155):** the page sets the accented à upright and "fortiori" italic; transcribed
  `à <em>fortiori</em>`.
- **"Example 23, p. 119" (PDF 163)** is Examples XIV 23 on p. 119 (PDF 139): xref `ch3-examples-14-23`.
  "Examples 14 and 16, above" are Examples XVII 14, 16.
- **Figure widths**: 31 80 %, 32 90 %, 33 85 %, 34 80 %, 35 80 %, 36 75 %, 37 55 %, 38 50 %,
  39 50 %, 40 55 %, 41 55 %. Figs. 37 and 39 sit inside their worked examples (Art. 53 Ex. 2,
  Art. 55 Ex. 1), where the page places them; Fig. 41 inside Art. 58 Ex. 2.

## Latin or Greek letters

- Reference place where both are printed side by side: PDF 160, Examples XVII 2, "If a = 100 feet,
  α = 30°" (`zoom/p160-alpha.png`): italic *a* has a hooked top, α is open with a tail.
- PDF 135, Examples XIII 19: "sin(θ − α) cos(θ − β)" and "½(α + β)": read as α by that shape
  (`zoom/p135-ex19.png`).
- PDF 148, Examples XVI 9: "e^{−αx} sin βx, e^{−αx}": the exponent letter is very small; its shape
  looks like α rather than *a* (`zoom/p148-ex9.png`). **Reviewer please confirm.**
- PDF 126, Art. 49 (3), (4): the r-fold root is α ("If α be an r-fold root").
- ε (lunate) in Art. 47, 50, Examples XIII 29; read as `\epsilon`.

## Unreadable

- PDF 136, Examples XIII 30: the numerator of "…/(a² + x²)^{5/2}" is a blot of damaged type
  (`zoom/p136-30.png`). Supplied as *x*, which the exercise forces (the force is a maximum at
  x = ½a only for x(a² + x²)^{−5/2}), with an UNREADABLE comment kept.

## Faint or broken marks (kept at their sensible reading)

- PDF 124, Art. 48 Ex. 2: a speck above the "=" of "φ(x) = sin x/x" (`zoom/p124-ex2.png`); read "=".
- PDF 133, Art. 52 (8): a stray broken mark below and after the closing bracket (`zoom/p133-eq8.png`);
  not transcribed.
- PDF 130, Art. 50 Ex. 7: "vanish s" (broken type) read "vanishes"; "docs" is the OCR's, the page has
  "does".
- PDF 134 "or_a minimum" (XIII 6), PDF 136 "The,force" (XIII 30): specks, not punctuation.
- PDF 155: a speck after "analytically necessary."; no footnote on the page (`zoom/p155-nec.png`).
- PDF 154: "mcthod" is a worn e: "method".

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 145, Art. 54 Ex. 2: tan ψ = … = (v − gt)/u₀: the numerator has v without the subscript 0 of
  equation (5) (`zoom/p145-v.png`). Kept "v − gt", with a comment.
- PDF 142, Art. 53 Ex. 1: "constant and equal to 2a" has no full stop (`zoom/p142-b.png`). Kept.
- PDF 157: equation numbers (6), (7) used twice in Art. 60 (see above).
- PDF 126, Art. 49 (7): r = ±⅔√(−⅓q³) as printed (`zoom/p126-67.png`).
- PDF 147, Examples XVI 1 and PDF 162, Examples XVII 14: the exercise number is printed without its
  full stop ("1 Prove…", "14 Given…"); noted in comments only.

## Conventions to add

- **Headless theorem statements** (Arts. 48, 56): `theorem` with `statement`, the proof as plain
  paragraphs; an `<!-- … -->` comment says the page has no heading.
- **Footnote mark on an equation number** ("(2)*"): `fn` right after the `md`; a displayed formula in
  the footnote becomes inline `<m>` (with `\dfrac`).
- **Repeated printed equation numbers**: each gets its own id (`…-6b`), `number="yes"`, and the
  printed label in the comment; references use `text="custom"` with the printed label.
- **Tall solidus** "y / (dy/dx)": `y\left/\frac{dy}{dx}\right.`.
- **Difference sign** "∼" (av ∼ bu): `\sim`.
- **Angle sign** "∠ AOB": `\angle AOB`.
- **Degrees and minutes** "26° 34′": `26^\circ\, 34'`.

## Effort

One session: pass 1 (reading 44 pages with zooms) and pass 2 (writing, in five chunks, validating after
each) interleaved; pass 3 validation clean.
