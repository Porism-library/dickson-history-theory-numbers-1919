# Notes: ch16, Chapter XVI, Factors of aⁿ ± bⁿ

PDF 399–409 (printed 381–391). File: `source/entries/ch16.ptx`. `./scan validate` is clean, and every
reference has its target.

## What was done

- Pass 1: read every page image with both OCR readings (Tesseract `./scan pagetext`, and the
  library's `transcription/library.txt`, which keeps the right-hand edge that Tesseract
  cut off on the verso pages). Wrote `manifest.md`.
- Pass 2: worked page by page. Prose came from the text layers and was checked against 300-dpi
  zooms of every paragraph. Every formula was read from zooms, at 600 dpi where a/α, an exponent
  or a relation sign needed it. Footnotes follow the book's practice (ch1, ch10, ch12, ch13):
  an `fn` at the first mark of each number, and an `xref` showing the superscript number at
  every other mention.
- Pass 3: `./scan validate`, clean. Displays counted per page against the file; they agree
  (see manifest).

## Structure

- The chapter has no heading at its start. Its one small-capital heading, "Factors of
  Trinomials" (PDF 409), is a titled `paragraphs` block at chapter level, as in ch12. Its title
  is in Title Case as printed in small capitals (ch1 does the same; ch12 asked which is wanted).
- The title contains math, so I added `<shorttitle>Factors of a^n ± b^n</shorttitle>` (plain
  text, as `survey.yml` writes it) to satisfy PreTeXt's title-math-no-shorttitle check.
  **Reviewer:** the plain text "a^n ± b^n" will show wherever PreTeXt uses the short title (the
  running heads, for one). Change it if the book has a better form.
- PDF 405: the item "H. S. Vandiver^56b" is printed without an indent, run on from Kronecker^56a,
  so it is one paragraph with him.
- PDF 405: the list of *Math. Quest. Educ. Times* volumes is in small type. It is set as one
  `p` per printed item (each "Vol." line-group, indented in the original), with a comment saying
  it is small type. No convention yet covers small type.

## Greek or Latin (a / α), settled at 600 dpi on the convention's shape rule

- α: PDF 399 Euler⁵ "a=fⁿ±pα"; PDF 400 Reuschle "a=αb+b₁", α₁, α₂, α(b−1−A), α_{n−1} (but
  x^{Aa} is Latin a); PDF 403 Bang "αp^k+1", "αt+1"; PDF 403 Sylvester⁴⁰ "m=np^α", p^α, p^{α+1}
  (small superscripts, round with no stem); PDF 404 Cunningham–Woodall "2^x10^α", "α≦10",
  "the least α"; PDF 407 Carmichael⁷⁰ (P^{δα}, δα, α(P−R), "α is divisible", "α not dividing")
  and Carmichael⁷⁵ (α, β throughout); PDF 408 Gérardin⁸³'s display, Carmichael⁸⁵.
- Latin a, kept although the Greek letters are nearby: **reviewer, please check.**
  - PDF 407, Carmichael⁷⁵: the exponents in "n=Πp_i^{a_i}", "p₁^{a₁}", "c=mp₁^{a₁}" have a stem,
    unlike the α of "α, β" beside them. Written `a_i`, `a_1`.
  - PDF 408, Fontené⁸¹: p^a, φ(p^a), n/p^a, f_{n/p^a}. Written Latin a, by the stem.
  - PDF 408, Gérardin^85a: "λa⁴−1". Latin a.
- PDF 403 Gianni: p^ν, p^{ν−1} read as ν (nu).

## Other readings a reviewer should check

- PDF 400, Reuschle's display, second line: the exponent printed "x^{Ab n−2}" with n−2 set low
  is read as x^{Ab_{n−2}}, following x^{Aa}, x^{Ab} in the first line. There is a comment in
  the file.
- PDF 403 and 408: φ is printed in two shapes on these pages (the closed ϕ in the text, an
  open φ in exponents). Both are written `\phi`, as the conventions say.
- PDF 407, Miot's display: the closing full stop is printed raised, like a centred dot. Written
  "." (comment in file).
- PDF 406, Dickson⁶⁶: a speck under the line after "a^m−1" before "(m<t)" is ignored (comment
  in file).
- PDF 402: in "polynomials" the a is damaged (it looks like a reversed e). Transcribed
  "polynomials", with a comment.
- Multiplication points printed as full stops on the line (PDF 405 "3³.10¹⁸+1"; PDF 409
  "q.2^q±1", "x.2^x+1", "m.2^k±1", "m.6^k±1") are written `\cdot`, as ch13 writes m·2^k, so
  that they do not read as decimals. Comments in file.

## Kept as printed (no correction)

- PDF 404 fn 52: "N^t=53²(p. 17)" with no space. PDF 407: "α^s−β^s(s<c)" with no space.
- PDF 399 Euler⁵: "if m is a prime ... a factor of a^m−b^m ... is of the form kn+1" is
  transcribed as printed.
- Footnote 73a is printed with the a on the baseline ("73a"); the mark is given as 73a.

## Cross-references

- Within the chapter: every repeated footnote number is an `xref` to its `fn`. "(1)" is an
  `xref` to `ch16-eq-1`. "See papers 28, 28a, 65, 89 above" (PDF 409) are `xref`s to those
  footnotes.
- To other entries (whole chapters): `xref` to ch1, ch6, ch7, ch13, ch14, ch15, ch17.
- Into ch13, which is transcribed: Seelhoff⁷², Morehead⁹⁰, Dines⁹¹ are `xref`s to `ch13-fn-72`,
  `ch13-fn-90`, `ch13-fn-91`.
- Left for the linking script (`<!-- XREF -->`):
  - fn 5 (PDF 399): Euler¹⁵² of Ch. VII → ch7, footnote 152; "Quadratic Residues in Vol. III"
    → outside this book.
  - fn 8 (PDF 399): Henry¹⁴ → ch15, footnote 14 (probably; the note reads "Cf. Ch. XV and
    Henry.¹⁴").
  - fn 44 (PDF 404): Zsigmondy⁷⁸ of Ch. VII → ch7, footnote 78.
  - fn 74 (PDF 407): Dickson^{118–9} of Ch. XIV → ch14, footnotes 118–9.
  - PDF 409: Lawrence¹⁵, Biddle¹⁶, Kraitchik²¹ of Ch. XIV → ch14 footnotes 15, 16, 21; Euler¹¹ of
    Ch. XV → ch15 footnote 11; Dirichlet⁹ of Ch. XVII → ch17 footnote 9.
- Bang^{33, 34} (PDF 404) is two `xref`s, to fn 33 and fn 34.

## Renumbered divisions

None. The display (1) becomes 16.1 under the book's chapter-prefixed numbering (rule 8).

## Conventions to add

- A baseline full stop used as a multiplication point (3³.10¹⁸, m.2^k) is written `\cdot`.
- A plain-text `shorttitle` for a chapter title that contains math: which form? (Here
  "Factors of a^n ± b^n".)
- Small-type lists (here the *Math. Quest. Educ. Times* volume list): no markup, only a comment.
  Should small type be marked?

## Macros

None added.
