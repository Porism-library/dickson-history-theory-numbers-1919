# Notes: ch7, Chapter VII. Primitive roots, binomial congruences

## What was done

- Pass 1: OCR text of PDF 199-240 read with every page image; manifest in `manifest.md`.
- Pass 2: `source/entries/ch7.ptx` written from the chapter heading (head of PDF 199) to the foot of
  PDF 240 (ch8 begins on PDF 241). Prose from the OCR checked against the page images; every formula
  read from zooms (250-300 dpi, and 600-800 dpi for doubtful glyphs and superscripts). A page comment
  `<!-- page N (PDF M) -->` marks the start of each printed page. The markup follows ch1/ch4: each
  footnote is an `fn` at its mark with an `Original: footnote N` comment; later mentions of a number
  are xrefs that show the superscript.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays: I counted the displays on each page against the file. Counts by PDF page:
  199:2, 200:5, 201:1, 202:2, 203:2, 204:2, 205:1, 207:2, 208:3, 210:1, 211:1, 213:1, 215:1,
  218:1, 219:1, 220:1, 222:2, 223:4, 224:4, 225:1, 226:4, 228:3, 229:2, 230:2, 231:3, 232:5, 233:6,
  234:4, 235:2, 236:5, 237:9, 238:8, 239:5. The other pages have none.
- No macros added to `main.ptx`. No figures.

## Cross-references

- Within the chapter, every repeated footnote number is an xref, forward ones included (for example
  Tchebychef 34 on PDF 203, Cunningham 110/135 in fn 23, Lebesgue 174-6 and Bouniakowsky 179 on
  PDF 222). "174-6" and "123-4" are each a single xref to the first footnote, showing the printed
  range.
- Legendre's displays (1)-(3) of PDF 223 are cited later (PDF 224-226, Gauss 157, Lebesgue 13) as
  "(1)", "(2)". These are xrefs to `ch7-eq-binomial-legendre-*`, the nearest preceding (1). Please
  check that Gauss's "congruence (1)" (PDF 225) and Lebesgue's "roots of (1)" (PDF 226) mean that one.
- Into other chapters, as live xrefs (the targets exist): `ch1-fn-108` (fn 45), `ch1-fn-172`,
  `ch4-fn-13a` (fn 201), `ch14-fn-111`, `ch16-fn-4`, `ch16-fn-7`, `ch20-fn-48`. Chapter mentions
  ("Ch. VI", "Ch. VIII", ...) are xrefs to the chapter ids.
- Not yet transcribed, so written as XREF comments: ch3 footnotes 57, 58, 66, 67, 69, 102, 110;
  ch6 footnotes 15, 17, 69; ch8 footnotes 17, 18, 42, 151, 159.
- Outside this book: "Vol. 2, Ch. XII" (Kunerth, PDF 231) and "a later volume" (Schrutka, PDF 239).

## Looks wrong in the original (kept as printed)

- PDF 216, Mertens: the last base in `n≡g_1^{i_1}...q_ρ^{i_ρ}` is printed q (straight tail at 800 dpi),
  where g is meant. Kept, with a comment.
- PDF 226, Erlerus: in the modulus `2^ν p_1^{e_1}...p_μ^{e}` the last exponent is a bare e with no
  subscript. Kept.
- PDF 209, Lebesgue 48: "h+Pz" has a capital P (p is presumably meant). Kept.
- PDF 218, Cunningham 111: "where ξ_1=q^{α_1}η_1" (η_0 is presumably meant on the left). Kept.
- PDF 232, Berger: the second display has a division sign ÷ before the last Σ. Kept, with a comment.
- PDF 206 and 213: Fermat-type numbers printed 2^{2n}+1, with the n level with the 2 at 800 dpi (not
  2^{2^n}). Kept as 2^{2n}. Please look at it: the mathematics wants 2^{2^n}. Contrast PDF 207
  (5^{2^n}) and 214 (2^{2^c}), where the top exponent is clearly raised.

