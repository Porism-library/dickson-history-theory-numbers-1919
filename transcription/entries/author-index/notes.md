# Notes: Author index (printed pp. 467-483, PDF 485-501)

## What was done

- Read every page image (PDF 485-501) for layout, then read each column from 300-dpi
  zooms (two per column on most pages, a single zoom for short blocks), with 600-dpi
  zooms for doubtful accents and punctuation. The OCR text (`./scan pagetext`) was used
  only as a draft; every name and number was taken from the zooms. Zooms are in
  `zoom/`.
- Wrote `source/entries/author-index.ptx`: the opening paragraph, then 20 titled
  `paragraphs` (one per chapter heading, `author-index-ch1` ... `author-index-ch20`),
  each holding one `ul cols="3"` with one `li` per name, in the printed order (columns
  read top to bottom, left to right). A page comment `<!-- page N (PDF M) -->` marks
  every page start (467-483), inside a list where a page break falls inside one.
- Ranges ("34-36", "265-6") use `<ndash/>`; brackets and parentheses as printed.
- `./scan validate`: clean; every reference has its target.

Rough count: about 2,250 names in 20 lists.

## Judgments for the reviewer

1. **Structure.** Chapter headings are `paragraphs` with titles, not `section`s, so that
   PreTeXt adds no number of its own (none is printed). The blank line the original sets
   between initial letters, and its three-column arrangement, are typography: one
   three-column `ul` per chapter. (PDF 485-501)
2. **Index page numbers are plain text**, not `xref`s. The rule for page references
   ("see p. 18") would turn every one of the ~5,000 numbers into an xref into another
   entry or an XREF comment; an index's numbers are its content, kept as printed. If the
   book wants them linked, that is a later, mechanical job.
3. **Chapter headings not linked.** "Ch. I." etc. name whole chapters (ids `ch1` ...
   `ch20`), but they stand in a heading; an `xref` in a `title` would put a link inside a
   heading and the ToC. Left as text; a reviewer may prefer otherwise.
4. **Heading case.** The headings are in small capitals; transcribed with the large
   capitals as capitals ("Ch. I. Perfect, Multiply Perfect, and Amicable Numbers"), as ch1
   did for its small-capital section heads; final periods dropped (PreTeXt adds one). The
   entry title stays "Author index" (printed "AUTHOR INDEX."), sentence case as the
   other entries' titles.
5. **Mathematics in headings set in small capitals.**
   - Ch. V (PDF 489): the function sign prints as an upright capital Φ, the small-capital
     form of Euler's φ; written `\phi` per conventions.md.
   - Ch. XVI (PDF 498): "A^n ± B^n" in small capitals; written `a^n\pm b^n`, as the
     chapter's own title prints it (PDF 399, italic lowercase).
   - Ch. XVII (PDF 498): "Lucas' U_n, V_n" in small capitals; written `u_n`, `v_n`.
   - Ch. XV (PDF 497): the F of F_n is upright; written plain `F_n`.
6. **Spacing normalized** where the printer squeezed a line: "41(19, 20)" (PDF 486,
   Ozanam), "40(12," (PDF 486, Lucas), "107,110" (PDF 488, Cunningham, Ch. IV) are given a
   normal space.
7. **Short dash** in "317-8" (PDF 494, Jacobi, Ch. X) is printed shorter than the other
   range dashes; written `<ndash/>` like the rest (comment in the file).
8. **Voronoī** (PDF 492, Ch. VIII; PDF 494, Ch. X): the mark over the final i prints as a
   short flat bar (a macron), perhaps a worn breve (Voronoĭ). Kept as ī, with a comment.
   A reviewer may want the breve. "Woronoj" is a separate entry.
9. **Pervusîn** (PDF 498, Ch. XV): the accent prints as a circumflex over (or just left of)
   the i; on PDF 486 the same name is "Pervušin" with a caron on the s. Kept as printed
   (î), with a comment; it may be a displaced caron.
10. **Faint marks kept at their sensible reading**, each with a comment in the file:
    - "Lehmer, 37 (36)" (PDF 485): the closing parenthesis is damaged.
    - "Meissner, 111, 112 (106, 110)" (PDF 488, Ch. IV): the e is worn and looks like c.
    - "Pascal, 337 (338, 342, 344-5)" (PDF 495): the comma after 342 has a speck above
      it and looks like a semicolon.
    - "Gauss ... 193," (PDF 491) and "Jacobi ... 295," (PDF 494) read as commas on 600-dpi
      zooms; "Mersenne ... 18, 20" (PDF 486) likewise.
    - Stray specks (not transcribed): after "Nicholson," and "Nielsen ... (87)" (PDF 488),
      "Sanderson," (PDF 492), "Siebeck, 394" (PDF 499), before "9" in Tartaglia (PDF 486).
11. **Accents that differ between pages are kept as printed**: "Fontés" (acute, PDF 485)
    but "Fontès" (grave, PDF 495, 498); "Pervušin" (PDF 486) / "Pervusîn" (PDF 498);
    "Le Lasseur" / "LeLasseur" (PDF 490); "LeVavasseur" (PDF 487) / "Le Vavasseur"
    (PDF 492, 500); "Vaës" (PDF 486) / "Vaes" (PDF 497); "Palmström" (PDF 488) /
    "Palmstrom" (PDF 501).
12. "Isidorus", "Iodi", "Ibn Sînâ": the capital I of this face looks like l; read as I.
13. "see" in "Fibonacci (see Leonardo)" etc. is roman in the print, so no `em`.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- "Henischiib, 10" (PDF 485); ch1 also prints Henischiib.
- "De Jough, 335" (PDF 494, Ch. XI), probably for De Jongh.
- "Eisentein, 376" (PDF 497, Ch. XV), for Eisenstein.
- Missing commas: "Oughtred [11]" (PDF 486), "Bernoulli 160 (159, ...)" (PDF 490),
  "Bernoulli (268)" (PDF 493), "Mertens 416-8" (PDF 500).
- Commas before a parenthesis: "Paciuolo, 6, (10, 19)" (PDF 486), "Crelle, 68, 70, 71,
  (72)" (PDF 487), "Mitchell, 98, (86, 87)" (PDF 488), "Legendre, 415, 420, 429, (416,"
  (PDF 500).
- "Zsigmondy, 444-5." (PDF 501) ends with a period, unlike every other entry.

## Unreadable

Nothing.

## Renumbered divisions

None (the chapter lists are unnumbered `paragraphs`, as printed unnumbered).

## Conventions to add

- An index's page numbers are kept as plain text, not linked (judgment 2).
- Mathematics in small-capital headings is written in its ordinary form (lowercase italic
  letters, φ as `\phi`), checked against the chapter's own title where possible
  (judgment 5).
- Spacing squeezed by the printer ("41(19, 20)", "107,110") is normalized.
