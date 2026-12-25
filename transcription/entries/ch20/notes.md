# Notes: ch20, Chapter XX. Properties of the digits of numbers

## What was done

- Pass 1: read the OCR (`./scan pagetext 471 483`) and every page image (PDF 471–483). The manifest is in `manifest.md`.
- Pass 2: transcribed the whole chapter into `source/entries/ch20.ptx`, from the heading on PDF 471 to the last line on PDF 483 (the Author index begins on PDF 485). Every paragraph with mathematics, and every footnote block, was read on a 250–600 dpi zoom (`zoom/`). The prose comes from the OCR, corrected against the zooms.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Counts in the file: 145 `fn` (144 numbered and one asterisk note), which matches the printed footnote lists page by page. There are 17 `md`, which matches the displays counted on each page (472: 2, 474: 2, 475: 2, 476: 1, 477: 2, 479: 3, 480: 4, 481: 1). There are 13 page comments, from 453 (PDF 471) to 465 (PDF 483).

Footnotes follow ch18's scheme. Each reference note is an `fn` at the mark printed with it, preceded by `<!-- Original: footnote N -->`. A later mention of the same number in this chapter is an `xref` to that `fn`, showing the superscript: 1b, 2, 6, 7, 12, 15 (three times), 18, 19, 21, 26, 39. The mention "[Laisant¹⁸]" on p. 454 points forward to footnote 18.

## Cross-references to other entries

- "Suchanek⁸⁰ of Ch. XIII" (p. 459, PDF 477). The page clearly prints 80. In ch13's file, footnote 80 is D. von Sterneck, and Suchanek, the one about tables of primes to base 2, is footnote 79. **Reviewer:** I kept the printed "80" as link text and pointed the `xref` at `ch13-fn-79`, with a comment. Please confirm that ch13's 79 is right on its scan.
- "Ch. XIII" is an `xref` to `ch13`, and "Ch. XIX" (p. 462, PDF 480) is an `xref` to `ch19`.

## Looks wrong in the original (kept as printed, confirmed on zooms)

- PDF 471, fn 1d: "Quset. 953".
- PDF 473, fn 8a: "Nouv. Ann. Math., 4 1845": no comma after 4.
- PDF 481: "Pairs of cubes 3³, 6⁶ and 375³, 387³". The exponent 6 is clear at 487 dpi; 6³ is meant (digit sum 9 = 3²).
- PDF 478, fn 43c and 45c: "Ibid," with no full stop (kept).
- PDF 473, fn 10a: "Proprieta" with no accent (kept).

## Faint or broken marks (kept at the sensible reading, with a comment)

- PDF 473, fn 12: "121–8": the dash is printed broken, like "=".
- Raised final stops after displays or formulas (p. 457 d'Ocagne's second display, p. 458 Aiyar's formula, p. 461 Calvitti's G and Andreini's display) are written as full stops.
- PDF 473: a pencil stroke after "9…90…0." is a reader's mark. PDF 481: a speck after "r−1." is not printed text. PDF 482: a speck under "no" was ignored.

## Judgments for the reviewer

- **α / a** (by glyph shape, following the conventions file):
  - PDF 473, Cantor: "αa+βb+…, where α=0, 1,…, ā": round α, against italic a.
  - PDF 473, Barillari: "P=αβ…λαβ…λ…" is Greek.
  - PDF 476, Gegenbauer: α₁, α₂, α_λ are all Greek.
  - PDF 476, Strauss: numerators a₁, a₂, a₃ are Latin and denominators α are Greek; "(a₁<α₁, a₂<α₂, …)"; "the a's", "the a_i" are Latin.
  - PDF 479, Andreini: "α·2^r·5^u", "β·2^s·5^v".
- PDF 473, Bianchi: the multiplications "8.1111111", "8.9⁶.1" are printed with low (baseline) dots and kept as "." inside the math. Elsewhere the chapter uses a raised dot (·), written `\cdot`.
- PDF 477, Hayashi's two-line display: the lines are set flush with each other, so they are aligned at the left with `\amp`.
- PDF 478 (p. 460): Piccioli's subscripts are read as a_{i_1}…a_{i_n} and a_{j_1}…a_{j_n}. The subscript letters are in a heavier face on the page.
- PDF 478: ".9̇=1" (dot over the 9) is written `.\dot{9}=1`.
- PDF 482, Burg: the OCR reads "h=9, 4", but the page has "k=9, 4", matching "kN".
- Asterisks before names ("*P. de Sanctis", "*J. J. Osana") are kept as text, as in ch18.
- The asterisk footnote on p. 458 is `ch20-fn-star-458`, following ch18's `ch18-fn-star-416`.
- Page numbers in the text that belong to the cited works (fn 3 "p. 220", Lucas "p. 45", "ibid., p. 195") carry a comment saying so and are not linked.

## Renumbered divisions

None.

## Conventions to add

- A multiplication dot printed on the baseline between numerals (Bianchi, PDF 473) is kept as "." in the math, not changed to `\cdot`. Proposed.
