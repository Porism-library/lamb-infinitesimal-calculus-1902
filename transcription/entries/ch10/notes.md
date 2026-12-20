# Notes: Chapter X, Curvature (ch10)

Printed pp. 394–455, PDF 414–475. The entry runs from the heading "CHAPTER X. / CURVATURE."
(top of PDF 414) to Examples XLVI, no. 16 (foot of PDF 475). Ch. XI begins on a new page
(PDF 476), so no page is shared.

## What was done

- Pass 1: read the job, the skill (SKILL.md, scans, pitfalls, identifiers, block classes,
  numbering, macros, figures), survey.yml and conventions.md; wrote `manifest.md`.
  The article list comes from the contents (PDF 17–18), checked against the headings.
- Pass 2: transcribed `source/entries/ch10.ptx` four pages at a time. Prose comes from
  `./scan pagetext`, checked line by line against the close-ups. All mathematics comes
  from the close-ups, with 600–900 dpi zooms for doubtful glyphs and page bottoms the
  close-ups cut off (PDF 427, 428, 429, 431, 437, 438, 440, 443, 445, 447, 449, 450, 451,
  455, 456, 457, 459, 461, 468, 469, 475). Every figure is cropped with `./scan crop`
  as `assets/ch10-figure-114` … `ch10-figure-147` (K is the printed figure number), and
  most crops were inspected.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros were added to `main.ptx`.

## Contents of the file

- 20 articles (Arts. 150–169), each a `section` titled as printed, `xml:id`
  `ch10-art-NNN`, with an `<!-- Original: Art. NNN -->` comment.
- 3 exercise sets, `exercises` titled "Examples XLIV/XLV/XLVI", with 47 + 34 + 16
  `exercise`s (`ch10-xliv-N`, `ch10-xlv-N`, `ch10-xlvi-N`).
- Worked examples ("Ex. 1." …) are `example`s, `ch10-ex-ART-N`. The unnumbered
  "Ex." in Arts. 154 and 160 are `ch10-ex-154` and `ch10-ex-160`.
- Every numbered equation is an `mrow number="yes"` with `xml:id` `ch10-eq-ART-N` and
  an `<!-- Original: (N) -->` comment. Unnumbered displays are `md` without number.
- Figs. 114–147 (34 figures), `ch10-fig-NNN`, each with an empty `caption` (the book
  prints only "Fig. N.") and a `description` written from the picture.
- Page comments `<!-- page N (PDF M) -->` for pp. 394–455.

## Renumbered divisions

PreTeXt cannot keep the printed article numbers. Articles and exercise sets share the
chapter's division counter:

| printed | PreTeXt | xml:id |
|---|---|---|
| Art. 150 | 10.1 | ch10-art-150 |
| Art. 151 | 10.2 | ch10-art-151 |
| Art. 152 | 10.3 | ch10-art-152 |
| Art. 153 | 10.4 | ch10-art-153 |
| Art. 154 | 10.5 | ch10-art-154 |
| Examples XLIV | 10.6 | ch10-examples-xliv |
| Art. 155 | 10.7 | ch10-art-155 |
| Art. 156 | 10.8 | ch10-art-156 |
| Art. 157 | 10.9 | ch10-art-157 |
| Art. 158 | 10.10 | ch10-art-158 |
| Art. 159 | 10.11 | ch10-art-159 |
| Art. 160 | 10.12 | ch10-art-160 |
| Art. 161 | 10.13 | ch10-art-161 |
| Examples XLV | 10.14 | ch10-examples-xlv |
| Art. 162 | 10.15 | ch10-art-162 |
| Art. 163 | 10.16 | ch10-art-163 |
| Art. 164 | 10.17 | ch10-art-164 |
| Art. 165 | 10.18 | ch10-art-165 |
| Art. 166 | 10.19 | ch10-art-166 |
| Art. 167 | 10.20 | ch10-art-167 |
| Art. 168 | 10.21 | ch10-art-168 |
| Art. 169 | 10.22 | ch10-art-169 |
| Examples XLVI | 10.23 | ch10-examples-xlvi |

Equations restart at (1) in each article in print. PreTeXt numbers them through the
chapter. An equation in another entry that refers here ("Art. 151 (17)") can target
`ch10-eq-151-17`. An exercise is `ch10-xliv-N` and so on. A worked example is
`ch10-ex-ART-N`. A figure is `ch10-fig-NNN`.

## Conventions to add (choices this entry made where conventions.md is silent)

1. **References keep the printed words.** Every reference to something in this entry is
   an `xref` with `text="custom"` whose link text is exactly what the page prints:
   "Art. <xref …>158</xref>", "<xref …>Art. 151, Ex. 1</xref>", "<xref …>(19)</xref>",
   "<xref …>Fig. 117, p. 404</xref>". PreTeXt's own labels (Section 10.10, (10.47),
   Figure 10.4) would not match any printed number in the book. A reference into another
   entry is printed text plus `<!-- XREF: chN, … -->`, as the job requires.
2. **Numbered articles are `section`s** titled with the printed bold title, without its
   final period, and keep the number in a comment. The "EXAMPLES. N." sets are `exercises`
   titled "Examples N" (Roman numeral as printed).
3. **Equation numbers**: `mrow number="yes"` plus an `<!-- Original: (N) -->` comment.
   The dotted leader is not transcribed.
