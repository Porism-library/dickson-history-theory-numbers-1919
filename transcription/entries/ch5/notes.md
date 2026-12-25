# Notes: ch5, Euler's φ-function, generalizations, Farey series

PDF 131–176 (printed pp. 113–158).

## What was done

- The whole chapter is in `source/entries/ch5.ptx`, from the heading "CHAPTER V." (PDF 131) to
  the end of PDF 176. Chapter VI starts on PDF 177.
- There are five unnumbered sections with small-capital headings (see manifest.md).
- Every printed page starts with `<!-- page N (PDF M) -->`. There are 46 of them, pp. 113–158.
- Prose comes from the OCR (`./scan pagetext`), checked against the page images. Every formula
  was read from the page image and from zooms at 226–800 dpi.
- Footnotes follow ch1/ch2. Each is an `fn` at its first printed mark, with id `ch5-fn-N` and
  an `<!-- Original: footnote N -->` comment. A later mention is an `xref` with `text="custom"`
  that shows `{}^{N}`. A double citation ("Landau,⁹²·¹¹³") is two xrefs, as in ch1.
- Some footnotes are first marked before the paragraph that carries their name, and each one is
  attached at that first mark:
  - fn 250 and fn 252 are in the Haros sentence (PDF 174);
  - fn 16 (Poinsot) is cited on PDF 131 and is placed at its own paragraph, PDF 135. Its earlier
    mention is an xref.
- The three editorial footnotes marked "*" have ids `ch5-fn-star-144`, `-165` and `-168`. Each
  has an `<!-- Original: footnote * -->` comment.
- No macros were added and no assets were made. There are no figures.
- `./scan validate` reports "validation: clean" and "references: every one has its target".

## Numbered displays

The page prints (1)–(8) and (10)–(14). No (9) is printed anywhere in the chapter: I checked the
one place where the OCR showed "(9)", on PDF 157, and it is OCR noise. Following the book rule,
all of them have `number="yes"`, and PreTeXt numbers them 5.1–5.13. The printed label is in an
`Original` comment. The manifest has the full table.

(7), on PDF 153, is one line holding two formulas. The text cites them as (7₁) and (7₂). Both
citations are xrefs to `ch5-eq-7` with custom text `(7_1)` and `(7_2)`.

## Renumbered divisions

None.

## Page references

