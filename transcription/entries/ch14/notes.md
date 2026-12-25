# Notes: Chapter XIV, Taylor's Theorem (ch14)

Printed pp. 572–615, PDF 592–635. The entry runs from the heading "CHAPTER XIV. / TAYLOR'S
THEOREM." (PDF 592, a new page) to Examples LV, no. 40 (foot of PDF 635). The appendix starts
on a new page (PDF 636), so neither boundary page is shared.

## What was done

- Pass 1: read job.yml, the skill (SKILL.md, scans.md, pitfalls.md), survey.yml,
  conventions.md, and ch10/ch11/ch2's files, notes and reviews for the book's practice. Read
  the OCR of all 44 pages and wrote `manifest.md`.
- Pass 2: transcribed `source/entries/ch14.ptx` one or two pages at a time. Prose comes from
  `./scan pagetext`, checked against 300-dpi zooms of each half-page. All mathematics was read
  from those zooms, and doubtful glyphs from 500–600 dpi zooms (PDF 592, 594, 600, 612, 614,
  616, 626, 627, 628, 630, 631). Fig. 152 is cropped as `assets/ch14-figure-152`, and the crop
  was inspected.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros were added to `main.ptx`.

## Contents of the file

- 13 articles (Arts. 201–213), each a `section` titled as printed, without the final stop.
- 2 exercise sets: "Examples. LIV" (34 exercises, after Art. 208) and "Examples. LV" (40
  exercises, after Art. 213).
- Numbered equations: `mrow number="yes"`, `ch14-eq-ART-N`, with `<!-- Original: (N) -->`. Each
  article's run is complete: 201 (1)–(7), 202 (1)–(15), 203 (1)–(24), 204 (1)–(10), 205
  (1)–(14), 206 (1)–(12), 207 (1)–(6), 208 (1)–(7), 209 (1)–(13), 210 (1)–(26), 211
  (1)–(20), 212 (1)–(19), 213 (1)–(28).
- Worked examples (`example`): ch14-ex-202, -206, -207, -208-1, -208-2, -209-1, -209-2,
  -210, -211, -212-1, -212-2, -213-1, -213-2.
- Sub-cases 1°, 2°, … as paragraphs `ch14-art-ART-K`: Art. 202 (1°–5°), Art. 205 (1°–4°),
  Art. 213 (1°–4°).
- 1 figure (Fig. 152, `ch14-fig-152`), 11 footnotes (`ch14-fn-PAGE[-K]`: three on p. 573, one each on pp. 574, 578, 579, 583, 597, 599, 601, 603), and page comments
  for pp. 572–615.
- I counted the displays page by page against the zooms as I went. Every formula set on its
  own line is an `md`, including those that share a line with a run-in word ("1°. If",
  "Putting", "Hence", "we have").

## Renumbered divisions

PreTeXt cannot keep the printed article numbers. Articles and exercise sets share the
chapter's division counter:

| printed | PreTeXt | xml:id |
|---|---|---|
| Art. 201 | 14.1 | ch14-art-201 |
| Art. 202 | 14.2 | ch14-art-202 |
| Art. 203 | 14.3 | ch14-art-203 |
| Art. 204 | 14.4 | ch14-art-204 |
| Art. 205 | 14.5 | ch14-art-205 |
| Art. 206 | 14.6 | ch14-art-206 |
| Art. 207 | 14.7 | ch14-art-207 |
| Art. 208 | 14.8 | ch14-art-208 |
| Examples LIV | 14.9 | ch14-examples-liv |
| Art. 209 | 14.10 | ch14-art-209 |
| Art. 210 | 14.11 | ch14-art-210 |
| Art. 211 | 14.12 | ch14-art-211 |
| Art. 212 | 14.13 | ch14-art-212 |
| Art. 213 | 14.14 | ch14-art-213 |
| Examples LV | 14.15 | ch14-examples-lv |

Targets for other entries: an equation is `ch14-eq-ART-N` ("Art. 203 (23)" →
`ch14-eq-203-23`). ch11 cites "Art. 206" and "Art. 210" (→ `ch14-art-206`, `ch14-art-210`).
A worked example is `ch14-ex-ART-N`, or `ch14-ex-ART` when it is unnumbered. A sub-case is
`ch14-art-ART-K`. An exercise is `ch14-liv-N` / `ch14-lv-N`. Fig. 152 is `ch14-fig-152`.

## Cross-references to other entries (printed text + XREF comment)

Art. 17 (ch1); Art. 39, 39 1°, 45 (ch2); Arts. 48, 50, 51, 56, 56 (8), 56 (9), 59, 60, 62, 62
1° (ch3); Arts. 63, 66 2°, 66 (23), 68 (ch4); Art. 89 3°, 89 4° (ch6); Arts. 109, 112, 112
(8) (ch7); Fig. 74 p. 335, Fig. 113 p. 389 (ch9); Arts. 152, 154, Fig. 123 p. 422 (ch10);
Art. 174 (ch11); Arts. 197 1°, 198, 199 2°, 200 (ch13). All are within this book.

## Conventions to add (choices conventions.md does not make)

1. **A footnote mark printed inside a display or after an equation number** ("B dx*,"
   PDF 599; "(26)*." PDF 619; "(9)*." PDF 621; "(2)*" PDF 623): PreTeXt allows no `fn` in
   mathematics, so the `fn` follows `</md>` and a comment records where the mark is printed.
   (ch10 did the same.)
2. **"lim" with its condition set as a subscript to the right** ("lim_{x=a}", "lim_{h=0}",
   PDF 613, 618): `\lim\nolimits_{x=a}`. Where the condition is printed below (PDF 604), plain
   `\lim_{n=\infty}`.