## Judgments for the reviewer

1. **a / α**, settled by glyph shape (conventions rule) at 300-800 dpi:
   - α: Euler's a^α r, x=α+...+ζ (199); the root α in Legendre (200); Gauss's a^α b^β (200); Gauss's
     α=φ(A^a) (201); Poinsot's α^i, α^3=1 (201); Cauchy's a^α b^β c^γ (202); Ivory's t=(p−1)/(2α)
     (202); Dirichlet's indices α, β, γ (203); Cauchy's ω=αβ... (204-5); Arndt's α (206);
     Tchebychef's α, β (206); Oltramare 43 (208); Lebesgue 48 and Cayley (209); Gegenbauer 68 (212);
     Cunningham 111 and Epstein's α_0, α_i, p^α (218); Korkine's q^α, Miller's α (219); Barinaga's α
     (221); Legendre's α (224); Gauss 158, Legendre 159 (225-6); Lebesgue 174 (229); Sancery's α
     (231); Tonelli 195-6 throughout (234); Amici 86 and 199 (234-5); Picou (236); Bachmann's p^α
     (236); Cipolla 217's α, Stasi (239); Cunningham 226's p^α (240).
   - a: everything else (bases, residues, Ivory's a^t, Lebesgue's 2^α a, and so on).
   - **Least certain:** tiny superscripts read as Latin a. These are p^a in Legendre 155 (PDF 224,
     "mod p^a") and da Silva 169a (PDF 228: p^a, p^{a'}, p^{a−1}), and Lebesgue 48 "ν^a" (PDF 200,
     Legendre's n=ν^a ν'^b). Bachmann's p^α (PDF 236) was read as α. The shapes are hard to tell
     apart at this size.
2. **φ open/closed:** Krediet's x^φ (PDF 221) and Cipolla's q^{{φ(n)−M+1}/2} (PDF 237) are printed in
   the open form, so I wrote `\varphi`, with comments. Everything else is closed, written `\phi`
   (convention), including Oltramare's general function φ(x) on PDF 207.
3. **Wronski's "alephs"** (PDF 228, 233) are printed as an italic capital A. I wrote A, not ℵ.
4. **Footnote ***: on PDF 200 ("*This term was introduced later by Gauss.⁷") it is an fn at
   "belongs*". Asterisks before names (*K. Szily, *M. Demeczky, *J. Schumacher, *J. Maximoff, *G. Rados)
   are the book's mark for papers not seen. They are kept as typed asterisks.
5. **Creak 228** (PDF 240): the page gives Creak the same number 228 as the preceding Cunningham. It is
   an xref to fn 228, as printed.
6. **Faint or broken marks** kept at their sensible reading, each with a comment: b^{f/d} with a
   broken stroke (204); p^{n−λ} with a broken minus (206); a speck in "mod" (207); "Frolo\" →
   Frolov (214); a speck over the 1 in −1∓8α (225); 3.2^x printed with the dot on the line (235).
7. **Epsilons** in Tonelli/Amici/Cipolla are printed as lunate ε and written `\epsilon`. Cunningham
   226's p^κ (240) and Zsigmondy 87's k_i (215) were read by shape (κ has no ascender; k has one).
8. **Small-capital roman numerals** in footnotes 160 ("vol. III") and 169 ("Vol. I") are written as
   capitals, with a comment (PreTeXt's `sc` is not allowed there).
9. Section titles are in title case (they are small capitals on the page), as in ch1.

## Conventions to add

- `\varphi` where the page prints the open phi (distinct from Euler's closed φ, `\phi`).
- Small-capital roman numerals in references → plain capitals.
- A printed superscript range of footnotes ("174-6") → one xref to the first footnote, showing the
  printed text.
- Legendre symbols (D/p) printed as parenthesised fractions → `\left(\frac{D}{p}\right)`.

## Renumbered divisions

None.
