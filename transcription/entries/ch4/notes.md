# Notes: ch4, Chapter IV, Derivatives of higher orders

Printed pp. 144–164 = PDF 164–184. File: `source/entries/ch4.ptx`. Figures: `assets/ch4-figure-42` … `-45` (.pdf, .svg).
No macros added to `main.ptx`. `./scan validate`: clean; every reference has its target.

## What was done

- Pass 1: OCR text of PDF 164–184 read beside every page image; manifest in `manifest.md`.
- Pass 2: the whole chapter, from the heading on PDF 164 to the end of Examples XIX on PDF 184. The prose comes from the
  OCR, checked against 300-dpi zooms of every paragraph. Every display was read from zooms, and the doubtful glyphs from
  600-dpi zooms. Four figures cropped from the scan, each crop checked against a zoom of the same box.
- Displays counted page by page against the scan; the counts agree (PDF 164: 6, 165: 17, 166: 15, 167: 7, 168: 11,
  169: 11, 170: 20, 171: 13, 172: 9, 173: 7, 174: 9, 175: 3, 176: 8, 177: 9, 178: 0, 179: 4, 180: 5, 181: 5, 182: 7,
  183: 8, 184: 3).
- Structure follows ch2: articles are `section`s with a `<!-- Original: Art. N -->` comment; "*Ex.* N." is an `example`;
  "EXAMPLES. N." is `exercises` titled "Examples. N"; display numbers are `number="yes"` with the printed label in a
  comment; references to equations in the chapter are `xref text="custom"` with the printed label ("(3)", "63 (20)").
- Small type (e.g. the paragraphs after (3) of Art. 64, PDF 167; Art. 67's examples, PDF 177) is not marked, as in the
  other chapters.

## Checked, kept as printed (true misprints or oddities)

- PDF 173, Art. 66, display after Fig. 42's text: "VA = ½(P'H + PH)". The first term is printed P'H, not P'H'
  (600-dpi zoom). Kept, with a comment.
- PDF 182, Examples XIX: the first exercise has no number. Its first line is indented and begins "Prove that,".
  PreTeXt numbers it 1. A comment records this.
- PDF 167, Art. 64 (7): no punctuation after the display.
- PDF 166, Art. 63 (16): the first row has no comma.

## Faint marks (sensible reading, with a comment in the source)

- PDF 164: the mark after d^ny/dx^n is faint, and is read as a comma (the sentence runs on with "which").
- PDF 168, Art. 64 Ex. 1: "by Art., 63 (20)". The speck after "Art." is not transcribed.
- PDF 179, Art. 68: "tangent at P; and". This is a comma with a speck above it, read as a comma.
- PDF 181, Art. 70: "two roots .of". The speck is not transcribed.

## Judgments a reviewer should check

1. **α against a** (PDF 166, 168, 169), compared on 600-dpi zooms. In Art. 63 Ex. 5 (13)–(19), Art. 64 Ex. 2 (14)–(17)
   and Art. 65 (1)–(2) (the acceleration) the glyph has no stem, so it is α. This agrees with ch2's α for acceleration.
   In Art. 65 Ex. 2, `s = a cos(nt + ε)` has the italic a, with a stem.
2. **Old signs**. PDF 175 prints ≠ as = with a vertical stroke, written `\neq`. PDF 176, Art. 67 (7) prints "not greater
   than" as > with a vertical stroke, written `\ngtr` (≯).
3. **Footnote on the heading "66*."** (PDF 171). PreTeXt allows no footnote in a title, so the note "Arts. 66, 67 can be
   postponed." hangs at the very start of the article's first paragraph, with a comment. The asterisk is not kept in the
   title.
4. **"see p. 159"** (PDF 177, Art. 68): an `xref` to the paragraph `ch4-p-159`. That paragraph begins on p. 158 and
   carries the discussion of the point of inflexion onto p. 159. Fig. 45 (`ch4-fig-45`), on p. 159, would be the other
   choice.
5. **Paragraph after (7), Art. 64** (PDF 167): "It appears that…" starts at the margin with no indent, so it stays in the
   same paragraph as the display.
6. **Art. 69, "It may happen, however, …"** (PDF 181): placed after the close of Ex. 2, as a paragraph of the article,
   because it speaks in general terms.
7. **Exercises with the formula on the line of the text** ("Shew that   y = x²(3 − x)", "The equation   d²s/dt² + …",
   XVIII 26–27, XIX 7, 10, 11, 13). The formula is set apart and centred, so it is written as a display.
8. **Examples XIX 9** (PDF 183): the three "= …" lines are one `md`, with the words "for 0 < x < a; it" and
   "for a < x < b; and" written as `\text` at the left of the rows, as the page lays them out.
9. **Dotted row in Art. 63 (2)** (PDF 165): written as a row of `\cdots` inside the brace group.
10. **Answers in brackets** ("[x = ± a/√3.]") are a paragraph of the statement, as in ch11.
11. **Short radicals**. ±√3 (PDF 180), a/√3 and a√3 (PDF 183): each sign covers the single figure 3. √½ and √(3/2)
    (PDF 182) cover the fraction.
12. **Hyphenation at line ends**: "co-/efficient" becomes "coefficient" (the chapter's spelling), "how-/ever" becomes
    "however", "equi-/distant" becomes "equidistant" (no other occurrence), and "suffi-/cient" and "appli-/cation" are
    joined. "seven-/figure" keeps its hyphen, because "seven-figure" is printed mid-line on the same page; "(r − 1)-/fold"
    keeps it too, because "(r − 2)-fold" is printed mid-line.
13. **"à fortiori"** (PDF 172) is printed with the grave accent, in italic, and kept that way.

## References into other entries (plain text + XREF comment, per conventions.md)

Art. 31 (ch2, PDF 164); Art. 38 (20) (ch2, PDF 166); Art. 33 (ch2, PDF 168, 169, 177); Art. 56 (ch3, PDF 171, 178,
179, 184); Art. 48 (ch3, PDF 172); Art. 47 (ch3, PDF 178); Art. 50 (ch3, PDF 179, 180); Art. 50, Ex. 2 (ch3, PDF 176);
Art. 50, Ex. 4 (ch3, PDF 181); Art. 49 (ch3, PDF 181); Fig. 34, p. 110 (ch3, PDF 179, 181); Fig. 17, p. 31 (ch1,
PDF 180, 181); Fig. 18, p. 34 (ch1, PDF 180). "Chap. XIV" (PDF 174, 181) and "Chap. X" (PDF 175) are `xref`s to the
whole entries `ch14` and `ch10`.

## Renumbered divisions

None.

## Conventions to add

- Old sign "not greater than" (> with a vertical stroke) is written `\ngtr`; = with a vertical stroke is written `\neq`
  (PDF 175, 176).
- Decimals with a raised point in running text and displays are written with a full stop, as in the tables
  (".05429", "10.47"; PDF 177, 182). ch13 already does this.
- A footnote on an article heading (the asterisk of an optional article, "66*.") hangs at the start of the article's
  first paragraph (PDF 171).

## Not done

No HTML or PDF build (left to the worker and reviewer, as instructed).
