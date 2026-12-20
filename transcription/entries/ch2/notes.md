# Notes: ch2, Chapter II, Derived Functions (printed pp. 64–99, PDF 84–119)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, block-classes.md, numbering.md,
  macros.md, figures.md) and `transcription/conventions.md`.
- Prose from `./scan pagetext`, checked against the images. Mathematics read from the images.
  The supplied close-ups did not cover every page completely (PDF 88, 91, 92 and 93 lost a display or
  more at the foot or in the middle, and PDF 92 has no second part). So from PDF 94 to 119 every page was
  read from two zooms of my own at 300 dpi (top and bottom halves, `zoom/pNNNa.png`, `pNNNb.png`), and the
  parts the close-ups missed on PDF 85, 86, 88, 91, 92, 93 were zoomed separately.
- Five figures cropped (`assets/ch2-figure-26` … `30`), each with a description.
- `./scan validate`: clean, every reference has its target.
- Counts in the file: 16 sections (Arts. 31–46), 8 `exercises` (Examples V–XII), 132 exercises,
  23 examples, 161 numbered equations (equal to the printed numbers, article by article),
  334 `md` displays, 5 figures.

## Structure decisions (for the reviewer)

- **Articles** are `section`s titled with the printed heading. Examples sets are `exercises`
  divisions placed between the sections, where they are printed (the schema accepts this).
  Their titles are "Examples. V" etc. (printed "EXAMPLES. V.", small capitals, final period dropped).
- **Worked examples** "*Ex.* 1." are `example` blocks. Where an example ends was decided by the sense
  and the spacing: e.g. Art. 38, Ex. 2 ends at "see Art. 39." (PDF 97); Art. 37, Ex. 1 takes in the
  sentence "A general proof of this result … is given in Art. 39." (PDF 96); Art. 41, Ex. 1 takes in
  "It is easily proved (putting x = tan θ) that …" (PDF 109); Art. 42, Exs. 1 and 2 take in their
  "Similarly, if …" paragraphs (PDF 110).
- **1°, 2°, …** sub-cases are kept as text at the start of their paragraphs (`1<degree/>.`),
  not as divisions.
- **The rules stated "in words"** (Art. 37, PDF 95–96; Art. 38, PDF 96–97) are plain paragraphs, as printed
  (no heading, no theorem setting).
- **Exercises "Verify the following differentiations"**: the words are the `introduction` of the
  `exercises`; each item, printed as "y = …,  Dy = …" in two columns, is one display
  (`y = … , \qquad Dy = … .`). Items printed over two lines (VII 1, VII 30, VIII 6, VIII 7, IX 13, IX 22)
  are set on one line.
- **Equation numbers**: printed "(1)" restarts in each article; PreTeXt numbers within the chapter.
  References to equations are `xref`s (PreTeXt prints its own number); the printed number is in the
  comment before each `mrow`. Dotted leaders dropped.
- **References to articles** in this chapter: `xref text="custom"` with the printed words
  ("Art. 39", "Arts. 36—38" as two xrefs, "Art. 38 (6)" to the equation). "the next Chapter" (PDF 118)
  is an xref to `ch3`.
- **References into ch1** (Art. 11, 13, 19 (4), 20, 22, 22 (2), 29 1°/2°/3°, Figs. 7, 18 (graph of sin x on
  p. 34), 19, 21, 22, 24) are printed text with `<!-- XREF: … -->`.
- Chapter title stored as "Derived Functions" (the heading is in capitals; the article headings
  capitalise "Derived Function", so title case was chosen). The placeholder had "Derived functions";
  a reviewer may prefer that.

## Renumbered divisions

PreTeXt cannot keep the article numbers. Each article becomes a section of Chapter 2:

| printed | PreTeXt | xml:id |
|---|---|---|
| Art. 31 | 2.1 | ch2-art-31 |
| Art. 32 | 2.2 | ch2-art-32 |
| Art. 33 | 2.3 | ch2-art-33 |
| Art. 34 | 2.4 | ch2-art-34 |
| Art. 35 | 2.5 | ch2-art-35 |
| Art. 36 | 2.6 | ch2-art-36 |
| Art. 37 | 2.7 | ch2-art-37 |
| Art. 38 | 2.8 | ch2-art-38 |
| Art. 39 | 2.9 | ch2-art-39 |
| Art. 40 | 2.10 | ch2-art-40 |
| Art. 41 | 2.11 | ch2-art-41 |
| Art. 42 | 2.12 | ch2-art-42 |
| Art. 43 | 2.13 | ch2-art-43 |
| Art. 44 | 2.14 | ch2-art-44 |
| Art. 45 | 2.15 | ch2-art-45 |
| Art. 46 | 2.16 | ch2-art-46 |

