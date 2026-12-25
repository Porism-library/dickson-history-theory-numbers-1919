# Notes: ch11, Miscellaneous theorems on divisibility, greatest common divisor, least common multiple

PDF 345–354 (printed pp. 327–336).

## What was done

- The whole chapter is transcribed in `source/entries/ch11.ptx`. It runs from the chapter heading (PDF 345) to the last line of PDF 354 ("… and Kronecker³⁰ of Ch. XIX."). There is nothing of Chapter XII on these pages.
- The two small-capital headings are unnumbered sections, `ch11-section-divisibility` (PDF 345) and `ch11-section-gcd-lcm` (PDF 350). Their titles are in title case, as ch1 did.
- Every printed page begins with `<!-- page N (PDF M) -->`: ten comments, pp. 327–336.
- Footnotes: all 75 printed notes are present: 1–28 and 33–68 with the lettered notes, plus the starred note on PDF 348. Each is an `fn` at its first mark, with an `<!-- Original: footnote N -->` comment. Every later mark is an xref showing the printed number as a superscript (the ch1/ch10 pattern).
- Displays: 31 `md`, matching the page-by-page count (345: 3, 346: 4, 347: 6, 348: 3, 349: 3, 350: 0, 351: 2, 352: 3, 353: 4, 354: 3). The printed (1) and (2) have `number="yes"` (ch11-eq-1, ch11-eq-2). Every reference to them is an xref with the printed label.
- Prose was taken from the OCR and checked against zooms. Every formula was read from zooms (250–300 dpi, and 600–900 dpi where a glyph was in doubt).
- `./scan validate`: "validation: clean", "references: every one has its target".
- No macros were added, no assets were made, and `main.ptx` is unchanged. Zooms are in `transcription/entries/ch11/zoom/`.

## Cross-references

- Into ch10 (already transcribed), as direct xrefs:
  - (12) of Ch. X → `ch10-eq-12` (PDF 346)
  - Gegenbauer⁷²,⁷⁹ → `ch10-fn-72`, `ch10-fn-79` (fn 10)
  - Gegenbauer⁷⁹ → `ch10-fn-79` (fn 15)
  - Pfeiffer⁹⁰ → `ch10-fn-90` (PDF 349)
  - Cesàro⁶¹ → `ch10-fn-61` (PDF 354)
- With XREF comments, since those entries are not yet transcribed:
  - Bougaief¹⁶ of Ch. XIX (starred fn, PDF 348)
  - Rogel²⁴³ of Ch. XVIII (fn 22a)
  - Lamé¹¹ et seq. in Ch. XVII (PDF 350)
  - Borel and Drach¹⁸⁰ of Ch. III (fn 48)
  - papers 33–88, 215–6, 223 of Ch. V (PDF 354)
  - Kronecker³⁰ of Ch. XIX (PDF 354)
- Whole chapters are xrefs to `ch3`, `ch5`, `ch10`, `ch11`, `ch17`, `ch18` and `ch19`. "Merten's function μ (Ch. XIX)" is one of them.
- Forward marks inside the chapter: "Hensel⁴⁴ and Borel.⁴⁸" (PDF 351) are xrefs to fns 44 and 48 on PDF 352.
- ch10 already cites "Hammond⁴³ of Ch. XI" with an XREF comment. That target is now `ch11-fn-43`.

## Renumbered divisions

None. The two sections are unnumbered in print, and PreTeXt numbers them 11.1 and 11.2. Nothing in the book refers to them.

## Kept as printed (looks wrong in the original; all confirmed on zooms)

- **Fn 4, PDF 345:** "Jour. für. Math.", with a period after für. A comment marks it.
- **Footnotes 29–32 are not printed, PDF 350:** fn 28 is followed directly by fn 33. A comment marks the place.
- **Fn 36, PDF 350:** "…et nat. 8), 1857 305–329", with no comma after 1857.
- **Fn 43, PDF 351:** "Messenger Math. 24 1894–5 17–19.", with no commas. A comment marks it.
- **Fn 50, PDF 353:** "27. 1902", with a period. A comment marks it. Also fn 52: "5, II 1903", with no comma (no comment).
- **Neuberg, PDF 351:** "the probability … is k=φ(N) or k/(N−1)". This is odd as a probability, but it is what the page prints.
- **Polignac's display, PDF 354:** "(a, b)·(λ, μ).(…).(…)". The first dot is raised and the other two are on the line. A comment marks it.
- **Spelling as printed:** "Merten's function" and "Merten's Vorlesungen" (PDF 347, 353), "de Jough" (PDF 353), "Wijthoff" (PDF 354).

