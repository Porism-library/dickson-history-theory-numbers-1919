# Notes: ch10, Sum and number of divisors

PDF 297–343 (printed pp. 279–325). PDF 344 (p. 326) is blank.

## What was done

- The whole chapter is transcribed into `source/entries/ch10.ptx`. It runs from the chapter heading (PDF 297) to the last line of PDF 343, which ends with "the divisors ≧m of n." Chapter XI's heading on PDF 345 is not included.
- The chapter has no sections. It is a run of paragraphs; see manifest.md.
- Every printed page begins with `<!-- page N (PDF M) -->`. There are 47 of these, for pp. 279–325.
- All 18 numbered displays are present, as `ch10-eq-1` … `ch10-eq-18`. Every later "(N)" that means one of them is an xref.
- Every footnote on these pages is transcribed: 1–186 with their lettered notes. Footnote 154 is not printed.
- `./scan validate` is clean: "validation: clean", "references: every one has its target".
- No macros were added to `main.ptx`. No assets were made. Zooms are in `transcription/entries/ch10/zoom/`.

## Unsettled

- **Footnote numbers.** PreTeXt numbers `fn` itself, so the rendered marks will not match Dickson's numbers, which include labels such as 15a and 92c and skip 154. The printed number is in each note's id and its `<!-- Original: footnote N -->` comment. This is the same project-wide question raised for ch1.
- **Order of fn 136 and fn 137, PDF 335.** "Landau¹³⁷" is cited inside the bracket "[Piltz,⁵² Landau¹³⁷]" before Franel¹³⁶. Fn 137 therefore sits at that first mark, which places it before fn 136 in the source. "E. Landau¹³⁷" later on the page is an xref.
- **Fn 160, PDF 339.** It ends "…32–9; with Archiv Math. Phys." with no volume, no pages and no period. Nothing of it continues on PDF 340. It is kept as printed, with a comment.
- **Exponents ½ and ⅓, PDF 300**, in "log{(1−x)(1−x²)^{1/2}(1−x³)^{1/3}…}". They are tiny, and are read as the fractions the expansion needs.
- **Fraction ⅛ in Δ'₃(n), PDF 318.** It is tiny, and is read as 1/8.
- **Mark "Busche.¹⁰³" in fn 95, PDF 324.** The mark is blurred: it could be 103 or 108. It is taken as 103, which is Busche's own footnote.
- **Last display of Bouniakowsky, PDF 301.** It is read as the product continued on a second line. There is no fraction bar.

## Kept as printed (looks wrong in the original; all confirmed by zoom)

Each item has a comment at its place in the source, except where noted.

**Mathematics**
- PDF 297: no period after "σ_k(n)".
- PDF 298: Waring's identity "…+x^{b−7}−−…", with a doubled minus.
- PDF 300: "log{1−x)(1−x²)…". The opening parenthesis is missing.
- PDF 303: Liouville's formula "θ(m/D²)Σ'τ(D^{2μ})τ=(m/D²)" (500 dpi).
- PDF 308: Catalan's "…+L_{n−1}=−(n/2)L_n".
- PDF 321: Roberts says "s and p are defined by (2)". They are defined in (1).
- PDF 325: (16) prints ψ in both terms (600 dpi).
- PDF 329: in Glaisher's first theorem of p. 311, the second two-row argument has the upper entry "−d+2", against d+1 and d+3 in the others (433 dpi).
- PDF 331: Lerch¹²² "Σψ(m−ρ−ρn, σ)" on the left, against "m−ρ−σn" on the right (325 dpi).
- PDF 332: the second formula of No. 33 prints ψ in both terms, "ψ(m−α, k+α)−(k+α)ψ(m−α, k+α)" (390 dpi).
- PDF 334: in Rogel's T, the upper limit of the sum is n where the product has ∞ (500 dpi).
- PDF 342: the superior highly composite condition is printed "τ(N₂)/N₂^ε < τ(N)/N^ε ≧ τ(N₁)/N₁^ε" (500 dpi).
- PDF 342: the first sum in Ramanujan's list has the lower limit "=1" with no j (600 dpi).
- PDF 341: Wigert's ψ(x). The relation under the second sum has an extra bar. It is read as the ≦ used elsewhere, with a comment.
- PDF 328: Glaisher's Σ-subscripts "Σ_{n−1−2}", "Σ_{n−1−2−3}" are as printed (no comment; they are Dickson's notation for n−3, n−6).

