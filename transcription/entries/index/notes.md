# Notes: Index (entry `index`, printed pp. 619–623, PDF 639–643)

## What was done

- Pass 1: read the OCR (`./scan pagetext 639 643`) and each page image; manifest in
  `manifest.md`.
- Pass 2: every column was read from 300-dpi zooms (quarter pages), and the OCR text was used
  only as a check. Doubtful marks were read at 600–1200 dpi. Written to
  `source/entries/index.ptx`. Page comments `<!-- page 619 (PDF 639) -->` to `623 (PDF 643)`,
  plus a comment wherever a right-hand column begins.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Markup

- Each letter group is a `p` holding an unbulleted `ul marker=""`. Sub-entries are nested
  `ul marker=""` lists. An item that has sub-entries holds its text and its nested list in one
  `p` (`<li><p>Heading, 68 <ul>…</ul></p></li>`), since PreTeXt drops text that stands beside a
  nested list (corrected after the first check: 63 such items). Line-end hyphens are joined (transcen-dental, mag-nitudes,
  in-tegration, as-semblage, defi-nite, commuta-tive, dif-ferential, sepa-ration, Mac-laurin's,
  In-finite, Curva-ture, indepen-dent, differentia-tion).
- *see* is `<em>`, and the single-quoted cross-headings are `<sq>`.
- The bracketed head note is "[<em>The numerals refer to the pages.</em>]": the brackets are upright.
- **Page numbers.** All of the index's roughly 450 page numbers are printed as plain text, each
  followed directly by `<!-- XREF: chN, page P (PDF P+20) -->`. The chapter comes from the page
  ranges in `survey.yml`, which have clean boundaries, so no page is shared between two
  chapters. I did not work out the article for each page, so a linking script can go only as
  far as "page P of chapter N". A reviewer may want the smallest numbered division added later.
- The printer's imprint at the foot of p. 623 is the last `p`, in ordinary case (the page has
  small capitals), with a comment.
- No `xml:id` was added inside the entry, and no macros were added.

## Readings to check

- PDF 639, "Calculation of π, 278, 554": the last digit of 278 is worn on its left side. At
  1200 dpi both of its loops are closed, so I read 8 (the OCR agrees). A 3 would be 273.
- PDF 640, Ellipsoid "radii of gyration of, 317, 321. 328": the mark after 321 looks like a
  full stop with only a trace of a tail. I read it as a worn comma (comment in the file).
- PDF 642: "Modulus (in logarithms) 48" and "mass-centre of a 301, 302" print no comma. Both
  were checked at 600 dpi and are kept as printed.
- PDF 643: the imprint has "J. & C. F, CLAY", with a comma after F (600 dpi). Kept as printed.

## Looks wrong in the original (kept as printed)

- PDF 641, Hyperbolic functions: "differentiation of, 93" is set at the same indent as
  "inverse, 48", though it means the inverse functions. I kept it at that level, with a comment.
- PDF 639 and 641: "Bernoulli, lemniscate of, 370, 389" against "Lemniscate of Bernoulli, 370, 383".
- PDF 640 and 641: "Differentiation … of implicit functions, 98, 139, 607" against "Implicit
  functions, differentiation of, 98, 140, 608".
- PDF 639 and 642: "Amsler's planimetre" against "Planimeter". These are two spellings, both printed.

## Judgments

- Headings repeated at the head of a column ("Differentiation of inverse functions", PDF 640
  right; "Integration by substitution", PDF 641 right) are kept as separate top-level entries,
  as printed. I did not merge them into the preceding "Differentiation" / "Integration" entries.
- `\text{Sin}\, x` and `\text{Sin}^{-1} x` (PDF 642) keep the capital S of the index heading.
- Specks in the margins of PDF 642 and 643 (a dash beside "Planimeter", "Spherical surface" and
  "Theory", and a dot on p. 623) are not the book's and are not transcribed.

## Renumbered divisions

None.

## Conventions to add

- **Index.** Each letter group is a `p` with `ul marker=""`, and sub-entries are nested lists,
  placed with the heading's text inside one `p` in the `li`. Every page number is plain text followed by `<!-- XREF: chN, page P (PDF P+20) -->`. A heading
  repeated at the top of a column stays a separate entry. (pp. 619–623 / PDF 639–643)