4. **Sub-cases "1°, 2°, 3°"** stay as text at the head of their paragraph (`1<degree/>.`),
   and the paragraph gets an id such as `ch10-art-152-1`. The Unicode ° triggers a
   validation-plus warning, so `<degree/>` is used throughout, also in "Art. 66, 2°".
5. **The multiplication point** that Lamb prints between factors (`TQ . TQ'`,
   `ω . OQ`) is written `\cdot`.
6. **Lamb's ψ** (a flared psi) is `\psi`. His closed φ is `\phi`. The lunate ε of
   "ellipticity" (p. 399) is `\epsilon`.
7. **Statements printed as a separate paragraph without a heading**, introduced as
   "the following theorem" or so placed, are `theorem`s (standing rule). This entry has
   three: Art. 158 (p. 418), Art. 160 (p. 425) and Art. 164 (p. 438). The comparable
   sentence in Art. 162 ("In the first place, any displacement whatever … is equivalent
   to a rotation …", p. 433) runs on from "In the first place," and stays prose.
   Reviewer: please confirm.
8. **Run-in "Ex. N."** gives an `example` with no title. Where the example ends is my
   judgment (see below).
9. **Footnotes**: `fn` with `xml:id` `ch10-fn-PAGE` (plus a/b on a page with two).
10. **A figure set beside the text, or in the middle of a sentence**, is placed at the
    nearest paragraph boundary, and a comment gives its printed position.

## Judgments a reviewer should check

- **Example boundaries.** Art. 151 Ex. 5 (PDF 418–419) includes the Geodesy paragraph
  and (19)–(20). Art. 154 Ex. (PDF 427) includes "A similar argument …". The following
  paragraph on Fig. 42 is outside it. Art. 155 Exs. 1–2 include their figures
  (Figs. 120, 121). In Art. 159, the paragraph "It may be noted that whenever a curve is
  defined by a relation between p and ψ" (PDF 444) is outside Ex. 3. In Art. 160, the
  paragraph "For the case of the cycloid …" (PDF 447) is outside the Ex. In Art. 161,
  the paragraph on *the* involute of a circle and Fig. 127 (PDF 448) belong to Ex. 2.
  In Art. 167, Ex. 2 ends with the hyperbola paragraph (PDF 468).
- **α versus a**, settled by the glyph shape at 600–900 dpi (α has no top hook):
  - Art. 156 (PDF 436): (5) is (x − α)² + y² = a², and (6) is x − α = 0, with
    y = ±a. Ex. 2 uses α throughout (9)–(11).
  - Art. 157 Ex. 1 (PDF 437–438): (7) x/α + y/β = 1, (8) αβ sin ω = 2k², and
    (9) α²y sin ω − 2αk² + 2k²x = 0.
  - Art. 158 (PDF 440): (8) is a(y − α)² = x²(x + b), and the curves are "α₀, α₁"
    (PDF 440 line 401). The last pair is the least clear: at 900 dpi it looks like α.
  - Examples XLV: no. 1 (PDF 449) is y² = 4α(x − α). No. 2 is ay² = α²(x − α).
    No. 8 (PDF 450) is 2ax cos α − 2ay sin α. Nos. 15, 17, 20 use α as the parameter.
  - Examples XLVI no. 6 (PDF 474) is αx + βy = 1.
- **Footnote marks inside displays.** On PDF 444 the mark stands after "(3)*" and on
  PDF 449 after "(2)*". The `fn` is placed straight after the display.
- **PDF 450, one footnote with two marks.** Two asterisks ("fixed circle*") share the one
  footnote "This proposition is due to Euler (1781)." The first is the `fn`. The second
  is an `xref` with custom text "*" to the same footnote.
- **PDF 445 footnote**: a formula printed on its own line (p = c cos mψ, or p = c sin mψ)
  is set inline, because `fn` holds no display. The footnote's two paragraphs are run
  together. The relation sign is ≶ (`\lessgtr`), "<" above ">", read at 900 dpi.
- **PDF 418**: in (8) the angle is ½ϕ (closed phi), as printed.
- **PDF 425 Ex. 4**: the page prints "from O to TP" and "p = OT cos PIO". The OCR
  read "IP". Kept as printed, since Fig. 86 (ch9) decides which letters are meant.
- **PDF 465**: "in the position 1, let O₁₂, O'₂₃, O'₃₄, …" has no prime on the first
  point. That is as printed and correct (the same point).
- **Display counts** were checked page by page while transcribing. Some lines are
  printed as a two-line display joined by a brace ((4) on PDF 441, (3) on PDF 458);
  these are one `mrow` with a braced `array`.
- **Figure widths** are approximate shares of the text block. Descriptions are mine,
  written from the crops.

## What looks wrong in the original (kept as printed, confirmed on zooms)

- **PDF 428, Examples XLIV no. 10**: the last formula ends "÷ (ds/dt)" with no exponent.
  The 900 dpi zoom shows none, though the mathematics needs (ds/dt)⁴.
- **PDF 446, Art. 160**: two different equations are both numbered "(5)". The second has
  `xml:id` `ch10-eq-160-5b`, with a comment.

## Unreadable

Nothing.

## Not done (left to the worker/reviewer)

No HTML or PDF build, as the job says. Figures are crops, not redrawn.
