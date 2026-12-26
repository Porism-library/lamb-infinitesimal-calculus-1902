# Notes: Chapter XII (ch12), Differential Equations of the Second Order

Printed pp. 490–540, PDF 510–560. The whole chapter is transcribed, from its heading on
PDF 510 to the end of Examples LII on PDF 560. `./scan validate` is clean and every
reference has its target.

## What was done

- Pass 1: I read the OCR (`./scan pagetext`) and the image of every page from 510 to 560.
  The manifest is in `manifest.md`.
- Pass 2: the prose comes from the OCR, checked against the page images. Every formula was
  read from the page image, with zooms (300 dpi, and 600 dpi where needed) on the dense or
  doubtful places. Those zooms are kept in `zoom/`.
- Every printed page has a `<!-- page N (PDF M) -->` comment. Every article, example,
  exercise, sub-case and numbered equation has an `<!-- Original: … -->` comment.
- References inside the chapter are `xref`s. References to other entries are plain text
  followed by `<!-- XREF: … -->`, as the book's conventions require:
  - Art. 28, Ex. 3 (ch1)
  - Art. 36 and Art. 39 (ch2)
  - Art. 53 (ch3)
  - Art. 63 (ch4)
  - Art. 76 (13) and Art. 84 (ch5)
  - Art. 151, Ex. 1 and Art. 152 (ch10)
  - Art. 173, Art. 173, Ex. 3, Art. 176, and Art. 176, 1°, 2°, 3° (ch11)
- Displays: there are 357 numbered equations, each article's run unbroken, plus the
  unnumbered displays. I checked them page by page as I wrote them.
- Pass 3: `./scan validate` is clean. I did not build HTML or PDF; the instructions leave
  that to the worker.

## Renumbered divisions

None. Articles are sections that PreTeXt numbers 12.1–12.12; the printed Art. numbers
181–192 are in comments, as in ch10. The sets "Examples. LI" and "Examples. LII" keep
their printed numerals in their titles.

## Conventions to add

- **The operator ϑ** (Art. 191, PDF 548–549): the symbol for x d/dx = d/dθ is a script
  theta, written `\vartheta`. The survey had flagged this place: the OCR reads the symbol
  as "3".
- **Flexural rigidity 𝔅** (PDF 511, 525): written `\mathfrak{B}`.
- **Sub-case marks "1°."**: written `1<degree/>.`, because validation warns about a bare
  U+00B0. A sub-case paragraph carries an id, `ch12-art-ART-N`, so that "Art. 188, 2°"
  can be an `xref`.
- **Bracketed answers in exercise sets**: kept where the page sets them.
  - When the answer shares a line with the exercise's display, it goes in the same `mrow`
    after `\qquad`.
  - When it ends a line of prose, it goes at the end of the paragraph as `[<m>…</m>]`.
  - When it stands on a line of its own, it is a display of its own.
  - A verbal answer ("[The circles …]") is a paragraph.
  - A large bracket around a fraction is `\left[ … \right]`.
- **Small type**: there is no markup for it. A comment marks where it begins and ends: the
  end of Art. 182 (PDF 514–516) and the last paragraph of Art. 190 (PDF 546). The worked
  examples may also be set a little smaller than the body text; I could not decide that
  from the 150-dpi images, so I did not mark them.
- **"&c." inside math**: written `\text{\&amp;c.}`.

## Misprints kept as printed (each confirmed on a zoom)

- PDF 512, Art. 182: "Integrating (3) with respect to y". The equation integrated is (4).
  The text keeps (3), with a comment.
- PDF 528, LI Ex. 36: `x(dy/dx)` has no exponent, though there is a space before "=" where
  one might have stood (checked at 600 dpi). The printed answer requires (dy/dx)²; I
  checked this by differentiating the answer. Kept without the exponent, with a comment.
  **A reviewer should decide** whether to supply the ² as a figure broken in the print.
- PDF 540, Art. 189 (13): `(B_0 + B_1 + B_2x^2 + …)`, with no x after B₁, although the line
  above has B₁x. Kept, with a comment.
- PDF 540: "by Art. 188, 2°.," is printed with both a stop and a comma. Kept.
- PDF 552, Art. 192, Ex. 4: "as in (12) Their values": no full stop after (12). Kept, with a
  comment.
- PDF 553: "the quantities −a/A, −B/b". The quantity elsewhere is −b/B. Kept, with a comment.
- PDF 554, Art. 192 (26), second row: "G₂′ sin p₁t" (G₁′ is expected) and "G₂′ cos p₂t"
  (sin is expected). Kept, with a comment.
- PDF 554, (29): "y = G cos pt + G′ cos pt" (sin is expected). Kept.
- PDF 555, (38): "x = F cos(nt+ε), Y = G sin(nt+ε)", with a capital Y. Kept.

## Faint or broken marks (kept at their sensible reading)

- PDF 513, (8): a speck by the "=" sign; read as "=".
- PDF 526, LI Ex. 13: a speck above "="; read as "=" (the printed answer fits "= 1").
- PDF 534, Art. 187 (11): the "e" of He^{λx} is broken. Read as e, with a comment.

## For the reviewer: readings that change the mathematics

- **PDF 557, LII Ex. 14**: the right-hand side prints as an upright, crossed glyph like Θ
  or θ (zoom `p557c.png`). It is not the book's italic θ, and an equation in y alone with
  the printed answer (A + Bx)e^{2x} + Ce^{−x} needs 0. I transcribed **0**, with a comment.
  Please confirm.
- **α or a.** I settled each case by the glyph shape on the zooms. Where the shape is close
  I also took the pairing with β into account, so please check these:
  - Greek α in the answers of LI Ex. 7, 13–16, 21, 22, 32–34 and 36 (PDF 525–528).
  - Greek α in LII Ex. 17, 18, 41 and 43 (PDF 557–560).
  - Greek α in Art. 183 Ex. 1 and Art. 184 Ex. 3 (PDF 517, 521): "x − α" with β.
  - Latin a in Art. 182 (20), (23) (PDF 514–515), "x = a cos(√μ t + ε)". The text there
    names "a and ε" as amplitude and epoch.
  - In Art. 182 (10)–(13) (PDF 513) the zoom clearly shows α, with Latin a in m = √a.
  - In Art. 187 (2), (3) and Art. 190 (PDF 534, 543), α and the coefficient a are clearly
    distinct.
- **PDF 515, Ex. 2 (29)**: printed without a minus sign. That is as printed.

## Judgments

- I took each worked example to end at the next "Ex." or at the next paragraph that
  returns to general theory:
  - Art. 183: after (14), "The equation (1) may also be reduced …" is general text.
  - Art. 186 Ex. 3 runs to the end of the article.
  - Art. 187 Ex. 3 ends at "die out as t increases".
  - Art. 192 Ex. 4 and Ex. 5 run to their ends.
- A footnote mark printed after an equation number ("(22)*,", PDF 545) cannot go inside
  math. The `fn` follows the `md`, with a comment saying where the mark stands (as in ch10).
- Brace-grouped pairs of equations sharing one number are a single `mrow` with
  `\left.\begin{array}…\right\}`. Any punctuation after the number goes inside the
  mathematics.
- "the preceding Art." on PDF 534 is an `xref` to ch12-art-186 with the text "Art.", as ch10
  does for the same phrase.
