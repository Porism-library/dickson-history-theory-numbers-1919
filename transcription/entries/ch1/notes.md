# Notes: ch1, Perfect, multiply perfect, and amicable numbers

PDF 21–68 (printed pp. 3–50).

## What was done

- The whole chapter is transcribed into `source/entries/ch1.ptx`. It runs from the chapter heading (PDF 21) to the last line of PDF 68, after Dickson's amicable triples. Chapter II's heading on PDF 69 is not included.
- There are four sections, plus one `paragraphs` block; see manifest.md.
- Every printed page begins with `<!-- page N (PDF M) -->`.
- Every footnote of these pages is transcribed.
- `./scan validate` is clean: "validation: clean", "references: every one has its target".
- No macros were added to `main.ptx`. No assets were made.

## Unsettled

- **Footnote numbers.** PreTeXt numbers `fn` by itself, so the rendered marks will not match Dickson's numbers: there are gaps, and labels like 1a and 351b.
  - Each note's printed number is in its `<!-- Original: footnote N -->` comment and its id.
  - Repeat citations are xrefs whose text is the printed number.
  - A project-wide decision on footnote rendering may be needed.
- **References to Euler's table entries.** Euler's table (PDF 63–64) is two `md` arrays, one per printed page, with `cases` for the printed braces.
  - Its labels (1)–(61), (α), (β), (γ) are plain text, and Dickson's references to them ("(7) in the table below", PDF 60, and many on PDF 61–67) are not linked.
  - A reviewer may prefer a `tabular`, which would allow targets.
- **Side tables.** The tables printed beside the text are placed as displays:
  - Mersenne's, PDF 51, after "such numbers.";
  - Fermat's, PDF 58, after "enter in the top row."
  - Each has a comment.
- **Fn 160, PDF 45: "u²+67v²".** The exponents are tiny. The reading is best effort.
- **Fn 351, PDF 57: "Mağriti".** The accent over g is tiny in footnote type. I read it as the breve that is clear on "el-Mağrîṭî" in the text.

## Kept as printed (looks wrong in the original; all confirmed by zoom)

Most items also have a comment at their place in the source. All of them can be found by searching for the quoted text. I checked the PDF pages for PDF 22–23, 33, 38, 45, 48–49 and 55–68 against the page comments. Pages given for other items before PDF 55 come from my working record.

**Text and mathematics**
- PDF 24, fn 15: "Fis.. 13".
- PDF 39: Nocco's "d^s=C".
- PDF 44: "(s+n−m)/(s+n−m+1)".
- PDF 47: "δ of p=2^{α−1}−1".
- PDF 48: "(unverified, factors". The parenthesis is never closed.
- PDF 48: "A Gérardin", with no period after A.
- PDF 54, fn 317: "2·7³ M M=898423". A faint mark sits after 7³, and there is no punctuation before the second M.
- PDF 61: "ghxy∫a ≡ ∫(afr) = a(pq+fr) ≡ a{…}", with ≡ printed twice. The same ≡ appears in "e≡bf−bgh+cgh" and "L≡…" on PDF 62.
- PDF 63: "the ratio is that of 12b to 22l−1". The b is clear at 600 dpi, though the argument needs 12l.
- PDF 65, Gough: "by the second, Thus q>a/4" (a comma before a capital), and "He proved that r≠3. whence r=2" (a period before lower case).
- PDF 67: "since y or z is a difference of two squares". There are no y, z in the formulas just above, which use p, q, r.

**Titles and names**
- PDF 33: fn 68 "Enchriridion".
- PDF 38: fn 103 "gennannten".
- PDF 48: fn 188b "174 186, 192" (comma missing).
- PDF 49: fn 191 "Madras, 4 1912".
- PDF 54: fn 317 "Oeuvers de Fermat". Fn 319 "Thoréie des nombres" (600 dpi).
- PDF 57:
  - "Rau Nachshon" and "dignatories".
  - Fn 350 "Prolégoménes".
  - Fn 351 "inbesondere".
- PDF 58: fn 353 "Quesiti et Inventione".
- PDF 66: "J. Perrott [Perott]", which is Dickson's own correction.
- PDF 67: fn 384 "l'intermédiaire", with a lower-case l (fn 387 and fn 401 have L).

## Judgments for the reviewer

