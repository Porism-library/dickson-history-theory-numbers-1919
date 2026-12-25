# Notes: ch3, Fermat's and Wilson's theorems, generalizations and converses; symmetric functions of 1, 2, ..., p−1 modulo p

PDF 77–121 (printed pp. 59–103).

## What was done

**Scope.** The whole chapter is in `source/entries/ch3.ptx`. It runs from the chapter heading on PDF 77 to the last line of PDF 121. PDF 122 is blank, and chapter IV begins on PDF 123.

**Method**
- Every page image was read once for layout.
- Every display, and every paragraph with dense inline mathematics, was zoomed (250–300 dpi).
- Tiny superscripts and doubtful glyphs were zoomed at 450–600 dpi.
- Prose comes from the OCR, checked against the zooms.

**Structure**
- Six unnumbered sections, as printed in small capitals.
- 180 displays (`md`).
- 274 footnotes: every printed one, 1–314, with letter suffixes and one `*` note.
- 45 page comments, one for each printed page from 59 to 103.

**Validation and changes elsewhere**
- `./scan validate` reports "validation: clean" and "references: every one has its target".
- No macros were added to `main.ptx`. No assets were made.

**Conventions followed**
- `\phi` for Euler's function.
- `\leqq` and `\geqq` for ≦ and ≧.
- `[x]` for the integral part.
- Footnote handling as in ch1, ch10 and ch15. Each footnote is an `fn` at the first mark printed on the page that carries it. Every other mention is an xref showing the printed number as a superscript.
- A baseline multiplication period is `\cdot`, with a comment.

## Numbered displays

PreTeXt numbers them 3.1, 3.2, … The printed labels are in the `Original` comments. References show the printed label.

| printed | PDF | xml:id | notes |
|---|---|---|---|
| (1) | 80 | ch3-eq-1 | |
| (2) | 81 | ch3-eq-2 | |
| (3) | 81 | ch3-eq-3 | |
| (C), (D), (F), (H) | 88 | ch3-eq-gorini-C, -D, -F, -H | Gorini's letter labels, hand-tagged with `\tag{}` |
| (1) | 102 | ch3-eq-gen-1 | printed numbering restarts in this section |
| (2) | 103 | ch3-eq-gen-2 | |
| (1) | 105 | ch3-eq-further-1 | restarts |
| (1) | 108 | ch3-eq-wilson-1 | restarts |

- Because the printed "(1)" occurs four times, PreTeXt's numbers (3.1, 3.4, 3.6, 3.7) differ from the printed labels. A reviewer may prefer hand tags (`\tag{1}`) for the restarted ones. I followed the book rule: `number="yes"` in a book.
- Page references:
  - "(1), page 62 above" (PDF 87) is an xref to ch3-eq-1.
  - "(3), p. 63" (PDF 98) is an xref to ch3-eq-3.
- Grunert's display on PDF 84 contains "[cf. (2)]" inside the mathematics, so it cannot be linked. A comment says so.

## Kept as printed (each zoomed)

**Spelling and punctuation**
- PDF 79: "Let, therefore; a^μ and a^v": a semicolon after "therefore".
- PDF 99: Harris, "α.β…≡±1": a period between α and β.
- PDF 105: "polynominal" (Borel and Drach).
- PDF 118: "by m.²": the period stands before the exponent.
- PDF 121: "1, 1/2, 1/3, .., 1/t": two dots.
- Footnotes:
  - PDF 77, fn 6: "Bolletino".
  - PDF 81, fn 23: "Bossut's Algèbre".
  - PDF 109, fn 203: "Combinationssummen".

**Mathematics**
- PDF 88: Crelle, "but even if n is not of one of these three forms". The sense needs s; the page prints n.
- PDF 88: V/Earnshaw, "if S_r is … then A_0S_i−(−1)^iA_i". The index changes from r to i.
- PDF 101: Scarpis, "(h>2)".
- PDF 105: Moore's determinant prints x_1^{pm−1} with the exponent on one level, beside x_m^{p^{m−1}}. Comment in the source.
- PDF 86: de Paoli, "y^{mp^{n−1}}−1=p^n( )". The parentheses are empty in print.

**Footnote marks**
- PDF 103: "E. Lucas¹⁶⁵, and Pellet¹⁶⁵". Both carry mark 165. The fn is at Lucas, and Pellet's mark is an xref, with a comment.

## Judgments for the reviewer

**Latin or Greek letters (by shape at zoom)**
- PDF 79:
  - "a^μ and a^v, where μ>v": v is Latin. Its shape matches v elsewhere on the page and differs from ν. Read at 600 dpi.
  - In Euler's proof, "an additional positive integer α … α, αx, αx², …": read as α.
