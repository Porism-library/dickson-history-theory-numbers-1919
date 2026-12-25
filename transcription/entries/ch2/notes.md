# Notes: ch2, Formulas for the number and sum of divisors, problems of Fermat and Wallis

PDF 69–76 (printed pp. 51–58).

## What was done

- The whole chapter is in `source/entries/ch2.ptx`. It runs from the chapter heading (PDF 69) to the end of PDF 76; chapter III starts on PDF 77.
- There are four unnumbered sections with small-capital headings (see manifest.md).
- Every printed page starts with `<!-- page N (PDF M) -->`.
  - Page 54 starts in the middle of the formula "P = a/B²−1". The comment is placed before `<m>P=a/B^2-1</m>` and says so.
- Prose comes from the OCR, checked line by line against zooms. Every formula was read from zooms, at 250–600 dpi.
- All footnotes are transcribed, in ch1's form:
  - an `fn` at the first printed mark, with id `ch2-fn-N` and an `<!-- Original: footnote N -->` comment;
  - each repeat mention is an `xref` with `text="custom"` showing `{}^{N}`.
- `./scan validate`: "validation: clean", "references: every one has its target".
- No macros were added and no assets were made. There are no figures.

## Displays per page (checked against the file)

| PDF | 69 | 70 | 71 | 72 | 73 | 74 | 75 | 76 |
|---|---|---|---|---|---|---|---|---|
| displays | 0 | 1 | 4 | 0 | 7 | 4 | 4 | 2 |

PDF 71's four are the ax^n display, (1), (2) and the side table. PDF 74's four include its (1) and (2).

## Numbered displays

The printed numbering restarts on PDF 74, so (1) and (2) are each printed twice. Following the book rule, all four have `number="yes"` and PreTeXt numbers them 2.1–2.4. The printed label is in an `Original` comment.

| printed | PDF | id | PreTeXt |
|---|---|---|---|
| (1) | 71 | `ch2-eq-1` | 2.1 |
| (2) | 71 | `ch2-eq-2` | 2.2 |
| (1) | 74 | `ch2-eq-lucas-1` | 2.3 |
| (2) | 74 | `ch2-eq-lucas-2` | 2.4 |

- Every "(1)" or "(2)" in the text is an xref to the display it means.
  - PDF 71–72 (Wallis, Kraft, Euler, Waring) point to the first pair.
  - PDF 74–75 (Gerono, Lucas, Fauquembergue, Vacca, Moreau) point to the second pair.
- **Reviewer check:** a reader will see "(2.3)" where the page prints "(1)". This is the book rule. If the reviewers want the printed labels kept instead, use `\tag{1}`.

## Judgments for the reviewer

- **Side table, PDF 71.** Descartes' columns A | B are printed beside the text. They are set as an `array` display after "is a solution n.", with a comment. This follows ch1's practice.
- **Multiplication dots printed as baseline periods** are written `\cdot`, each with a comment. This follows ch1's proposed convention. They occur in:
  - "3.384" and "4.1536" (PDF 69);
  - Gérardin's two tables (PDF 75, 76);
  - "2⁵3.11²61²", "2³3.5²" (PDF 76).
  Juxtaposed factors such as "2⁷3.5⁴11" stay juxtaposed.
- **Letter shapes**, compared with each other on the same pages at 600 dpi:
  - **α:** N=a^αb^β and ½(α+1)(β+1) (PDF 70); Fontené (PDF 70); σ(p^α), "α's", α≦36 (PDF 72); Q=a^αb^β and m−α (PDF 72); formula (2) (PDF 71).
  - **Latin a:** Kraft's a (PDF 71–72); Moreau's a (PDF 75).
  - **ν:** Fontené's ν (PDF 70), with a pointed base.
  - **Italic v:** "6v−1" (PDF 75) and Lucas's u, v (PDF 74). These have the curled left stroke, which ν lacks.
- **"x=2ʳp", PDF 76.** The exponent is tiny. It is read as italic r at 600 dpi.
- **Fermat's and Wallis's problems** (i), (ii), (iii) are inline italic labels. They are kept as text, "(<em>i</em>)", and are not linked.
- **"Also σ(N²)=S² …", PDF 75.** This line is set flush left, as prose, so it is kept inline.
- **σ-definition paragraph.** The paragraph that defines σ(n) on p. 53 (PDF 71) has the id `ch2-p-sigma-definition`. ch1's "p. 53" XREF comment can be linked to it.
- **Footnote 61, PDF 75.** "Cf. Chapter on Diophantine Equations of order 2" is marked `<!-- XREF: Volume II, not in this book -->`.
- **Footnote 22.** It opens with a quoted manuscript title, set as `<q>`, not `pubtitle`. The same goes for footnote 21's quoted title.

## Kept as printed (looks wrong or unusual; confirmed by zoom)

- **Missing footnote numbers.** Numbers 18–20 (PDF 70), 37–39 (PDF 72) and 70–74 (PDF 76) are not printed. Comments mark each gap.
- **Unnumbered note, PDF 72.** The `*` note on "square;" is `ch2-fn-star-cube`.
- **Forward reference, PDF 71.** "Wallis.⁵²" cites footnote 52, which is printed on PDF 74. It is an xref.
- **Formula (2), PDF 71.** "σ(a^αb^β. . . .)" and the closing "· · · ·" are printed with four dots. They are written `\dots.`, with a comment.
- **Cardan, PDF 69.** "1+2+2²+. . +2^{k−1}": only two dots are printed before the line break. Written `\dots`, with a comment.
- **"2·163 11·37", PDF 73.** No comma is printed between the line-end "2·163" and "11·37".
- **"243", PDF 73.** In Frenicle's x=2⁵5·7·31·73·241·243·467, the factor 243 is not a prime.
- **Gérardin, PDF 76.** The second x is "2.3³31.443.449", with 449 where other rows have 499.
- **Brocard, PDF 75.** "y=m. if n=m²" has a period before lower-case "if".
- **Footnote 46, PDF 73.** "Oeuvres de Fermat, p. 2. 434". The lowered ". . ." in "cubos. . .1657" is written `<ellipsis/>`.
- **Footnote 22, PDF 71.** "le nombres".
- **Footnote 76, PDF 76.** No final period.
- **Footnote 11, PDF 70.** "géométres", with a grave accent.

## Faint marks (sensible reading kept, not raised)

- **PDF 69:** a speck after "384 divisors." and one on the "1" in "remainders 1, 1, 2, 4". Both ignored.
- **PDF 70:** a speck after the heading "…of a Number.". Ignored.
- **PDF 71:** a speck over the 1 in "5:16". Read as 16.
- **PDF 74:** a stray mark after "he" in the Ozanam paragraph. Ignored.
- **PDF 73:** "σ(x³)has" has no space before "has". A normal space is set.

## Renumbered divisions

None. The sections are unnumbered in print.

## Conventions to add

- ch1's proposals are followed here and should be confirmed: footnote repeat xrefs, baseline-period multiplication as `\cdot`, and side tables as displays.
- **Tables of x, y factor pairs** (PDF 73, 75, 76) are `md` blocks whose `mrow`s use `&x=… &&y=…`. Continuation lines use `\phantom{x={}}`, so the columns line up at the left.
- **Printed display numbers that restart within a chapter** get `number="yes"` (PreTeXt 2.1, 2.2, …), with the printed label in the `Original` comment, and each reference is an xref to the right display. This is the book rule; it is recorded here because the restart makes the change visible.
