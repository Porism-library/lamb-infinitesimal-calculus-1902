# Notes: ch1, Chapter I, Continuity (printed pp. 1–63, PDF 21–83)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md), `transcription/conventions.md`,
  and ch2's file, notes and review, so that ch1 follows the scheme already in the book
  (articles as `section`s, Examples as `exercises`, `Ex.` as `example`, ids `ch1-art-N`, `ch1-eq-N-k`, …).
- Every page read on its 150-dpi image beside `./scan pagetext`; mathematics from the image, with
  300/600-dpi zooms of every dense display, table of numbers, and doubtful glyph
  (`transcription/entries/ch1/zoom/`).
- 25 figures cropped from the scan (`assets/ch1-figure-1` … `25`, pdf + svg), each checked on the crop,
  each with a `description`; captions empty, as the book prints only "Fig. N.".
- `./scan validate`: clean, and every reference has its target.

## Counts in the file (checked against the pages)

- 30 sections (Arts. 1–30), 4 `exercises` (Examples I–IV) with 41 exercises (6, 6, 12, 17).
- 81 numbered display rows = every printed equation number, article by article
  (Art. 1: 2, 2: 3, 3: 4, 5: 1, 6: 12, 7: 3, 9: 5, 15: 1, 17: 13, 18: 5, 19: 11, 20: 3, 22: 5, 23: 8, 26: 1, 29: 4).
- 236 `md` displays; 19 worked examples; 2 theorems; 25 figures; 11 footnotes; 1 table (p. 60).

## Structure decisions (for the reviewer)

- **Small type** (secondary paragraphs, e.g. PDF 21, 32, 41, 74–76) is not marked, as in ch2.
- **Theorems without heading**: the italic statement of Art. 6 (PDF 30, alternating series) and the
  statement opening Art. 10 (PDF 37) are `theorem` blocks (standing rule); the argument after each is
  plain paragraphs (no "Proof" printed).
- **1°, 2°, … statements** in Arts. 13, 27, 29 are roman type, not set as theorems: kept as paragraphs
  beginning `1<degree/>.`, as ch2 does.
- **Where examples end** (judged by sense and spacing): Art. 6, Ex. (PDF 31) takes in the small-type
  paragraph "This series belongs to the 'accidentally' convergent class…"; Art. 9, Ex. 1 (PDF 36) takes in
  "A general investigation … (Arts. 14, 15)"; Art. 14, Ex. 3 (PDF 47–48) runs to "(cf. Art. 52)";
  Art. 28, Ex. 3 (PDF 77) takes in the two "If we write z for e^{-x}…" / "In the same way…" paragraphs.
- **Art. 15, Exs. 1–4** (PDF 49–51) begin with a display after "Ex. N." on the same line; each `example`
  opens with that display.
- **Examples I, 1 and II, 1**: the sub-items (1)…(9) are an `ol marker="(1)"`, each item one display.
- **Displays sharing a line with words** ("Hence if y = φ(x) ……(1)", "A function y = F(x)/f(x) ……(1)",
  "Also, since …(11)") keep the words in `\text{}` inside the row, as printed.
- **Braced groups with one number** (Art. 17 (3), second (5); Art. 19 (1), (2), (5), (7)–(11)) are one row
  `\left.\begin{aligned}…\end{aligned}\right\}`.
- **Footnote marks inside displays**: the † after "(1)" of Art. 19 (PDF 61) and the * after ".43429…" in
  Art. 22 (5) (PDF 68) are hung immediately after the display (a footnote cannot sit in mathematics);
  each has a comment.
- **Footnote on PDF 73** (Art. 25) is printed in two paragraphs with a displayed sequence; joined into one
  `fn` with the sequence inline (comment in the file).
- **The table on PDF 80** (Art. 29) is a bare `tabular` (no number or title in the original), so PreTeXt
  adds no "Table" label.
- **Fig. 24** (PDF 67) is printed sideways; the crop keeps the page's orientation (comment and description
  say so). A redrawing should turn it.
- **Figure placement**: Figs. 2, 8, 23, 25 are printed in the middle of a sentence; the `figure` follows
  the paragraph. Fig. 25 is on p. 53 but placed after the paragraph ending on p. 54.
- **Leader dots and "……"**: equation leaders dropped; the "……" inside Art. 3 (2), (3) and Art. 6 (2), (3)
  ("s₂ = u₁ + u₂, …… s_n = …") is part of the formula and kept as `\dots\dots`.
- Chapter title "Continuity" (printed "CONTINUITY." in capitals). The `main.ptx` comment before the
  include still says "printed pages 5-8" (from the catalog); the entry is pp. 1–63. I may not edit that
  comment.

## Renumbered divisions

PreTeXt cannot keep the article numbers; each article is a section of Chapter 1. References to them
inside ch1 are `xref text="custom"` with the printed words ("Art. 13", "Arts. 14, 15" as two xrefs).

PreTeXt numbers an `exercises` division in the same run as the sections, so (to be confirmed in the
build) the numbers are:

| printed | PreTeXt | xml:id |
|---|---|---|
| Art. 1 … Art. 15 | 1.1 … 1.15 | ch1-art-1 … ch1-art-15 |
| Examples I | 1.16 | ch1-examples-1 |
| Art. 16 … Art. 23 | 1.17 … 1.24 | ch1-art-16 … ch1-art-23 |
| Examples II | 1.25 | ch1-examples-2 |
| Examples III | 1.26 | ch1-examples-3 |
| Art. 24 … Art. 30 | 1.27 … 1.33 | ch1-art-24 … ch1-art-30 |
| Examples IV | 1.34 | ch1-examples-4 |

