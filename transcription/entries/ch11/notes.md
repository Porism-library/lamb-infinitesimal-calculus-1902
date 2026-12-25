# Notes: Chapter XI, Differential Equations of the First Order (ch11)

Printed pp. 456–489, PDF 476–509. The entry runs from the heading "CHAPTER XI. /
DIFFERENTIAL EQUATIONS OF THE FIRST ORDER." (top of PDF 476) to Examples L, no. 20 (PDF
509). Neither boundary page is shared with a neighbour.

## What was done

- Pass 1: read job.yml, the skill (SKILL.md, scans.md, pitfalls.md), survey.yml,
  conventions.md, and ch10's file and notes for the book's practice; wrote `manifest.md`.
- Pass 2: transcribed `source/entries/ch11.ptx` two to four pages at a time. Prose comes from
  `./scan pagetext`, checked against 300-dpi zooms of each half-page. All mathematics was
  read from the zooms, with 600–1200 dpi zooms for doubtful glyphs (PDF 477, 488, 491,
  492, 494, 496, 504, 507, 508). Fig. 148 is cropped as `assets/ch11-figure-148`, and the
  crop was inspected.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros were added to `main.ptx`.

## Contents of the file

- 11 articles (Arts. 170–180), each a `section` titled as printed, without the final stop.
- 4 exercise sets, `exercises` titled "Examples. XLVII/XLVIII/XLIX/L" (ch10's form), with
  24 + 30 + 21 + 20 = 95 exercises.
- 144 numbered equations (`mrow number="yes"`, `ch11-eq-ART-N`, `<!-- Original: (N) -->`).
  The runs are complete in every article. In total there are 302 `md` displays. I counted
  the displays page by page against the zooms as I went.
- 26 worked examples, 1 figure, 4 footnotes, and page comments for pp. 456–489.

## Renumbered divisions

PreTeXt cannot keep the printed article numbers. Articles and exercise sets share the
chapter's division counter:

| printed | PreTeXt | xml:id |
|---|---|---|
| Art. 170 | 11.1 | ch11-art-170 |
| Examples XLVII | 11.2 | ch11-examples-xlvii |
| Art. 171 | 11.3 | ch11-art-171 |
| Art. 172 | 11.4 | ch11-art-172 |
| Art. 173 | 11.5 | ch11-art-173 |
| Art. 174 | 11.6 | ch11-art-174 |
| Art. 175 | 11.7 | ch11-art-175 |
| Examples XLVIII | 11.8 | ch11-examples-xlviii |
| Art. 176 | 11.9 | ch11-art-176 |
| Art. 177 | 11.10 | ch11-art-177 |
| Art. 178 | 11.11 | ch11-art-178 |
| Examples XLIX | 11.12 | ch11-examples-xlix |
| Art. 179 | 11.13 | ch11-art-179 |
| Art. 180 | 11.14 | ch11-art-180 |
| Examples L | 11.15 | ch11-examples-l |

Targets for other entries: an equation is `ch11-eq-ART-N` ("Art. 176 (8)" → `ch11-eq-176-8`).
A worked example is `ch11-ex-ART-N`, or `ch11-ex-ART` when it is unnumbered (172, 175,
179, 180). A sub-case is `ch11-art-ART-K` ("Art. 176, 2°" → `ch11-art-176-2`). An
exercise is `ch11-xlvii-N` and so on. Fig. 148 is `ch11-fig-148`.

## Cross-references to other entries (printed text + XREF comment)

Art. 206, 210 (ch14); Art. 53, 55, "56, Ex. 2" (ch3); "Art. 65, Ex. 2" (ch4);
"Art. 79 (14)" (ch5); Art. 90 (ch6); Art. 121 and "Art. 121, Exs. 1, 2" (ch8); Art. 149
(ch9); Art. 152, 156 and "157, Ex. 2" (ch10); Art. 185 (ch12). All are within this book.

## Conventions to add (choices conventions.md does not make)

1. **Bracketed answers to exercises** ("[y = Cx.]", printed flush right) are kept in the
   exercise's statement as a paragraph of their own, with the brackets and wording as
   printed: `<p>[<m>y = Cx</m>.]</p>`. Where the bracket is tall (it encloses a fraction),
   the whole answer is one `<m>\left[ … .\right]</m>`. I did not use `<answer>`, because
   it could hide or move the answer in some outputs. No earlier entry had answers.
2. **"If … prove that …" exercises** (Examples XLVII), where each formula is centred on
   its own line, are one paragraph with two displays.
3. **A formula set on the line of a run-in word** ("we deduce   y dy/dx = 2a ……(4)",
   "Ex. 1.   (ax + hy + g)dx + … = 0 ……(7)", "Integrating, we find   ξη² = Aξⁿ⁻¹.") is a
   display, since the formula is centred in the measure. This follows the standing rule.
4. **A footnote mark inside quotation marks** ("equation*.'", PDF 476; "solution*.'",
   PDF 507): PreTeXt allows no `fn` in `sq`. The `fn` follows the closing quotation, and a
   comment records the printed position.
5. **The stacked sign > over = over <** (PDF 504) is `\gtreqless`.
6. The other choices follow ch10 (`<degree/>` for 1°, `\psi`, `\phi`, `\epsilon`; Examples
   titles "Examples. XLVII"; `xref text="custom"` with the printed words).

## Judgments a reviewer should check

- **α versus a** (settled by glyph shape at 600–1200 dpi unless noted):
  - PDF 477, Art. 170 Ex. 3: x cos α + y sin α = a. α has no hook.
  - PDF 478: (9) (x − α)² + (y − β)² = a².
  - PDF 480, XLVII 4: e^{αx}, e^{βx}, (α + β), αβ.
  - PDF 491–492, XLVIII 13–16 and 23 answers: (x − α)/a, (θ − α), sinh (x − α)/a.
  - PDF 494, Art. 176 1°–2°: **not settled by shape**. In (7) Q = He^{αx}, in the first
    term of (8), and in e^{(α−a)x}, the exponents are too small to show the hook. I wrote
    α where 2° ("when α = a") requires it, and a elsewhere. In the denominator α − a the
    glyphs are clearly α and a. A comment in the file records this. Please check.
  - PDF 505–506, Art. 180: intercepts (α, β); the Ex. has "a = pβ" with Latin a.
  - PDF 507, Examples L 1: α, β.
- **PDF 508, Examples L, no. 6**: the exponent of (dy/dx) reads as **3** at 1200 dpi. It
  has a rounded base, unlike the flat-based 2 of no. 9 on the same page. The printed
  answer y = C ± sin⁻¹x requires 2. I kept 3, with a comment. This changes the
  mathematics, so a person should look at it.
- **PDF 474, "Q ≠ 0"**: printed as =|= (equals with a vertical stroke), written `\neq`
  (scans.md).
- **PDF 476, the derivatives dy/dx, d²y/dx², d³y/dx³, …** form one display.
- **Example boundaries**: the closing paragraphs of Art. 170 ("The above processes …",
  "Thus in Ex. 2 …") are outside the examples. Art. 175's paragraph "In the geometrical
  interpretation …" is outside its Ex. Art. 178 Ex. 2 ends at (12), before Fig. 148.
  Art. 180's "The usual method …" is outside its Ex. In Art. 174 Ex. 3, everything to
  "cf. Art. 121, Exs. 1, 2" belongs to the example.
- **Art. 176 Ex. 2 and the paragraph "Again, if E = E₀ cos (pt + ε)" (PDF 496)**: I put
  this paragraph outside the example, as a separate paragraph of Art. 176. It continues
  the circuit discussion, so it could equally belong to Ex. 2. Please check.
- **PDF 487, Art. 174**: "The case of the preceding Art." is an `xref` to Art. 173 with
  custom text "Art.". PDF 505: "equation (1) of Art. 179" is an `xref` to
  `ch11-eq-179-1` with the text "(1) of Art. 179".
- **Line-end hyphens**: "differential co-/efficient" (PDF 494) is written "coefficient",
  as the entry prints it elsewhere (PDF 476). "co-/extensive" (PDF 507, footnote) is
  kept as "co-extensive", since the entry has no other instance. "envelope-/solution"
  (PDF 507) is kept hyphenated as a compound.
- **"à posteriori", "à priori"** (PDF 488, 505): italic, with the grave accent as printed.
- **PDF 499, Art. 178 Ex. 2**: "linear, with y² as the independent variable" is kept
  as printed (the author's wording).
- **Footnote on PDF 485**: its formulas, printed on a line of their own, are set inline
  because a `fn` holds no display.

## What looks wrong in the original (kept as printed, confirmed on zooms)

- **PDF 496, Art. 176 (22)**: the integrand is printed e^{−(R/L)t} cos (pt + ε). The
  mathematics requires e^{+(R/L)t}, as the "we have" line above shows. A minus sign is
  clearly visible at 1200 dpi.
- **PDF 494, Art. 176 3°**: "∫Qe^{−ax} = H∫xⁿdx = …" has no dx after the first
  integrand.
- **PDF 508, Examples L 6**: see above (3 against 2).

## Unreadable

Nothing.

## Not done (left to the worker/reviewer)

No HTML or PDF build, as the job says. Fig. 148 is a crop, not a redrawing; its
`description` is mine, written from the crop.
