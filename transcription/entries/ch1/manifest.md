# Manifest: ch1, Perfect, multiply perfect, and amicable numbers

Dickson, *History of the Theory of Numbers*, vol. I (1919), chapter I.
Printed pages 3–50 = PDF 21–68. Root `chapter` (`xml:id="ch1"`), file `source/entries/ch1.ptx`.
The chapter heading opens on PDF 21. Chapter II's heading is at the top of PDF 69 and is not part of this entry.

## Divisions

The printed headings are centred small capitals, and none has a number.

| id | printed heading | PDF |
|---|---|---|
| `ch1-section-perfect-abundant-deficient` | Perfect, Abundant, and Deficient Numbers | 21–51 |
| `ch1-paragraphs-expository-perfect` (a `paragraphs` inside the section above) | Additional Papers of a Merely Expository Character | 50–51 |
| `ch1-section-multiply-perfect` | Multiply Perfect Numbers | 51–56 |
| `ch1-section-amicable` | Amicable Numbers | 56–68 |
| `ch1-section-generalizations-amicable` | Generalizations of Amicable Numbers | 68 |

## Numbered items

- Equation (1), PDF 57: Thâbit's `h`, `t`, `s`. It is `<md xml:id="ch1-eq-1" number="yes">`, with `<!-- Original: (1) -->` before it.
  - Every later "(1)" that means this equation is `<xref ref="ch1-eq-1" text="custom">(1)</xref>`. These are on PDF 58, 59, 65, 66, 67.
- Descartes' rules I–V, PDF 53: `<ol marker="I.">`, with li ids `ch1-rule-descartes-1` … `-5`.
- Euler's table of pairs, PDF 63–64. The labels (1)–(61), (α), (β), (γ) are kept as printed text inside the arrays.
  - Dickson's references to them, "(7) in the table below", "(α)" and so on, are plain text with no xref, because the array cells cannot be targets.
- Euler's case labels (1), (1₁)…(1₅), (2), (3), (3₁)…(3₄), (4), (5), (5₁)…(5₃) are run-in text: `<m>(1_1)</m>`.

## Footnotes

- Every numbered reference note is an `fn` with `xml:id="ch1-fn-N"`.
  - It sits at the mark on the page that prints the note, and is preceded by `<!-- Original: footnote N -->`.
  - Ids with letter suffixes are kept, e.g. `ch1-fn-1a`, `ch1-fn-331a`, `ch1-fn-351b`, `ch1-fn-364c`.
- Any other mark that cites a note is `<xref ref="ch1-fn-N" text="custom"><m>{}^{N}</m></xref>`.
  - Several marks are one xref each, with the comma inside the first: `{}^{79,}` then `{}^{99}`.
- Unnumbered `*` notes are `ch1-fn-star-bungus`, `-wolf`, `-euler-fermat`, `-pellet`, `-amicable`, `-descartes-primes` and `-euler-remaining`. The `†` note is `ch1-fn-dagger-mersenne`.
- The printed numbering runs 1–203, 300–326, 328–334, 349–365, 366–387 and 400–403.
  - The gaps (204–299, 327, 335–348, 388–399) belong to the original. 327 is checked on PDF 55: 326 is followed directly by 328.
- A footnote in another chapter is printed text plus `<!-- XREF: ... -->`.

## Other markup

- Macros: none added to `main.ptx`.
- Figures and images: none. Tables are set as `md` arrays (Mersenne PDF 51, Fermat PDF 58, Euler PDF 63–64).
- Euler's ∫m (sum of divisors) is `\int m`, following conventions.md.
- Multiplication dots printed on the baseline (as a period) are `\cdot`, each with a comment.
