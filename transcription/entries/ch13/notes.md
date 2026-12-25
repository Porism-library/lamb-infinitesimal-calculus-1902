# Notes: Chapter XIII, Differentiation and Integration of Infinite Series (ch13)

Printed pp. 541–571, PDF 561–591. The entry runs from the heading "CHAPTER XIII. /
DIFFERENTIATION AND INTEGRATION OF / INFINITE SERIES." (top of PDF 561) to Examples LIII,
no. 32 (foot of PDF 591). It shares no page with ch12 or ch14.

## What was done

- Pass 1: read job.yml, the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md,
  figures.md), conventions.md, survey.yml, and ch11's file and notes for the book's
  practice. Wrote `manifest.md`.
- Pass 2: transcribed `source/entries/ch13.ptx` one or two pages at a time. The prose comes
  from `./scan pagetext` and was checked against 300-dpi zooms of each half-page. All the
  mathematics was read from the zooms, with 600–1200 dpi zooms for doubtful glyphs (PDF
  565, 566, 569, 571, 574, 575, 577, 578, 581, 585, 586, 588, 589). I computed the values in
  the Machin tables (PDF 575–576) and in Examples LIII 7–9, and every printed digit agrees.
  Figs. 149–151 are cropped as `assets/ch13-figure-149/150/151`, and each crop box was
  checked with a zoom of the same region.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros were added to `main.ptx`.

## Contents of the file

- 8 articles (Arts. 193–200), each a `section` titled as printed without the final stop,
  plus one `exercises` ("Examples. LIII", 32 exercises).
- 122 numbered equations (`ch13-eq-ART-N`). Each article's run is complete: 193 (1)–(13),
  194 (1)–(20), 195 (1)–(4), 196 (1)–(16), 197 (1)–(16), 198 (1)–(14), 199 (1)–(16),
  200 (1)–(23).
- 8 worked examples, 3 figures, 2 unlabelled tables, 15 footnotes, and page comments for
  pp. 541–571. I counted the displays page by page against the zooms while writing.

## Renumbered divisions

PreTeXt cannot keep the printed article numbers:

| printed | PreTeXt | xml:id |
|---|---|---|
| Art. 193 | 13.1 | ch13-art-193 |
| Art. 194 | 13.2 | ch13-art-194 |
| Art. 195 | 13.3 | ch13-art-195 |
| Art. 196 | 13.4 | ch13-art-196 |
| Art. 197 | 13.5 | ch13-art-197 |
| Art. 198 | 13.6 | ch13-art-198 |
| Art. 199 | 13.7 | ch13-art-199 |
| Art. 200 | 13.8 | ch13-art-200 |
| Examples LIII | 13.9 | ch13-examples-liii |

Targets for other entries: an equation is `ch13-eq-ART-N` ("Art. 197 (15)" →
`ch13-eq-197-15`). A sub-case is `ch13-art-ART-K` ("Art. 197, 2°" → `ch13-art-197-2`;
Art. 199 1°, 2° likewise). A worked example is `ch13-ex-ART-N`, or `ch13-ex-193` and
`ch13-ex-194` for the unnumbered ones. An exercise is `ch13-liii-N`. The figures are
`ch13-fig-149/150/151`. ch14 probably refers to Art. 196 (13), 197 and 200; those targets
exist.

## Cross-references to other entries (printed text + XREF comment)

Arts. 6, 14, 17, "28, Ex. 3", Figs. 17 (p. 31) and 22 (p. 43) (ch1); Art. 36 (ch2); Art. 73
(ch5); Arts. 86, "95 (8)" (ch6); Arts. 109, "114 (11)" (ch7); "Art. 177, Ex. 2" (ch11);
Arts. 182, "185, 3°" (ch12); Arts. 203 (Fig. 152), 210 (ch14). All are within the book.

## Conventions to add (choices conventions.md does not make)

