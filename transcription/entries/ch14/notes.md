# Notes: ch14, Methods of factoring

PDF 375–392 (printed pp. 357–374).

## What was done

- The whole chapter is in `source/entries/ch14.ptx`. It runs from the chapter heading (PDF 375) to the last line of PDF 392. Chapter XV begins on PDF 393.
- Every printed page has a `<!-- page N (PDF M) -->` comment: 18 in all.
- There are 8 sections, one for each small-capital heading (see manifest).
- There are 37 displays. They match a count on the page images, page by page (the table is in the manifest).
- There are 2 tables.
- There are 148 footnotes: 136 numbered notes from 1–153 (17 numbers are missing from the printed run), 10 lettered notes (9a, 30a, …, 141a), and two * notes.
- The prose comes from the OCR, checked against zooms at 250–600 dpi. Every formula was read from a zoom.
- `./scan validate`: "validation: clean", "references: every one has its target".
- No macros were added and no assets were made.

## Kept as printed (each confirmed on a zoom)

- PDF 376, Lawrence¹¹: "lmN=(a+T)²−b²" has a capital italic T (300 dpi). It may be a misprint for r, but it is kept as printed, with a comment.
- PDF 378: the footnotes go 22, 23, 25, with no footnote 24. The OCR read the mark as "24", but the zoom shows ²⁵ both at Frenicle de Bessy and on the note. Other gaps in the run: 34–36, 77–79, 95–99, 107–109, 127–128. Each gap has a comment.
- PDF 380, fn 44 "Ibid., 340-6" and PDF 391, fn 144 "… 97-101": neither has a closing full stop.
- PDF 381, fn 56: "Archiv Math Phys." has no full stop after "Math".
- PDF 384, fn 84 "199-216", PDF 389, fn 124 "185-9" and PDF 391, fn 146 "20-76": each is set with a short hyphen rather than an en dash (600 dpi). Each has a comment.
- PDF 384, fn 82: "Casopis" has no háček (600 dpi).
- PDF 385, fn 88: "Archiv." has a full stop, unlike fn 87's "Archiv".
- PDF 389, fn 126: "Educ. Times", where most notes have "Educat."
- PDF 391, footnote *: "N=2^hU … if we take v=u/2=N". The capital U and the chain "v=u/2=N" are as printed. The two equality signs are heavy (worn type) and are read as "=".
- PDF 386, Thielmann: "1/(1+1)=P/M" is transcribed as a plain fraction `\frac{1}{1+1}`, which is how it appears.

## Faint marks (sensible reading kept, with a comment)

- PDF 375: a speck over "the" in "would require the division".
- PDF 376: a speck over the i of "if" (Lawrence).
- PDF 381: a stray mark over "relating" (Grube).
- PDF 392: "is not" is set with a hair space, and the OCR read it as "isnot". It is written "is not", with a comment.
- PDF 376 and 385, fn 6 and fn 94: "3ᵉ Trimestre". This is written "3e" with a comment, as ch1 does.

## Letter shapes, by glyph on zooms

- α (heavy, round bowl), not a:
  - Euler³⁷ and Euler³⁹,⁴⁰, PDF 379–380: "f=αx²+βy²", "αβ", "αx relatively prime to βy".
  - Woodall, PDF 387: the bases of "α^a+β^b+…". The exponents a, b are Latin.
  - Lebon¹⁴⁴, PDF 391: "x^α±x^β±x^γ … (α>β>γ…)".
- Latin a:
  - Tchebychef "x²±ay²" and Legendre "t²+au²", PDF 380–381.
  - Bouniakowsky "x=a", "2^a", PDF 387 (450 dpi).
  - Pocklington "kp^a+1", PDF 388.
- Kausler⁴², PDF 380: "prime v … =v" is italic Latin v, not ν (rounded base).
- Cunningham⁶⁸, PDF 383: "μx^k+νy^k" has Greek μ and ν.
- ρ, not p:
  - Wertheim "ρ≡2a+1−r", PDF 376.
  - Vaes "209·191+ρ, ρ=104, 2ρ+1", PDF 377.
  - Kraitchik "moduli ρ", PDF 377–378.
  - Pepin "x+y=ρz", PDF 382.
  - Gmeiner "b=ω²+ρ", PDF 392.
- Gmeiner, PDF 392: the epsilon is the lunate form, written `\epsilon`.

## Relation signs (each read on a zoom)

- ≦ (`\leqq`) / ≧ (`\geqq`):
  - Grube "D+n²≦4D", PDF 381.
  - Pepin "factor ≦p", PDF 382.
  - Gérardin "x≦15", PDF 383.
  - Thielmann "≦Q/2", PDF 386.
  - Lebon "degrees ≦9", "≦4", PDF 391.
  - Barbette "v≧u≧3", PDF 391.
  - Gmeiner "0≦ε<16", PDF 392.