**Letter shapes (a / α)**
- PDF 23: α in Thâbit's display.
- PDF 42: μ exponent in Carvallo, settled at 600 dpi.
- PDF 47: α in Lazzarini; italic a in Carmichael.
- PDF 61, Euler's problem 2:
  - α, β in p=αx−1, q=βy−1, r=βx−1, s=αy−1, in cαβxy, in "For α=1, β=3", and in the pair labels (α), (β), (γ);
  - Latin a for "the given number a", e.g. "a=2^n", "a=3²·5·13".
- PDF 65, Klügel: "α²R²+2βR+γ" and "αR+p (p arbitrary)". The p is read as Latin italic p, not ρ.

**Marks and footnotes**
- PDF 40: fn 116's mark is printed twice (Lucas and Catalan). The fn is at Lucas; Catalan has an xref and a comment.
- PDF 56: "Descartes³⁰⁸' ³⁰⁹". The separator is a raised comma, transcribed as two xrefs, `{}^{308,}` and `{}^{309}`.
- PDF 59: Euler³⁶⁴ is cited before fn 364 is printed on PDF 60. It is an xref; the fn sits at "L. Euler³⁶⁴" on PDF 60.
- PDF 67–68: Dickson³⁸⁶ and Poulet³⁸⁷ are cited together on PDF 67.
  - Fn 386 is printed on PDF 67, so it sits at that first mark.
  - Fn 387 is printed on PDF 68, so it sits at "P. Poulet³⁸⁷" there, and the PDF 67 mention is an xref.
- Fn 327 does not exist. On PDF 55, footnote 326 is followed directly by 328. Other gaps in the original numbering: 204–299, 335–348, 388–399.
- Fn 2, 3, 4, 6 etc. each combine several bibliographic items in one `fn`, as printed.
- PDF 48, fn 181: "4e Trimestre". The e is raised on the page.
- Unnumbered notes:
  - `*` on PDF 56, "amicable": `ch1-fn-star-amicable`;
  - `*` on PDF 58, Descartes' primes: `ch1-fn-star-descartes-primes`. Its "(1)" is linked to the equation;
  - `*` on PDF 61: `ch1-fn-star-euler-remaining`.

**Faint marks and broken letters (sensible reading kept, with a comment)**
- PDF 22: fn 5 "i~" is read as "is".
- PDF 23: fn 10 "line." is read as "lines".
- PDF 60: "for k=3, m<6. and for k=5". The mark is read as a comma, since the sentence goes on.
- PDF 27, 31, 57: pencil marks in the scan are ignored. On PDF 57 they are around the 3s in equation (1).

**Equation (1), PDF 57**
- It is the chapter's only numbered display: `ch1-eq-1`, `number="yes"`. PreTeXt will render it with a chapter-prefixed number.
- Every later "(1)" that means it is an xref showing "(1)".
- The "(1)" of Euler's problem 1 and the "(1)" pair of the table are different things and are not linked.

**Cross-entry references**
- PDF 54: "p. 53" (σ definition) has an XREF comment to ch2.
- Ch. XIV and XVII references are xrefs to `ch14` and `ch17`, with footnote numbers in XREF comments. Chapter III and Chapter X are xrefs to `ch3` and `ch10`.
- Page numbers inside cited works ("p. 43" of Cataldi, "pp. 631–2" of Euler's tract, "p. XXVI" of the Fuss preface) are not book page references and are not linked.

## Renumbered divisions

None. The chapter's sections are unnumbered in print, and nothing was renumbered.

## Conventions to add

- Footnote references: `<xref ref="ch1-fn-N" text="custom"><m>{}^{N}</m></xref>` for a repeat citation.
  - Several marks: `{}^{79,}` + `{}^{99}`.
  - A range: `{}^{148\text{–}153}`.
  - Another chapter's footnote: printed mark + `<!-- XREF: footnote N of chapter X (chX) -->`.
- A multiplication dot printed as a period on the baseline ("21.32", "71.4", "2^5.37") is `\cdot`, with a comment.
- Roman-numbered rules (Descartes I–V) are `<ol marker="I.">`, with li ids for xrefs.
- Small-caps run-in list headings ("Additional papers of a merely expository character") are `paragraphs`.
- Text tables set beside the prose become a display after the sentence they illustrate, with a comment.
- Tables of factorizations with a brace (Euler's pairs, Seelhoff's pairs) are `\begin{cases}…\end{cases}` inside an `md` array.
- Euler's case labels (1₁), (3₂) etc. are `<m>(1_1)</m>`.