**Titles and punctuation**
- PDF 313: fn 64a "(6), 2 1881–6 (1884), 215–220 296", with commas missing.
- PDF 338: fn 152 "Sprawozdania Tow. Nank." (433 dpi).
- PDF 337: Voronoï "(pp. 467, 480-514)", printed with a hyphen (390 dpi).
- PDF 341: fn 176 "347-409", and PDF 343, fn 182 "76-92": a short hyphen where other footnotes have an en dash. Kept as a hyphen.

## Judgments for the reviewer

**Letter shapes (a / α), by glyph shape on a zoom**
- PDF 312: Cesàro αμ+r, 1/α …: α.
- PDF 314: "f(z)=α^z−α^{−z}": α.
- PDF 317: Gegenbauer B(x), C(x), D(x), F(x), and "integers α, β, b, n": α (500 dpi).
- PDF 320: A₀(α) and "odd number α is a prime" are α. "σ+a+Σ" and "a≡[…]" are Latin a.
- PDF 325: Hacks's "exact αth powers" is α. In (16) and (17), the sum index is α, and the upper limit and last argument are Latin a.
- PDF 331: Lerch¹²¹ (18) and the three formulas after it: the sum index α, with Latin a in "(a−αm, n)" and "(δ, m; a)". Zeller's Σαψ(m−α, α) is α (278 dpi).
- PDF 332: Lerch's three sums at the top, and ψ'(n, α): α. Schröder's ψ_{rν+s}(α, β), "divisors of α": α (348 dpi).
- PDF 334: Lerch¹³⁰ "χ(k, a)=a[m/a]+…" and Lerch¹³² "m−σa", "ra", "σ>rsa" are Latin a (433 dpi). "Σψ(m−2α, α)" and Rogel's α₁…α_r are α (390 and 325 dpi).
- PDF 340: Landau¹⁶¹ "O(x^α)", "α=(k−1)/(k+1)−σ+ε": α (278 dpi). Gronwall's σ_α, x^α, ζ(α): α.
- PDF 341–342: Ramanujan's "e^{−a(log log N)^{1/2}}", "a a constant", and the exponents a₂, a₃, …, a_p of highly composite N are Latin a (390–453 dpi).
- PDF 342: van der Corput's exponents α₁, α₂, … in m=Πp_i^{α_i}: α.
- PDF 343: Hardy¹⁸¹ "for every positive e, Δ(n)=O(n^{e+1/4})" uses Latin e, not ε. It is kept as e.

**Other symbol readings**
- PDF 304: the subscript in "σ_{ν+t}" is Latin t; the one in "σ_{ν+τ}" is τ.
- PDF 342: Ramanujan's D_v(n) is read with a Latin v in both places.

**Marks and footnotes**
- PDF 299: fn 12 cites "Bouniakowsky¹⁹". Fn 19 is printed later, so the mark is an xref.
- Fn 90 (Pfeiffer) is cited as a definition of O(·): "O(f) is⁹⁰", PDF 309; "O(s) being⁹⁰", PDF 319; "where⁹⁰ O(s)", PDF 336. Also "proved that,⁹⁰" on PDF 341 and 343, and "where⁹⁰" on PDF 341. Each is an xref.
- Forward xrefs, all resolved: fn 84 → 116, fn 91 → 161, fn 105 → 141, fn 145a → 180, Busche on PDF 337 → Bachmann 168, fn 164 → 165.
- Footnote 154 is not printed. 153 is on PDF 338, and 155 is the first note on PDF 339.