"p. 144 of this History" appears in Orlandi (PDF 156), in footnote 172 (PDF 163) and in Carlini
(PDF 171). Each is an `xref text="custom"` to the paragraph `ch5-p-cesaro-144` on PDF 162 (the
Cesàro⁵⁷ paragraph, which gives Σφ(α)=n² and the symbolic form of Thacker's formula).

## References to other entries

- These cite chapters that are already transcribed, and are xrefs straight to footnote ids:
  - ch10: footnotes 50, 56, 61, 72, 111, 120 and 160;
  - ch11: footnotes 42 and 43;
  - ch18: footnotes 243 and 261.
- These cite chapters not yet transcribed, and are written as printed with an
  `<!-- XREF: ... -->` comment:
  - ch6: Goodwyn^{21, 22}, PDF 174;
  - ch7: Cunningham⁹⁵, PDF 158;
  - ch8: Dedekind⁷¹, PDF 158, and Cordone⁹¹ and Sanderson¹¹⁵, PDF 173.
- Whole chapters ("Ch. XIX", "Chapter III", "Ch. X", ...) are xrefs to the chapter ids.

## Unreadable

- **PDF 145, Cesàro⁵⁷:** in the display Σφ(n,j)=Σφ(d)φ(n/–), the denominator of the last
  fraction is not printed. At 600 dpi there is a bar with nothing under it. I supplied *d*, which
  the mathematics and the first formula of the same line force, and kept an `UNREADABLE` comment.
- **PDF 170, footnote 216:** "as did Carmichael.^{??}". The reference number is two blurred blobs,
  even at 800 dpi. It is probably 225 (Carmichael's proof of Zsigmondy's formula for ψ, PDF 173),
  but I did not supply it. There is an `UNREADABLE` comment in its place. **A reviewer should
  look at a better copy.**

## Kept as printed (apparent misprints, each confirmed on a zoom)

- PDF 143, Cantor: the solutions are described as those "of ν₀...ν_ρ=n", but the variables run
  ν₀,...,ν_{ρ−1}.
- PDF 148, Busche: the bound is "< y/r, y′/r". The second denominator is r, not r′. The mark after
  the first y/r reads as a comma at 600 dpi.
- PDF 154, Occhipinti: the divisors are printed "d_{i1},..., d_{α_i}" (the subscript is α_i), while
  the sums use d_{1i}, d_{2i}, ... with upper limits k₁, ..., k_n.
- PDF 157, Fleck: the last term is φ(p^{α−α}), as printed.
- PDF 160, Blind: φ_ν(m) appears on both sides.
- PDF 163, Cesàro¹⁶⁹: the first fraction is n^k/(n+1), whereas the symbolic form has n^k/(k+1).
- PDF 163, Gegenbauer¹⁷⁰: the right-hand sum has the index "n=1" with variable x.
- PDF 165, Schemmel: "Σ n^{α−α′} n^{β−β′} ... Φ_n(δ)=m" has n in both factors.
- PDF 167, Gegenbauer²⁰⁴: "J_k(r)=Σdμ(r/d)" has no exponent k on d (checked at 600 dpi).
- PDF 171, Zsigmondy: "N<m_j," appears before N/γ ≧ m_j > N/(1+γ_j).
- PDF 176, Sierpinski: the limit is printed "lim_{x=∞}".
- PDF 131: the section heading prints a plain "<" in "Integers <n" (checked at 600 dpi), although
  the text says "not exceeding n".
- Asterisks printed before some names ("*A. Minine", PDF 161; "*J. J. Tschistiakow", PDF 169;
  "*A. Brocot", PDF 174) and in "(*ibid., 54, 1881, 160)" on PDF 161 are kept as text.
- Footnote numbers 131–148, 177–189, 194–199 and 227–247 are not printed. Each gap is marked with
  a comment.

## Faint or broken marks, kept at their sensible reading

- PDF 155, Ranum: "factors n₀, ., n_r" has a single dot. It is written n_0, \dots, n_r, with a
  comment.
- PDF 159, Binet: in "n=Ση_i^o" the exponent is printed as an italic o. It is read as 0, with a
  comment.

## Judgments for the reviewer

- **a or α**, decided by the glyph against the conventions file (a has a stem, α is round with a
  flick):
  - α:
    - p. 116 a(kA+α) and the exponents a^{α−1} (PDF 134);
    - binomials (α over k) and 2^{α−1} (PDF 138);
    - α, β "integers ≦ n prime to n" and the Σ1/α^m sums (PDF 145);
    - ρ(α)=α−[α] and Catalan's α(a−1)/a (PDF 148);
    - n=α (MacMahon), Moreau and Jablonski α,...,λ (PDF 149);
    - Weber, Vahlen (PDF 151);
    - Pichler 2^α (PDF 152–153);
    - Elliott's 0≦α≦a (PDF 153);
    - Fleck p^α (PDF 157, checked at 600 dpi);
    - Brennecke α=abc... (PDF 159);
    - Oltramare (−1)^α (PDF 160);
    - Cesàro α, β (PDF 161, 162, 164);
    - Gegenbauer p^{α_i} (PDF 163, 169);
    - Hammond α₀+α₁t+... (PDF 168);
    - Zsigmondy α₁,...,α_s (PDF 171);
    - Sang, Minine and d'Ocagne (PDF 175–176).
  - Latin a:
    - Berger k^{a−2} (PDF 149);
    - Borel and Drach 0, a, 2a (PDF 151);
    - Ranum 2^{a₀} (PDF 155, at 600 dpi);
    - Carmichael p^a (PDF 155);
    - Miller p^a (PDF 156);
    - Lehmer p_i^{a_i} (PDF 171, 172).
  - The ones I am least sure of: Carmichael p^a and Miller p^a (small superscripts), and Lehmer's
    a_i.
- PDF 141: t^τ (tau) in m=p^α q^β...t^τ.
- PDF 174: Brocot's two sets are printed to the right on the line "0/1, 1/0:". I set them as a
  display.
- PDF 166: Story's quotation runs across a display. It is marked with `<lq/>` ... `<rq/>`, because
  `q` cannot hold a display.
- PDF 137: there are a reader's pencil marks (a bracket round two lines). They are not
  transcribed.
- PDF 140 and elsewhere, "g. c. d.", "l. c. m.": spaced as printed.

## Displays per page

Each display on each page was transcribed as an `md`. Consecutive display lines are one `md` with
several `mrow`s. The file has 248 `md` elements.

## Conventions to add

- Editorial footnotes marked "*" have the id `chN-fn-star-PDFPAGE` and the comment
  `<!-- Original: footnote * (an editorial note) -->`.
- A quotation that runs across a display uses `<lq/>` and `<rq/>`.
- An asterisk the page prints before an author's name is kept as a literal "*".
