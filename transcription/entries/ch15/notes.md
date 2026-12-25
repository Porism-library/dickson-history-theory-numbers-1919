# Notes: ch15, Fermat numbers F_n = 2^(2^n) + 1

PDF 393–398 (printed pp. 375–380).

## What was done

- The whole chapter is in `source/entries/ch15.ptx`.
  - It begins at the heading on PDF 393.
  - It ends with "For a remark on F_n, see Cunningham¹⁰¹ of Ch. VII." on PDF 398.
  - The rest of PDF 398 is blank, and ch16 begins on PDF 399.
- Every printed page has a `<!-- page N (PDF M) -->` comment, 6 in all.
  - p. 376 begins in the middle of Canterzani's paragraph.
  - p. 377 begins in the middle of Lucas²²'s paragraph.
- There are no sections, figures or tables.
- There are 10 displays, as counted on the pages: PDF 393: 1, 394: 4, 395: 3, 396: 1, 397: 1, 398: 0. The file has 10 `md`.
  - Only (1) is numbered, as `ch15-eq-1`. Its four mentions, "these numbers (1)", "the numbers (1)" twice and "the series (1)", are xrefs. PreTeXt prints the number as (15.1).
- Footnotes: 1–64 with 11a and 29a, and one asterisk note on PDF 395 (`ch15-fn-star`). That makes 67 `fn`.
- The prose comes from the OCR, checked against 250 dpi zooms of every paragraph and footnote block. Formulas and doubtful marks were read at 600–1200 dpi.
- The chapter title is in sentence case like the other chapters, with the formula as `<m>`. Validation asked for a `shorttitle` (a title with math), so I added `<shorttitle>Fermat numbers</shorttitle>`.
- `./scan validate`: "validation: clean", "references: every one has its target".
- No macros were added, and no assets were made.

## Footnote placement (as in ch10, ch12 and ch13)

- Each fn sits at the first mark printed on the page that carries the note. Every other mention is an xref showing the printed number as a superscript.
- Four notes come before lower numbers in the source:
  - fn 22 is at "See Lucas.²²", at the end of Lucas¹⁸'s paragraph (PDF 394), before Pepin¹⁹.
  - fn 26 is at "Cf. Lucas.²⁶", in Proth's paragraph (PDF 395), before Gelin²⁵.
  - fn 31 is at "(cf. Lucas³¹)", in Landry's paragraph (PDF 395), before Broda³⁰.
  - fn 46 is at "[Cipolla⁴⁶]", in Lucas³⁵'s paragraph (PDF 396), before Scheffler³⁶.
- Forward xrefs:
  - Malvy³⁹ (PDF 394) points to fn 39.
  - Morehead⁵⁸ (PDF 394) points to fn 58.
  - "Landry,²⁹" in fn 19 points to fn 29.
  - "Lucas,³⁵" in fn 31 points to fn 35.
  - "the true ⁴⁴ value" in fn 43 points to fn 44.
- The asterisk note "*Lucas wrote k=2^{α+1} in error…" (PDF 395) is an fn at "the form*", with `<!-- Original: footnote * -->`.

## References to other entries

- "Lucas²⁹ of Ch. XVII" (PDF 394) and "See Lucas⁴⁰ of Ch. XVII" (fn 21, PDF 394): a bare superscript with `<!-- XREF: ch17, footnote N -->`, then an xref to `ch17` for "Ch. XVII".
- "Bisman¹⁴⁸ (of Ch. XIV)" (PDF 397): `<!-- XREF: ch14, footnote 148 -->`, then an xref to `ch14`.
- "Cunningham¹⁰¹ of Ch. VII" (PDF 398): `<!-- XREF: ch7, footnote 101 -->`, then an xref to `ch7`.
- "This subject will be treated under Roots of Unity." (PDF 393): this is not in this volume. It is plain text with `<!-- XREF: a later volume, not in this book ... -->`.
- These page references are to the cited works, not to this book, so they are plain text with a comment:
  - Lucas "(p. 238)", "(p. 292)", PDF 395;
  - Scheffler "(p. 167)", "(pp. 173–8)", "(p. 178)", PDF 396;
  - Carmichael "(p. 65)", PDF 398.