3. **A worked example or exercise that begins with its formula, with no word before it**
   ("*Ex.* φ(x) = cosh x + cos x", PDF 609; LV 33 and 35; LIV 1–14): the formula is a display
   at the head of the block's paragraph.
4. **The stacked sign > over = over <** (LV 40, PDF 635): `\gtreqless`, as ch11. The survey
   calls it ≷, but the page prints three signs.
5. **Roman-numeral derivative orders** (f^iv, f^v, …, PDF 596, 609, 613): `f^{\text{iv}}`.
6. The other choices follow ch10/ch11: `<degree/>` for 1°; `\phi`, `\psi`; the titles
   "Examples. LIV"; bracketed answers as a paragraph of their own (LV 14, 16); short surds
   `\sqrt{(…)}`; `n\,!` where the page leaves a space before "!"; centred dots of products
   ("2 . 1", "1 . 2") as `\,.\,`.

## Judgments a reviewer should check

- **Fig. 149 for Fig. 152 (PDF 597, 605, 608)**: three times the text says "Fig. 149" (once
  "Fig. 149, p. 572"). The only figure that fits ("the curve y = log(1 + x) … and the curves …
  obtained by taking 1, 2, 3, … terms", curves numbered 1–6) is the one printed as "Fig. 152"
  on p. 578. ch13's Fig. 149 is a different figure. I kept the printed words as the link
  text of an `xref` to `ch14-fig-152`, with a comment. Presumably the first edition's numbers
  were left in.
- **α versus a** (settled by the glyph's shape at 500–600 dpi unless noted):
  - PDF 592, Art. 201: "limits ± α", "between ± α". Clearly α.
  - PDF 612, LIV 15: e^{x cos α}, cos(x sin α + nα), cos 2α, cos 3α. Read as α (round, no
    hook), fairly confident.
  - PDF 630, LV 4: cos n(θ − α). Read as α, **not certain**.
  - PDF 633, LV 23, 26: (x − α) beside (y − β), (z − γ). Read as α.
  - PDF 635, LV 35: (x − α) beside β, γ. Read as α because of β, γ, but at 300 dpi the glyph
    is close to the book's italic a. **Please check.**
- **PDF 614, LIV 25**: the last exponent in the η line reads as 3 at 600 dpi (ψ³), though the
  expansion gives ψ². I kept ψ³ with a comment. It changes the mathematics, so a person
  should look at it. In the ξ line the coefficient ⅓ has a 3 that resembles 8; I read 3.
- **PDF 612, LIV 12**: the denominator of 10/3 is faint and could be taken for 8. Its shape
  matches the 3 of 8/3 beside it, and 10/3 is the correct coefficient.
- **PDF 614, LIV 32**: "where c is the curvature": the glyph is a Latin c.
- **Example boundaries**: Art. 202 Ex. ends with "…changes sign with x." Art. 210 Ex. runs
  from "The condition that" to (26). "It follows from the above theorem" is outside it,
  since "the above theorem" is the commutative property. Art. 211 Ex. includes the
  sentence on Euler's Theorem. Art. 213 Ex. 1 ends at (9). In Art. 208, Ex. 1 includes "And,
  generally, … osculating circle."
- **Punctuation specks**: PDF 592 "cited," (a speck above the comma could make it ";"); PDF
  596 "result," (speck); PDF 601 a dot after (θh) in (22), read as part of the leader; PDF
  617 "hold.." read as one stop. Each has a comment in the file.
- **PDF 628, "find d²y/dx², Again"**: the page prints a comma before the capital A. Kept as
  printed, with a comment.
- **Footnote marks**: PDF 593's three notes are marked *, †, § (no ‡). The § is recorded in
  the comment.
- **Fig. 152 crop**: the crop includes the printed label "Fig. 152.", because it is on the
  same line as the curve numbers 2–6 at the lower left, and I kept those numbers whole.

## What looks wrong in the original (kept as printed, each confirmed on a 600-dpi zoom)

- **PDF 594, Art. 202 (3)**: the denominator of the general term is "1 . 2 … m". The series
  requires 1 . 2 … n.
- **PDF 600, Art. 203 (15)**: the last term of the first line is f^{(n−1)}(h). The series
  requires f^{(n−1)}(0), as in (2) and in 204 (10).
- **PDF 616, Art. 209 (10)**: ∂²u/∂x² = m(m − 1)Ax^{m−2}y, with no exponent n on y.
- **PDF 622, Art. 211 Ex.**: "the results (18) and (19) will follow". The results being proved
  are (17) and (18). The OCR agrees with the image.
- **PDF 626, Art. 213 (4)**: the term after the second = is φ″(v) (∂v/∂x)(∂v/∂x). It should
  be (∂v/∂x)(∂v/∂y).
- **PDF 627, Art. 213 (5)**: the last term is φ″(v) ∂²v/∂y². It should be φ′(v), as in (3).
- **PDF 627, Art. 213 Ex. 1 (7), (8)**: χ′(u), χ″(u) throughout, where v = x + ct requires
  χ′(v), χ″(v). This is consistent on the page.
- **PDF 628, Art. 213, 3°**: the second line has ∂/∂x(∂φ/dy), with an italic d.
- **PDF 631, LV 8**: the first denominator is "r dθ" (italic d), the second "r ∂θ".
- **PDF 613, LIV 23**: "the expansions (4) of Art. 208". The expansions of x, y in s are (5).
  Kept and linked to (4) as printed.

## Unreadable

Nothing.

## Not done (left to the worker/reviewer)

No HTML or PDF build, as the job says. Fig. 152 is a crop, not a redrawing. Its
`description` is mine, written from the crop. Small type (e.g. the paragraph "In the
graphical representation…", PDF 597–598, and "For example, the deviation…", PDF 608) is not
marked, as in the other chapters.