Equations: `ch1-eq-ART-k` for "Art. ART (k)" (e.g. Art. 17 (12) = `ch1-eq-17-12`, Art. 22 (2) =
`ch1-eq-22-2`, Art. 19 (4) = `ch1-eq-19-4`, Art. 29 (1)–(4) = `ch1-eq-29-1` …). The second, duplicated
"(5)" of Art. 17 is `ch1-eq-17-5-second`. Worked examples `ch1-art-ART-ex-k` (`ch1-art-ART-ex` when
unnumbered). Figures `ch1-fig-K` for Fig. K. Sub-cases "Art. 29, 1°/2°/3°" have no element of their
own; their targets are the equations `ch1-eq-29-1`, `-2`, `-3`, the first display of each case.
References from ch2 (Art. 11, 13, 19 (4), 20, 22, 22 (2), 29 1°–3°, Figs. 7, 18, 19, 21, 22, 24, "p. 34",
"p. 14") can now be linked to these ids.

## References out of the entry (XREF comments)

- Art. 32 (PDF 39) → ch2; Art. 41 (PDF 66) → ch2; Art. 47 (PDF 72) → ch3; Art. 52 (PDF 48) → ch3;
  Art. 98, Ex. 4 (PDF 61, footnote) → ch7.
- Appendix "Tables A, B, C" (PDF 52 footnote), "Table E" (PDF 58, PDF 63 footnote), "Table F" (PDF 66 footnote).
- "Chapter XIII" (PDF 68 footnote) is an `xref` to `ch13` (a whole entry).

## Conventions to add

- **Not greater than** (≯, the > with a stroke; PDF 26, 28, 37): `\ngtr`.
- **Greater or less** (≷, PDF 66): `\gtrless`.
- **Not equal** (=|=, PDF 45): `\neq`, as scans.md says.
- **lim with a condition**: `\lim_{x=a}`, `\lim_{x=\infty}`, as ch2.
- **Raised decimal points** → full stop, also in prose ("1·5" → 1.5, "2·718281830"); grouped digits
  ".000 198 413" written `.000\,198\,413`.
- **Lists of values with a left brace** (PDF 39, 48, 49): `\left\{\begin{array}{ll…}…\end{array}\right.`.
- **Sub-items "(1)", "(2)" of an exercise**: `ol marker="(1)"`, one display per item.
- **Footnote whose mark is printed inside a display**: hang the `fn` right after the `md`, with a comment.
- **"&c." inside mathematics**: `\text{\&c.}`.
- **Root with an index** ("ⁿ√n", PDF 83): `\sqrt[n]{n}`.

## Latin or Greek letters

- α (Greek) in Art. 6 (6) and the following lines (PDF 30): the round α with no foot, unlike the italic
  *a* of |a + b| (PDF 22). Zoom `p30-alpha.png`.
- The pendulum's amplitude α (PDF 42, 600 dpi `p42-alpha2.png`; again PDF 76): Greek α.
- α, β of Art. 20 (PDF 64), Art. 24 (PDF 71) and Art. 27 (PDF 75–76, `p75-alpha2.png`): Greek; on
  PDF 75 the letter in "u = u₁ + α" has the shape of the α beside the β, and PDF 76 says "α and β".
- ψ (Greek) in Examples III, 9 (PDF 70).
- PDF 81, "v is said to be an infinitesimal of the mth order": the first letter of the line looks
  damaged at 300 dpi; at 600 dpi (`p81-u5.png`) it is the italic v. Read v.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 55, Art. 17: the number **(5)** is printed twice, for the expansion of w_n and again for the
  group U_n, V_n, W_n (`p55-eqs.png`). Both are numbered; the second has id `ch1-eq-17-5-second`.
  PreTeXt's numbers are consecutive, so the printed (6)–(12) still fall on the right rows.
- PDF 78, Art. 29, 1°: the compound fraction's upper numerator is printed **y^p − b^q** (should be
  b^p, as in the line above); confirmed at 600 dpi (`p78-bq3.png`). Kept.
- PDF 24, Art. 3, Ex. 1: "the upper limit OA, = 2" and PDF 27 "Π_s/Π'_s, = Σ(PQ)/…", PDF 65
  "Hence x, = √y, is", PDF 79 "…, = −na^{−n−1}, = ma^{m−1}" and PDF 81 "1/ON, = 1/OA": these commas
  before "=" are the book's style, not errors; kept.

## Faint marks read at their sensible value (no question for a person)

- PDF 48, Art. 14, Ex. 3: fifth value of y printed ".0" (a raised point before 0) (`p48-tab.png`); kept as
  ".0", with a comment.
- PDF 48: a speck after "the greatest value of y is ¼." (comment in the file).
- PDF 51, Art. 15, Ex. 3: a short stroke over the "1" of "1 > x > 0" (`p51-ex3.png`); read 1.
- PDF 69, Examples II, 4: a speck under the "=" of "cosh ½ = 1.1276260" (`p69-num.png`); read "=".
- PDF 79: specks beside "PN" and over the second "=" of the tan θ line (`p79-eq2.png`); read "=".
- PDF 29: a speck above the fraction in "sin (2n+1)/2 π"; not a character.

## Unreadable

Nothing.