## Kept as printed (each confirmed on a zoom)

- PDF 394: "the square of the preceeding" (Lucas²²).
- PDF 395: fn 29, "Lucas, Amer. Jour. Math. 1, 1878, 292", has no comma after "Math.".
- PDF 395: fn 29 has a lower-case "l'intermédiaire des math.". Fns 39, 41 and 47 print "L'intermédiaire".
- PDF 394 and 395: fn 20 reads "Mélanges math. ast. sc. St. Pétersbourg" and fn 27 reads "Mélanges math. astr. ac. St. Pétersbourg".
- PDF 396: fn 43 prints "2¹³.7.17+1" with baseline periods, not raised dots. It is kept as `2^{13}.7.17+1`.
  - The exponent 13 is confirmed by the shape at 1200 dpi.
  - It also checks by arithmetic: 2¹³·7·17+1 = 974849, Cunningham's second factor of F₁₁.
- PDF 395: fn 28 has "Casopis" with no háček (600 dpi).
- PDF 393: fn 1 has "Pascal, III, 232; IV, 1819, 384" and "42. . .1". The latter is written `42<ellipsis/>1`.
- PDF 394: "Pervusîn", with a circumflex.

## Faint marks (sensible reading kept, with a comment)

- PDF 396: Hurwitz, "an integer q such that, F_{p−1}(q)…". There is a small mark at the baseline after "that", which the OCR also reads as a comma. It is kept as a comma.
- PDF 395: fn 32, "For F₆, p. 329". The subscript is blurred, and is read as 6.

## Judgments for the reviewer

- **α or a, by glyph shape** (round bowl with a flick and no stem, against the Latin a with a rising stem on "if a and b", PDF 393, 600 dpi):
  - PDF 394: in Lucas¹⁸, "if α is the rank", k=α+1 and k=2^{α+1}; in Pepin, α<2^{n−1}, 2^{α+2}q+1 and α+2≦2^{n−2}; in Lucas²², "if α is the rank". All α.
  - PDF 395: α<2^{n−1}, k=α+1, and the asterisk note's 2^{α+1}. All α.
  - PDF 396: Scheffler's F_nF_{n+1}…F_{α−1}=…+2^{2^α−2^n}. The subscript, read at 1200 dpi, has no stem, so it is read as α. Please check this one: it is tiny, and Latin a would make equal sense.
  - Euler's a, b (PDF 393), Broda's a (PDF 395), Gosset's a±bi and Cunningham's a²+b² (PDF 397) are Latin a.
- **PDF 397: 3^{3^n} and 5^{5^n}** (Cunningham⁵³). At 600 dpi the n's top is level with the top of the exponent digit, so it stands raised as a third level. It is written `3^{3^n}`, `5^{5^n}`. Please check it, since the reading 3^{3n} would differ.
- **PDF 394: Pepin's** "new theorem" is set inline in the prose ("For n>1, F_n is a prime if and only if it divides"), not as a separate statement. So it stays prose, not a `theorem`.
- **PDF 395: Proth.** "u_n=3u_{n−1}+1" is read from the image (the OCR has "du").
- **≦ and ≧:** "α+2≦2^{n−2}" (PDF 394) is `\leqq`. "n−m≧2" (PDF 397) is `\geqq`. Every other inequality is a plain < or >, each read on a zoom.
- **PDF 394, Pepin's last display:** k^{2^{2^n−1}}. The −1 is at the level of 2^n (600 dpi).

## Renumbered divisions

None.

## Conventions to add

- A chapter title containing math gets a plain `shorttitle` (here "Fermat numbers"), because validation asks for one.
- A long modulus is written with `\pmod{…}`, the whole printed contents of the parentheses inside: `F_{12}\equiv 0 \pmod{114689=7\cdot 2^{14}+1}`.