## Judgments for the reviewer

**Symbol readings**
- **R(α)=α−[α], PDF 347** (Gegenbauer¹²). At 600 dpi, the brackets round the last α have very short arms and look almost like vertical bars, |α|. I read them as the integral-part brackets [α], which make R(α) the fractional part, as the formulas need. **This changes the mathematics if wrong; please check.** A comment marks it.
- **Q_r(z), PDF 350**, top line (Rogel^22a). At 600 dpi the subscript looks like a Latin r (a stem with an arm), not λ, although Q_λ is used on the page before. It is kept as Q_r, with a comment.
- **Willaert's f(n)=aA^{an}+P(n), PDF 354.** At 900 dpi the first letter of the exponent looks like the Latin a of the coefficient, not α. It is very small. A comment marks it.
- **ν (nu), not v:** in ν(x) (PDF 348), in Axer's χ^{λ,ν} with "νth power" and "ν≧2" (PDF 349), and in the product index ν (PDF 349).
- **The φ in Dirichlet's integral, PDF 345,** is written `\phi`, following the book's convention for the closed φ glyph.
- **ε in Hacks's formula, PDF 351,** is the lunate form, written `\epsilon`.

**α against a (by glyph shape on zooms, compared with the narrow Latin a with a stem in "(a, b)", PDF 346)**
- α:
  - Dirichlet's proper fraction α and every α in his two displays (PDF 345)
  - Zeller's sums (PDF 346)
  - Gegenbauer's t_α(n), "divisible by α", "αth power" (PDF 347)
  - R(α), the condition display's α, β (PDF 347)
  - α(x), α(y) (PDF 347)
  - Birkeland's prime α (PDF 349)
  - Hammond's exponents α (PDF 351, 352)
  - Mertens's solutions α, α_i (PDF 352)
  - Darbi's α=(a, N) (PDF 353)
- Latin a:
  - Birkeland's roots a_1, …, a_m, with (n+αa_1) showing both side by side at 600 dpi (PDF 349)
  - Mertens's a_1, …, a_k (PDF 352)
  - Rothe's a, b, c (PDF 350)
  - Darbi's (a, N) (PDF 353)

**Relation signs (each read on a zoom)**
- Condition display, PDF 347: ≦ then < (600 dpi).
- Kluyver's P(u) ≡ u−[u]−½, PDF 353: three bars (600 dpi).
- Yanney's display, PDF 353: ≧ both times (600 dpi).
- Rogel, PDF 349: p_n^λ ≦ z < p_{n+1}^λ.

**Small fractions:** ½ in Cesàro (PDF 346), ⅔ in Guzel (PDF 349, 600 dpi), ½ in Kluyver (PDF 353) and in Barinaga (PDF 354).

**Footnote marks**
- "Euler's constant.⁸" (PDF 348) is read as 8 and linked to fn 8 (Cesàro).
- "Dirichlet's³ quotients" (PDF 348) is linked to fn 3.
- The starred note on PDF 348 has the id `ch11-fn-star-nu`.
- Fn 51 (de Jough) comes before fn 50a (Pichler) on PDF 353, in the order of their marks.

**Faint or broken letters (sensible reading kept, each with a comment)**
- Fn 24, "Zahlenkunststück", PDF 350: the h prints closed, like a b.
- Fn 36, the second "math.", PDF 350: the same closed h, like a b.

**Markup choices**
- Book titles in the running text are `pubtitle`: Stifel's *Arith. Integra*, Dirichlet's *Zahlentheorie*, Merten's *Vorlesungen über Zahlentheorie*, Bachmann's *Analyt. Zahlentheorie*.
- Stieltjes's "Sur la théorie des nombres" (fn 40) is an `articletitle`.
- Fn 9's quoted title is `<q>`. Dedekind's "Kerne" is `<q>`.
- Line-end hyphenations are joined: "multi-plication" → multiplication, "divi-ding" → dividing, "abbre-viate" → abbreviate.
- The asterisks before Weitbrecht, Moschietti and Verhagen are kept as text characters.

## Conventions to add

- In this chapter, a Latin italic h sometimes prints with a closed bowl, like a b ("Zablen…", "matb."). Read it as h, with a comment.
- An asterisk printed before an author's name (a paper not seen by the author) is kept as a literal "*" at the start of the paragraph.