1. **An unlabelled table set in the text** (Machin's calculation, PDF 575–576) is a bare
   `tabular` placed between the paragraphs, ruled as printed, with no `table` wrapper and
   so no "Table N" label. The ± column is split into a sign column and a number column
   under one spanning header.
2. **Long decimals in mathematics** keep the printer's groups of three, separated by `\ `
   (`3.141\ 592\ 652\ 8`). In table cells they are separated by ordinary spaces. The raised
   point becomes a full stop, as the conventions already say.
3. **≦** (with a double bar, PDF 565) is written `\leq`.
4. **A two-line display joined by a brace with one number** (Art. 194 (14), Art. 199 (12),
   Art. 200 (14)) is one numbered `mrow` holding `\left.\begin{aligned}…\end{aligned}\right\}`,
   or an `array` when it has two columns, as ch2 does. Words set at the left of a line
   inside the brace ("for m > 1, and") are kept inside it as `\text`.
5. **A footnote mark after an equation number** ("(16)*", PDF 585): the `fn` follows the
   `md`, with a comment, as ch10 does.
6. **The footnote mark inside quotation marks** ("series*.'", "Series†.'", "Expansion*.'"):
   the `fn` follows the closing `sq`, with a comment, as ch11 does.

## Judgments a reviewer should check

- **Superscript 3** looks like an 8 in this typeface at every zoom: x³ (PDF 569), 2³ in
  Art. 197 (11) and (16) (PDF 575, 577), and others. I read 3 throughout, because the glyph
  matches that of the undoubted 3s on the same pages.
- **α against a**: Art. 194 (PDF 563–564) and its footnote (PDF 565), Art. 198 (PDF 577), and
  Ex. 18 (PDF 589) all show α, settled by its shape against the roman "a" beside it. In
  Ex. 28 (PDF 591) α, β, γ are clear.
- **Fig. 151's label "n = 32"** (PDF 572) is tiny and might read "n = 92". I give 32 in the
  description (the labels are 2, 8, 32), and the description says so.
- **Example boundaries**: in Art. 194, Ex. 1 ends at "x = ±1/n" (PDF 565). The paragraphs
  "The question may be illustrated graphically …" and "In the above Ex. …" stand outside it,
  since "the above Ex." refers back to it. Ex. 2 runs to "… themselves continuous" (PDF 567).
  In Art. 196, Ex. 2 includes the final paragraph about the approximation-curves (PDF
  571–572).
- **"The method of the preceding Art."** (PDF 582) is an `xref` to Art. 199 with the custom
  text "Art.".
- **Ex. 7, 8, 9 tables of logarithms** are aligned displays. "(Adams.)" and "(Glaisher.)",
  printed at the right margin, follow the last sentence in the same paragraph.
- **Line-end hyphens**: "power-/series" (PDF 567) keeps its hyphen, since the entry prints
  "power-series" mid-line. "dis-/continuous", "neighbour-/hood", "in-/complete" (italic),
  "Equa-/tions" (title) and the like are joined.
- **"à fortiori"** (PDF 573, 577) is italic with a grave accent, as printed. "a fortiori"
  without the accent on PDF 564 is kept as printed there.
- **A display in a footnote** (PDF 574, log 10 = 3 log 2 + log 5/4) is set inline, because
  an `fn` holds no display. A comment records this.
- **"Fig: 150"** (PDF 566): the full stop is broken into a colon-like mark, and the text is
  read "Fig. 150".
- **Art. 197 (13), last denominator** (PDF 575): the 9 of "239" is broken in the print and
  looks like 0. It is read as 239, with a comment.
- **Art. 200, the "2" in A₂ = (m − 1)/2 A₁** (PDF 583) is faint, and is read as 2 with a
  comment.
- **Ex. 4** (PDF 586): a speck after the denominator "5.6" is not read as a stop.

## What looks wrong in the original (kept as printed, confirmed on zooms)

- PDF 565, Art. 194 (14): "for m > 1". The construction needs m ≥ 1 (u₁ = S₂ − S₁). The
  sign is clearly >.
- PDF 565, Art. 194 (13): a full stop after the number, "…(13). for a ≦ x ≦ b". It is kept
  at the end of the row.
- PDF 566: "in the ratio 1/n The curves …". No stop after 1/n (600 dpi).
- PDF 569, Art. 196 (2): the second term is printed "½A₁x", without the square.
- PDF 571, Art. 196 (16): inside the square bracket the exponent is printed "−nx", without
  the square (1200 dpi). The next line has e^{−nω²}.
- PDF 578, Art. 198 (7): ∫₀^ξ f(x) is printed with no dx (900 dpi).
- PDF 581, Art. 199 (12): the second line reads "A_{2n+1} = −1/{2n(2n+1)} = …", with no
  A_{2n−1} after the fraction (600 dpi). "2n !" (for (2n)!) is kept as printed.
- PDF 585, Art. 200 (22): in the second line the last exponent is printed 3, where the first
  line has 2 and the series requires 2. The 3 is clear at 1200 dpi, and the mathematics is
  affected, so a person may want to look at it.
- PDF 588, Examples LIII 15: "positive qualities" (for "quantities").

## Unreadable

Nothing.

## Housekeeping

- A stray test crop, `assets/ch13-figure-0.pdf` and `.svg` (a 10-point box at the corner of
  PDF 566), was made by mistake. It is unused, and the commands I am allowed cannot delete
  it, so the worker should remove it.

## Not done (left to the worker and reviewer)

No HTML or PDF build, as the job says. The figures are crops, not redrawings; the
descriptions are mine, written from the crops.
