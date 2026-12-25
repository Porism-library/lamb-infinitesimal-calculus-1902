# Manifest: Chapter IX, Special Curves (ch9)

Printed pp. 332–393, PDF 352–413. Begins with the heading "CHAPTER IX. / SPECIAL CURVES."
on PDF 352 (lower half of the page); ends at Examples XLIII, Ex. 28, on PDF 413. Ch. X
begins on a new page (PDF 414).

## 1. Front matter

None (a chapter). Title as printed: "Special Curves" (small capitals on the page),
written in title case as the other chapters are.

## 2. Divisions

Root `chapter xml:id="ch9"`. Each numbered article is a `section` (PreTeXt numbers it 9.1,
9.2, …; the printed number is in an `<!-- Original: Art. N -->` comment). Exercise sets are
`exercises` divisions between articles.

| printed | title | page (PDF) | element | xml:id |
|---|---|---|---|---|
| Art. 133 | Algebraic Curves with an Axis of Symmetry | 332 (352) | section | ch9-art-133 |
| Examples XL | | 339 (359) | exercises | ch9-examples-xl |
| Art. 134 | Transcendental Curves; Catenary, Tractrix | 342 (362) | section | ch9-art-134 |
| Art. 135 | Lissajous' Curves | 344 (364) | section | ch9-art-135 |
| Art. 136 | The Cycloid | 347 (367) | section | ch9-art-136 |
| Art. 137 | Epicycloids and Hypocycloids | 350 (370) | section | ch9-art-137 |
| Art. 138 | Special Cases | 354 (374) | section | ch9-art-138 |
| Art. 139 | Superposition of Circular Motions. Epicyclics | 359 (379) | section | ch9-art-139 |
| Examples XLI | | 363 (383) | exercises | ch9-examples-xli |
| Art. 140 | Curves referred to Polar Coordinates. The Spirals | 366 (386) | section | ch9-art-140 |
| Art. 141 | The Limaçon, and Cardioid | 368 (388) | section | ch9-art-141 |
| Art. 142 | The curves r^n = a^n cos nθ | 370 (390) | section | ch9-art-142 |
| Art. 143 | Tangential-Polar Equation | 371 (391) | section | ch9-art-143 |
| Examples XLII | | 373 (393) | exercises | ch9-examples-xlii |
| Art. 144 | Associated Curves. Similarity | 376 (396) | section | ch9-art-144 |
| Art. 145 | Inversion | 378 (398) | section | ch9-art-145 |
| Art. 146 | Mechanical Inversion | 380 (400) | section | ch9-art-146 |
| Art. 147 | Pedal Curves | 382 (402) | section | ch9-art-147 |
| Art. 148 | Reciprocal Polars | 384 (404) | section | ch9-art-148 |
| Art. 149 | Bipolar Coordinates | 386 (406) | section | ch9-art-149 |
| Examples XLIII | | 390 (410) | exercises | ch9-examples-xliii |

Inside Art. 146 the two run-in italic heads "1°. Peaucellier's Linkage." and
"2°. Hart's Linkage." are titled `paragraphs` (`ch9-art-146-peaucellier`,
`ch9-art-146-hart`). The "1°.", "2°.", "3°." cases of Arts. 138 and 140 are plain
paragraphs beginning with the label (`<degree/>`).

## 3. Numbered items

- Equations: numbered (1), (2), … afresh in each article. Each is an `mrow` with
  `number="yes"`, `xml:id` `ch9-eq-ART-N`, with `<!-- Original: (N) -->` before it.
  168 numbered rows. The numbering of Art. 138 runs on through its examples ((3)–(11));
  that of Art. 143 through its examples ((5)–(24)); likewise Arts. 135, 139, 147, 148, 149.
- Worked examples "Ex. N." inside articles: `example`, `xml:id` `ch9-ex-ART-N`.
  Titled where the heading is a name (Art. 138 Ex. 1 "The 'cardioid.'", Ex. 4 "The
  'four-cusped hypocycloid.'", Art. 149 Ex. 4 "The magnetic curves."); where it is a
  statement (Art. 138 Exx. 2, 3; Arts. 144, 145, 148, 149) it is the first paragraph.
- Exercises: `exercise`, `xml:id` `ch9-xl-N`, `ch9-xli-N`, `ch9-xlii-N`, `ch9-xliii-N`
  (20, 24, 27, 28 exercises).
- Figures 74–113 (40): `figure`, `xml:id` `ch9-fig-N`, image `ch9-figure-N`, empty
  `caption` (the book prints only "Fig. N."). Figs. 78–79 share an outer figure
  (`ch9-figs-78-79`, a `sidebyside`), Figs. 96–99 one (`ch9-figs-96-99`, an `sbsgroup` of
  two rows), as on the page.
- Footnotes: `ch9-fn-335`, `-346`, `-350`, `-353`, `-360`, `-361` (named by printed page).

## 4. Numbering scheme

Book numbering (chapter-prefixed), set by the book's publication file; printed article,
equation and figure numbers kept in comments.

## 5. Macros and notation

No new macros. `\lessgtr` for the stacked ≶ (PDF 383, 409, 411); `\sim` for the
"difference" sign (PDF 401, 407); `\epsilon` for the lunate epsilon of Lissajous'
curves; `\operatorname{sech}` (as ch10).

## 6. Bibliography

None. Two works cited in footnotes, marked `pubtitle`: Proctor, *Treatise on the Cycloid,
etc.* (1878), PDF 370; Newton, *Principia*, PDF 373.

## 7. Figures

All 40 cropped by hand from the 150-dpi page images (`./scan crop`, box = pixels × 0.48).
Fig. 85 (PDF 369) is printed sideways on a page of its own; the crop keeps the page's
orientation. Fig. 106 (PDF 400) is two diagrams under one label, kept as one image.

## 8. Render risks

`\lessgtr`, `\mp`, `\sim`, `\angle`; aligned-in-brace displays (`\left.\begin{aligned}…\right\}`).

## 9. Unreadable

Nothing unreadable.

## 10. Looks wrong in the original

See notes.md.

## 11. Judgments

See notes.md.
