# Notes: ch19 (Chapter XIX, printed pp. 441–451, PDF 459–469)

## What was done

- Pass 1: read every page image with the OCR beside it; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch19.ptx` from the chapter heading (PDF 459) to the end of p. 451
  (PDF 469). PDF 470 is blank and ch20 begins on PDF 471. Prose is from the OCR, checked against
  the page images. Mathematics is from zooms at 250–600 dpi, which are in `zoom/`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros were added to `main.ptx`. There are no figures.

## Structure

- Two unnumbered sections in small capitals, written as `section`s as in ch1:
  "Inversion; Function μ(n)" (`ch19-section-inversion`, PDF 459) and "Numerical Integrals and
  Derivatives" (`ch19-section-numerical-integrals`, PDF 467).
- The chapter title has `<m>\mu(n)</m>`, with a plain-text `shorttitle`, as in ch16.
- Displays (1), (2), (3) are `number="yes"` (`ch19-eq-1` to `ch19-eq-3`), so PreTeXt prints them as 19.1 to 19.3. References to
  them are xrefs with the printed label.
- Footnotes are `ch19-fn-N` (also 8a, 17a, 29a, 37a, 40a, 56a, 60a, 62a, 62b, and `ch19-fn-star` for
  the asterisk note on PDF 462). The print skips the numbers 45 to 54, so 44 is followed by 55 (PDF 467). This is kept,
  with a comment at the top of the file.
- The short list of texts on PDF 467 ("Proofs of (2) or (3) are given in the following texts") is printed in small type with
  hanging indents. It is a `ul marker=""`.
- Display count per PDF page, the same in the scan and in the file: 459: 5, 460: 8, 461: 5, 462: 7, 463: 6, 464: 7,
  465: 9, 466: 4, 467: 4, 468: 7, 469: 2.

## Readings a reviewer should check

- **α in exponents** (PDF 460 `n=a^α b^β`, `m=Πp^α`, `f(p^α)`, `p^{α−1}`; PDF 462 `p_1^{α_1}…p_ν^{α_ν}`;
  PDF 465 `p^α q^β r^γ`; PDF 466 Fleck's `α_i`; PDF 468 `a^α b^β`, `a^α d`, `n/a^α`; PDF 469 `a^α b^β`).
  These superscripts are tiny. I read them as α because of their round, stemless bowls. Shelly's display on PDF 469 confirms it:
  α/a prints the round numerator α over the stemmed denominator a, and N=a^αb^β just after
  uses the same exponent glyph.
- **α as a variable in Zsigmondy** (PDF 464, "if α ranges over those divisors d", Σ_α f([m/α], N/α, εα)):
  the glyph is round, the same as "indices α, β" on PDF 461. Read as α.
- **Latin a** where the stem is clear: PDF 466 `t=−a√log n` and PDF 468 "primes a≦n".
- **Latin v** in Lémeray, "Let v=Ω(y, u) … ψ_2(u, v) for v" (PDF 465). It has the shape of italic v, unlike the ν of ψ_ν.
- **{m/d}** (PDF 466, Gegenbauer, "x ranges over {m/d}"). Between m and d the page shows only a faint low
  mark, which looks like a comma. I read it as a worn slash, by the sense (residues modulo m/d) and by comparison with the
  worn bar of d|m on the same page. This could be read as {m, d}, which would change the notation, so it should be
  confirmed. There is a comment in the file.
- **d|m** under both sums in Fleck's formulas (PDF 466): the bar is worn to a dot. Read as d|m, with a comment.
- **ψ_4(a, b, ψ_2(c, d))** (PDF 465): the mark after b looks like a semicolon. Read as a comma, with a comment.
- **"gave"** (PDF 465, Elliott): there is a speck under the v. Comment only.
- "Σ" with a limit or index printed beside or below it in running text (`\sum\limits_r`, PDF 462) and Bougaief's
  Σ^n, Σ^{[n/2]} (PDF 468) are written `\sum\nolimits^{n}`, so that the index stays at the right as printed.
- The long display in Fleck's paragraph (PDF 466) is printed on one line. It is set as two `mrow`s so that it fits the page.

## Looks wrong in the original (kept as printed, each with a comment)

- PDF 460: `F(m)=Π{1+f(p)+…+f(p^{α−1})}=Πp^α=m`. The sum that gives p^α ends at f(p^α). I confirmed at 464 dpi
  that the page prints α−1.
- PDF 462: in von Sterneck's `F(m)≡ψ(1)+…+ψ(m)=Σ θ(j)[m/j]`, the lower limit is printed "=1", with no j.
- PDF 462: in Baker's statement, "a_1,…,a_r taken k−r at a time" and the formulas. The book's own asterisk note says
  that k and n are confused here. Nothing was changed.
- PDF 462: Berger, `Σf_1(d)f_2(d)=1` (f_2(δ) is presumably meant). Kept.
- PDF 464: von Sterneck, "if θ(x)≦1" (presumably |θ(x)|≦1). Kept, without comment, because it may be intended.
- PDF 468: the second summation index on the left of Bougaief's second formula is printed `d|^n`, with no denominator. Kept
  with a comment.
- PDF 460, footnote 7: "Nouv. Ann. Math. 16" has no comma. Kept.
- PDF 462: "if d ranges over the divisors of n Σθ(d)=ψ(n)" has no comma after n. Kept.
- PDF 462: "divisible by a_1 …, a_k" has no comma after a_1. Kept.

## Cross-references

- Chapters are xrefs to the entry ids (ch5, ch8, ch10, ch11, ch17, ch18).
- A footnote of another chapter is a superscript followed by `<!-- XREF: chN, footnote K -->`: ch10 fn 69, 50, 160; ch8 fn 71;
  ch5 fn 77, 96, 125, 155, 167; ch11 fn 12, 6; ch17 fn 9, 28; ch18 fn 217. "The zeta function (12) of Ch. X" is
  `(12)<!-- XREF: ch10, (12) -->`.
- "(p. 274)" and "(p. 335)" (PDF 465) are pages of Kronecker's book, and "(pp. 781–830)" (PDF 464) are pages of Mertens'
  paper, so none of them is a reference into this book.

## Renumbered divisions

None.

## Conventions to add

- Σ and Π used as prefix operators ("Σf(d)", "ΠF(m/a)") are written `\sum`, `\prod`. A small index printed under
  Σ in running text is `\sum\limits_r`. An index printed at the upper right is `\sum\nolimits^{n}`.
- The lunate epsilon (ϵ, Cesàro and Zsigmondy, PDF 461, 463) is `\epsilon`.
- An upright capital used as a function name (Meissner's Z, PDF 466) is `\mathrm{Z}`.
- "IIa" (a volume part, Sitzungsber. Wien) is printed with a thin space ("II a"). It is written "IIa".