- ≡:
  - Collins, PDF 375.
  - Wertheim's "ρ≡2a+1−r", PDF 376.
  - Lawrence "2a≡4", PDF 377.
  - Vaes "2r+1≡G", PDF 377.
  - Gérardin "E≡5x²+…", PDF 383.
  - Christie "d≡a−bc", PDF 390.
  - Johnsen's congruence, Speckmann, Dickson and others.
- ± and ∓ are as printed:
  - Euler²⁷ "ac±bd and ad∓bc".
  - Legendre "±D … p²∓D".
  - Thielmann "t±1 … t∓1".
- Every other inequality is a plain < or >.

## Markup choices for the reviewer

- **Continued fractions** (PDF 386, Märcker and Birch). The page sets each partial quotient as 1 over a denominator, with a plus sign on the denominator's line. This is written `\frac{1}{a'+}\,\frac{1}{a''+}\dots`, with the plus inside the denominator, so that it cannot be read as a sum of fractions.
- In Birch's fraction the page prints "a₂+ . . . +a₂+a₁+a₀". This is written `\frac{1}{a_2+}\dots+\frac{1}{a_2+}…`, which keeps the printed "+" after the dots.
- **Proposed convention**: write continued fractions this way throughout the book.
- **Gough's table** (PDF 389) is printed at the foot of p. 371, in the middle of the sentence "insert 1 (the remainder / on dividing f² by 2) …", which goes on to p. 372. A table cannot stand inside a `p`, so it follows the paragraph. There is a comment.
- In the table, "r=1" etc. are in the first row of each block, and the block's second row has an empty first cell (PreTeXt has no row span). "c=5" and "s=4" share one cell, as the page prints them run together.
- **Biddle's three rows** (PDF 390) are a display: an `array` in an `md`, with "(factors 31, 19)." in a last column of the middle row.
- **Range superscript**, Burgwedel "Euler³⁷⁻⁴³" (PDF 383). This is one xref to fn 37 that shows the whole range `{}^{37-43}`. There is a comment. The page's en dash is rendered as a math minus.
- **"See papers 14, 15, 21, 22, 48, 65."** (PDF 388). Each number is an xref (custom text) to that footnote of this chapter.
- **Gauss' ⁴⁸·⁴⁹**: written as two xrefs `{}^{48,}` and `{}^{49}`, following ch1.
- Wertheim (PDF 376): "m=(a+1+n)" at a line end, and "×(a+1−n)" at the start of the next line. This is written `(a+1+n)\times(a+1-n)`.
- PDF 383, Gérardin: "non-residue" is broken at the line end ("non-" / "residue"). The chapter does not use the word elsewhere, so the hyphen is kept.
- PDF 383: "100 000" keeps its space as printed.
- Journal and book titles in the footnotes are `<pubtitle>`, as in ch12. So are *Dictionnaire des Mathématiques* (PDF 376), *L'Intermédiaire des Mathématiciens* (PDF 378) and *Mém. de Math. Allemands* (PDF 389) in the prose. "Ibid." and "i. e." are `<em>`, as printed in italic. "numerus idoneus" and "seriatim" are in roman on the page and are left plain.
- Page references to cited works are plain text: "pp. 232–267", "(p. 559)", "(pp. 501–8)", "(p. 425)", "(§34)", "(§39, p. 208)", "(p. 227)", "(§18, p. 253)", "(pp. 291–2)", "(p. 43)". None of them refers to this book.

## References to other entries

- Fermat³¹⁷, Ch. I (PDF 375): xref to `ch1-fn-317`, plus an xref to `ch1`.
- Mersenne⁶¹ (of Ch. I) (PDF 378): xref to `ch1-fn-61`, plus an xref to `ch1`.
- Hansen⁹⁹, of Ch. XIII (PDF 389): `<!-- XREF: ch13, footnote 99 -->` plus an xref to `ch13`. ch13 is not transcribed yet.
- Möbius^53a of Ch. XIII (PDF 392): `<!-- XREF: ch13, footnote 53a -->` plus an xref to `ch13`.
- Lambert⁶, Ch. VI (PDF 389): `<!-- XREF: ch6, footnote 6 -->` plus an xref to `ch6`. ch6 is not transcribed yet.
- Lucas (Ch. XVII) (PDF 390): xref to `ch17`.
- All other superscript references point to footnotes of this chapter, including forward ones:
  - Dickson's¹¹⁸ on PDF 378;
  - Cunningham⁶⁹ on PDF 380;
  - Meissner¹³⁸ in fn 10, 65, 89, 90;
  - Aubry¹⁴⁷ in fn 113;
  - Nordlund¹¹⁷ in fn 111.

## Renumbered divisions

None.

## Conventions to add

- Continued fractions in the old linear notation: `\frac{1}{a+}\,\frac{1}{b+}\dots` (see above).
- Section headings in small capitals keep the printed capitalisation. This follows ch12's note: "use" is lower case on PDF 387, and "Into" is capitalised on PDF 388.
- A superscript range of footnotes ("³⁷⁻⁴³") is one xref to the first note, showing the whole range.