- PDF 86, Minding: "α, β, … <A", "αx≡a", "β≠x, α": α and β for the integers; Latin a for the non-residue.
- PDF 87, Brennecke: "2^α", "p^α", "α>2": α.
- PDF 97, Maillet: "m=pα^p, N=α, α^p≡α": α (round, stemless). Worth a second look.
- PDF 99, Miller: "p^a, 2p^a": Latin a (600 dpi).
- PDF 101, Scarpis: "p_i^{α_i}", "2p^λ": α.
- PDF 106: Bauer's "p^α", "α arbitrary", "α=1", and the table entries "p^α, 2p^α, 2^α, 2^αq_1q_2…": read as α. Worth a second look.
- PDF 107:
  - Bauer (fn 192): "m=p^a or 2p^a", "(x^{p−1}−1)^{p^{a−1}}": Latin a (600 dpi).
  - Vandiver: "m=p_1^a…p_k^{a_k}", "t_s=(m/p_s^{a_s})^e": read as Latin a. The shape at 250 dpi is not decisive.
- PDF 111, Gegenbauer: "p=2^τ−1=κρτ+1, q=κτ+1": Greek τ, κ, ρ.
- PDF 112, Cipolla: "F_v=2^{2^v}+1": read as Latin v.
- PDF 113: Waring's s uses α, β, γ as bases and Latin a, b, c, d as exponents.
- PDF 116: d'Ocagne, "α^{(p)} the letter α taken p times": α.

**Footnote marks with two numbers**
- PDF 96: "Bachmann^{129, 143}".
- PDF 107: "Bauer^{186, 192}".
- Both are written as two xrefs, `{}^{129,}` + `{}^{143}`, as in ch1.

**Lambert's "Lucas^{214, 217}" (PDF 110)**
- This is the first printed mark for fns 214 and 217 on their page, so both `fn`s sit there.
- The raised comma between them is `<m>{}^{,}</m>`.
- The later "E. Lucas²¹⁴" and "E. Lucas²¹⁷" on the same page are xrefs.

**Forward and backward references within the chapter**
These are xrefs, shown with the printed superscript:
- fn 1's "Jeans²²⁰";
- "Wilson's¹⁷";
- "Lagrange¹⁸" on PDF 77;
- "Dirichlet,⁴⁰" "Moreau¹²³", "Aubry¹³⁷", "Dirichlet⁸⁶", "Bachmann¹²⁹".

**Other**
- PDF 91: "E. Lottner⁸² … Ibid." and similar "Ibid." footnotes are `<em>`, as printed in italics.
- PDF 82, Waring: "Q=PA¹−B" and "A¹=1+2+…+(r−2)". The mark after A is a raised 1, not a prime, at 390 dpi. Kept as A^1.
- PDF 88, Gorini's `*` note:
  - (H) prints products with baseline periods: "P.15+1.7.11.13=8.11.13.14.2⁴". They are set as `\cdot`, with a comment.
  - Elsewhere in the note the page uses raised dots.
- PDF 113, Eisenstein's display: a small raised mark after the binomial, before "(mod p)", read as a comma. Comment in the source.
- PDF 114, fn 270: "Cf. Wronski¹⁵¹ of Ch. VIII". The superscript is tiny. Read as 151 at 540 dpi; the XREF comment says "probably".
- PDF 121: Meissner's 4×3 table is set beside the text in print. Here it is a display after "the table is shown here.", with a comment.
- PDF 106: Bauer's d/n table is an `array` with the printed double rule after the first column.

## Cross-entry references

**Xrefs to whole chapters**
- ch5 ("Ch. V"), ch7, ch8, ch10, ch11, ch17, ch19, ch4.

**Xrefs to footnotes in transcribed chapters**
- Minetola¹⁶⁶ of Ch. X → `ch10-fn-166`.
- Bouniakowsky³⁶ of Ch. XI → `ch11-fn-36`.
- Lucas³⁹ and Carmichael⁸⁹ of Ch. XVII → `ch17-fn-39`, `ch17-fn-89`.

**XREF comments (targets in chapters not yet transcribed)**
- Cauchy²⁶, Moreau⁹³, Epstein¹¹² of Ch. VII (PDF 104).
- Mitchell⁵⁰ of Ch. V (PDF 105).
- Wronski¹⁵¹ of Ch. VIII (PDF 114).
- Meissner³⁹ of Ch. IV (PDF 119).

## Renumbered divisions

None.

## Conventions to add

- A footnote mark printed with two numbers on one note, where both notes are printed on that page: both `fn`s sit at the mark, joined by `<m>{}^{,}</m>`.
- Hand-lettered display labels ((C), (D), (F), (H)) are `\tag{C}` etc. on an `mrow` with an `xml:id`. References are `xref text="custom"`.
- A chapter whose printed display numbering restarts in a later section: `number="yes"` throughout, with the printed label in the Original comment. A reviewer may wish to fix one book-wide choice here.