(The exercises divisions, Examples V–XII, sit among them and may take numbers of their own in
PreTeXt's scheme; their ids are ch2-examples-5 … ch2-examples-12.) Equations: `ch2-eq-ART-N` for
"Art. ART (N)"; worked examples `ch2-art-ART-ex-N`, e.g. "Art. 42, Ex. 3" = `ch2-art-42-ex-3`
(referred to from Art. 44, PDF 114).

## Conventions to add

- **Product dot**: printed both on the line ("sin ½h/½h . cos(x + ½h)") and raised ("dy/du · du/dx");
  written `\cdot` everywhere.
- **Surd with parentheses**: "√(x² + a²)" written `\sqrt{(x^2 + a^2)}`, parentheses kept; braces kept too
  (`\sqrt{\{(x+1)(x+2)\}}`).
- **lim with subscript**: "lim_{h=0}" written `\lim_{h=0}` (PreTeXt/LaTeX sets the condition under "lim"
  in displays; the original sets it as a subscript).
- **cosec, sech, cosech**: `\operatorname{cosec}` etc.
- **Degree sign of 1°, 2°** in prose: `<degree/>` (validation asks for it); `0^\circ` in mathematics.
- **Raised decimal point**: "·43429" written `.43429` (as the conventions file does for tables).
- **Small type**: much of the chapter's secondary matter is set in smaller type (e.g. the last two
  paragraphs of Art. 31 on PDF 84, most of Art. 33 on PDF 88–89, the "ambiguity of sign" paragraphs in
  Art. 41, PDF 107). It is not marked in the transcription; the book needs one rule for it.
- **Worked examples**: "*Ex.* N." → `example`, numbered by PreTeXt; printed number in the comment.
- **Exercise sets**: `exercises` titled "Examples. N" (roman numeral), placed among the sections.

## Latin or Greek letters

- The acceleration is α (Greek): Art. 33 (2) and the text after it (PDF 88–89), Examples V 6 (PDF 91),
  Art. 39 (4), (5) (PDF 100). The glyph is the round α of Examples VII 28–31, not the italic *a* of
  "(x + a)" in VII 1. Zoom: `zoom/p88-bottom.png`, `zoom/p89-alpha.png`.
- Examples VII 14 (PDF 103): "sin 2(x − α)" read as α, same shape as the α of VII 31
  (`zoom/p103-ex14.png`, `zoom/p104-De.png`). A reviewer may compare.

## Unreadable

- PDF 115, Examples XI 7: "v² = A + B/…": the denominator is an ink blot (`zoom/p115-ex7.png`).
  Written `\frac{B}{\square}` with an UNREADABLE comment. (The words of the exercise suggest *s*;
  not filled in.)

## Damaged type, read with care

- PDF 104, Art. 40 1°: "½(De^x − De^{−x})": the "e^x" of the first term is broken (`zoom/p104-De2.png`);
  transcribed De^x, with a comment.
- PDF 99, Examples VI 14: the exponent in "sin² x" is worn (2 or 3); read as 2 (`zoom/p99-ex14b.png`).
- PDF 99, Examples VI 5: a speck after "(1 − x)²" is not a character (`zoom/p99-ex5.png`).
- PDF 101, "In particul.r" — the "a" of "particular" is broken; transcribed "particular".
- PDF 111: the exponents in the last display of Art. 43, Ex. are small; read 3/2, 3/2, 1/2, 1/2
  (`zoom/p111-last.png`).

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 107, Art. 41: "an intinite series of values of y" — the page prints "intinite"
  (`zoom/p107-infinite.png`); kept.
- PDF 101, Art. 39 1°: "the formula (2) gives" — the formula applied is (3) (dy/dx = dy/du · du/dx); (2) is
  u = f(x). Kept, as an xref to (2).
- PDF 99, Examples VI 14: "y = sin² x, cos x," — a comma between the factors (`zoom/p99-ex14.png`); kept.
- PDF 111, Art. 43, Ex.: the final display has no closing punctuation; kept.

## Other judgments

- Figures: crops leave out the printed "Fig. N." labels; captions are empty (the original has none
  beyond the label). Widths: Fig. 26 85 %, 27 100 %, 28 72 %, 29 100 %, 30 92 %.
- Fig. 28 occupies all of printed p. 86 (PDF 106) and is placed after the paragraph that ends p. 85.
- Display counts: every display on every page was transcribed as an `md` while reading each page; the
  numbered equations agree with the printed numbers in every article.
- Quotation marks in the text are single ('derived function,') → `<sq>`, with the punctuation inside as
  printed.