**Specks and faint marks (ignored, each with a comment)**
- PDF 298: under "sum".
- PDF 301: a tick between formulas.
- PDF 302: after σ(6).
- PDF 303: under the d of λ(d).
- PDF 319: before "are".
- PDF 327: above σ₅.
- PDF 332: between the first two lines of Lerch's sums.
- PDF 335: left of Landau's first Σ.
- PDF 337: a dot over the e of "thė divisors".
- PDF 341: before Wigert's first inequality.

**Word spacing**
- PDF 304: "thesquare". No space is visible at 400 dpi. It is written "the square", with a comment.
- PDF 315: "thedivisors". A thin space shows at 400 dpi, so it is "the divisors", with a comment.

**Spelling**
- PDF 320: fn 82 "Liège". The 600 dpi zoom shows a grave accent.

**Page references**
- Book pages: "p. 282 above" (PDF 319) → `ch10-eq-7`, and "p. 284 above" (PDF 323) → `ch10-eq-11`.
- Pages of cited works, not of this book, are left unlinked, each with a comment:
  - Radicke "(p. 280)", PDF 309;
  - "(p. 377)", PDF 328;
  - Berger "(pp. 116–125)", PDF 330;
  - Lerch "(p. 8)", PDF 331;
  - Busche "(pp. 244–6)", PDF 333;
  - Kronecker "(pp. 267–8)", "(p. 345)", "(pp. 343–369)", "(p. 374)", PDF 336;
  - Glaisher "(pp. 38–75, 180–2)", "(pp. 183–229)", "(p. 215, p. 223)", PDF 336;
  - Voronoï "(p. 515)", "(pp. 467, 480-514)", PDF 337;
  - Busche "(p. 233)", PDF 337;
  - Glaisher "(pp. 449–467)", PDF 339;
  - Landau "(p. 2223)", PDF 340.

**Cross-entry references**
- "Chapter II", PDF 297: an xref to `ch2`.
- Other chapters' footnotes are the printed mark plus an XREF comment, followed by an xref to the chapter:
  - Ch. V: Cesàro⁵⁷ (PDF 311), Cesàro²¹⁰ (PDF 316), Elliott⁹⁶ (PDF 336);
  - Ch. VIII: Gegenbauer²⁹ (PDF 325);
  - Ch. XI: Hammond⁴³ (PDF 343);
  - Ch. XVIII: Rogel²⁴³ (PDF 343);
  - Ch. XIX: Bachmann²⁰ (fn 50), Bougaief^{59, 62} and Gegenbauer⁶⁰ (PDF 343).
- "Jordan's function [see Ch. V]": an xref to `ch5`.
- "μ(d) as in Chapter XIX" (PDF 341) and "Li(x) as in Ch. XVIII" (PDF 341): xrefs to `ch19` and `ch18`.
- Fn 84, "Fergola²¹ of Ch. XI, Vol. II", is outside this book, so it has a comment only.
- Fn 116, "the chapter on sums of three squares", is in Vol. II: a comment only.

## Renumbered divisions

None. The chapter has no sections or headings below the chapter title, and nothing was renumbered. The displays keep their printed numbers (1)–(18) in Original comments. PreTeXt will render them with chapter-prefixed numbers.

## Conventions to add

- Fraktur letters 𝔉, 𝔊 are `\mathfrak{F}`, `\mathfrak{G}`.
- The Legendre or Jacobi symbol is `\left(\frac{-1}{d}\right)`.
- Binomial coefficients printed in the small two-row form are `\binom`.
- A two-row argument in parentheses or braces (Glaisher's G_n of PDF 328–329) is `\left(\begin{matrix}…\\…\end{matrix}\right)`, with `\amp` between the columns.
- A primed sum with limits, Σ′, is `\mathop{{\sum}'}_{…}^{…}`.
- Multi-column formula arrays are an `md` with `\amp` alignment columns, or `\qquad` separators.
- A footnote range "25–29" is cited as two xrefs, `{}^{25-}` and `{}^{29}`. ch1 used a single `{}^{148\text{–}153}`, so the two entries differ; one form should be chosen book-wide.
- A footnote printed later than its first mention on the same page is placed at that first mention, as fn 137 is here.
