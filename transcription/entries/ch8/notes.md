# Notes: ch8, Chapter VIII, Higher congruences (PDF 241–280)

## What was done

- Pass 1: read every page image (PDF 241–280) beside the OCR text; manifest in `manifest.md`.
- Pass 2: transcribed the whole chapter into `source/entries/ch8.ptx`, page by page, prose from the OCR
  checked against the page image, every formula read from zooms (300 dpi; 400–1200 dpi for doubtful
  glyphs). A page comment `<!-- page N (PDF M) -->` stands where each printed page begins.
- Style follows ch1/ch6/ch10: each reference footnote is an `fn` at its first mark, with
  `<!-- Original: footnote N -->`; later mentions of the same number are `xref text="custom"` showing the
  superscript number. Five small-capital headings are `section`s. Numbered displays have
  `number="yes"` and an `Original` comment; references to them are `xref`s with the printed label.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Cross-references to other entries

- `ch10-fn-100` and `ch10-eq-16` (Lerch, relation (16) in Ch. X), PDF 245: xrefs (targets exist).
- `ch16-fn-29` (Sylvester, Ch. XVI), PDF 263: xref.
- Ch. V footnote 200 (Jordan), PDF 270: printed text and `<!-- XREF: ch5, footnote 200 -->`, since
  ch5 is not transcribed yet; "Ch. V" is an xref to `ch5`.
- Ch. VII footnote 169 (Wronski), in footnote 151, PDF 275: `<!-- XREF: ch7, footnote 169 -->`;
  "Ch. VII" is an xref to `ch7`.
- "Ch. XIX" (PDF 258): xref to `ch19`.
- Mentions with no target in this book were left as printed: "the chapter on primitive roots" (PDF 277),
  "the chapter on quadratic reciprocity law" (fn 87), "Vol. 2", "vol. II" (fn 16), "see quadratic
  residues" (PDF 267). "Serret's Algèbre", "(Algèbre, p. 205)", "Maser, p. 627", "p. 101" etc. are page
  references to works cited in the footnotes, not to this book, and are kept as printed text.

## Renumbered divisions

None.

## Looks wrong in the original (kept as printed, each checked on a zoom)

- PDF 253: Jacobi, "where a +3b²≡1": the exponent of a is not printed (a gap, broken type). Supplied as
  a² (forced by the norm of a+b√−3), with an UNREADABLE comment. A reviewer may prefer to leave the gap.
- PDF 264: Mitchell, "of degree less than the degree of (x)": no f before "(x)".
- PDF 267: Guldberg, "Let Δy be of order n ... modulis p, Δy", and the display modulus Δy, where the
  forms were called Ay just above (Dickson's later paragraph on PDF 268 also says "Δy"). Kept Δy.
- PDF 267: display (4) prints d^iy/dx_i (subscript i in the denominator).
- PDF 275: Wronski's (2), first term "(n_1 . . . n_w)_1" with a Latin w (the others have ω).
- PDF 247: display (5) prints a_r z_λ^k (coefficient subscript r, not λ).
- PDF 267/268: Bauer, "p a prime not dividing k, x>1" (italic x) while the modulus is p^α; kept both.
- PDF 256: "(1). 10" in footnote 66 (period for comma).
- PDF 244, 246, 266: page ranges "389-415", "652-72", "247-256" printed with a short hyphen; kept as a
  hyphen with a comment (the rest use en dashes).
- PDF 260: "irreducible trinomials of degree λ are found by decomposing x^ν−g^e" — kept.
- The footnote numbering skips 13–15, 22, 50–59, 121–129, 146–147; noted in comments where the gaps fall.

## Judgments for the reviewer

- Latin a or Greek α, settled by shape (book convention): α in Lagrange's roots α, β, …, ρ, σ and in
  Legendre's and Cauchy's x−α (PDF 241); Hurwitz's exponents α₀…α_r (PDF 249–250); Zsigmondy's index α
  and α_i (PDF 248); Rados's matrix α, α_k (PDF 251); Galois's α (PDF 253); Schönemann's α (PDF 254–256);
  Dedekind's degree α and prime functions α, …, ρ, with φ(A^a)=p^{αa}(1−1/p^α) (PDF 258: A^a and the
  second exponent read as Latin a); Mathieu's α (PDF 259); Le Vavasseur's α_i (PDF 266); Bauer's (t, α),
  p^α (PDF 269); Mirimanoff's and Cailler's α (PDF 273); Escott's roots α (PDF 274; the coefficient a in
  (2) and c=a²−a+2 are Latin); Sanderson's α(y) (PDF 270); Grötzsch's α (PDF 279); Cunningham's (x, α),
  y^α and Pierce's α_i (PDF 280). Latin a kept in Jacobi's a+b√−3, Galois's first term a, Schönemann's
  (x−a)^n, F(a) (PDF 256), Arnoux's criterion "−9a" (PDF 273).
- PDF 268, Bauer's modulus p^α (twice): the small superscript could be a or α; read α by its shape at
  1200 dpi. Uncertain.
- PDF 254, last line: "(p^{νn}−1)th powers" — the second letter of the exponent read as n at 1200 dpi;
  m cannot be ruled out entirely.
- PDF 269, Arnoux: x^{k+p}, x^p−1, "p divides s", "p=s" — a Latin p (descender serif), not ρ.
- PDF 258 and 265: φ in F^{φ(M)}, BA^{φ−1} and {f(x)}^{φ_r(M)} is printed in the open form ϕ, unlike the
  closed φ elsewhere; written `\phi` by the book's convention (a comment marks each place). This means
  the convention's "no second form in use" is not quite true for this chapter.
- PDF 249: Šatunovskij (háček on S) and "Kazanĭ" (breve on i) read on 600-dpi zooms.
- The superscript in footnote 28's "Cf. Gegenbauer.³⁵" read as 35 (600 dpi); it links to fn 35, which
  itself says "Cf. Gegenbauer.²⁸".
- PDF 253: a small mark above F in "Every irreducible function F(x)" taken as a speck (comment).
- Displays printed side by side on one line (e.g. two congruences separated by space) are one `mrow`
  with `\qquad`; displays printed on two lines are two `mrow`s.
- (3') on PDF 244 is hand-labelled `\tag{3'}` (not in the numbered run).

## Conventions to add

- Double moduli "(mod p, α)", "(mod p, P)" are written `\pmod{p, \alpha}`.
- The open-form φ (where it appears, e.g. PDF 258, 265) is also written `\phi`.
- An unprinted footnote number range is recorded in a comment where the gap falls.
