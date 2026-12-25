# Notes: Preface (printed pp. iii–xii, PDF 9–18)

## What was done
- Read every page image (PDF 9–18) beside `./scan pagetext 9 18`. I took the prose from the OCR and corrected it against the page. I read every formula from zooms (250–600 dpi).
- Wrote `source/entries/preface.ptx`: 38 paragraphs, 4 displays (PDF 9, 11, 12, 16: one each, which matches the page count), and page comments `<!-- page iii (PDF 9) -->` … `<!-- page xii (PDF 18) -->`.
- `./scan validate`: clean; every reference has its target.
- No macros were added to `main.ptx`. There are no figures.

## References
- Chapter references ("Chapter II" … "Chapter XX") are `xref`s with `text="custom"` to the entry ids ch2 … ch20. "subject index" (PDF 18) → `subject-index`; "separate index of authors" (PDF 17) → `author-index`.
- Page references ("pp. 15–31", "p. 19", …) keep their printed words, each followed by an `<!-- XREF: chN, page P (PDF P+18), … -->` comment. For ch1, the comment names the ch1 section that holds the page (ch1 is already transcribed). For the other chapters it names only the chapter. Chapter ranges are from main.ptx: pp. 84–91 and 101 → ch3; 128–130, 151–4, 155–8 → ch5; 226, 228, 233, 233–252 → ch8; 297–321 → ch10; 330–1 → ch11; 355–6 → ch13; 406 → ch17.
- "the final chapter of Volume II" and "The concluding volume" (PDF 12, 17) are marked as outside the book.

## Looks wrong in the original (kept as printed, confirmed on zooms)
- PDF 13: "this maximum exponent φ(n) modulo m". The sense needs φ(m). It has an "As printed" comment.
- PDF 15: "papers listing primes written to be base 2". Probably "to the base 2". It has a comment.
- PDF 17: "Enclyclopédie des sciences mathématiques", "Bulletino di bibliografia …", "Bolletino", "Mathematische Wörterbuch" (sic for Mathematisches). These are kept without comment.
- PDF 10: "and hence lead to a perfect number" (where "leads" would be expected). Kept.

## Judgments for the reviewer
- **Ellipses.** The page sets four dots in several places: PDF 11 "1·2·3....(p−1)" and "−....+" in the display; PDF 12 "−....," and "p^αq^β....." (four dots plus the full stop); PDF 13 "1, 2, 3,...."; PDF 17 "Bolletino....,". Following the rule of clarity over typography, I wrote every one as a single `\ldots` (or `<ellipsis/>` in prose), keeping any sentence-ending period.
- **Σ** (PDF 12 display, PDF 17 "F(m)=Σf(d)") is printed as a text-size capital sigma, so I wrote `\Sigma`, not `\sum`.
- **Signature.** "L. E. Dickson." and "November, 1918." are an `<attribution>` with two `<line>`s at the end of the `preface` (it validates). The date is `<em>`, as printed in italics. The small capitals of the name are not marked.
- **pubtitle** is used for every book or journal title in the prose, although the page sets them in roman (PDF 13 Canon Arithmeticus, Binary Canon; PDF 15 Lehmer's two tables; PDF 17 the catalogue list; PDF 18 Opera Omnia, Commentationes Arithmeticæ Collectæ, Opera). On PDF 17 I marked "Royal Society of London Catalogue of Scientific Papers" as the title and left "Subject Index of the" outside it. "Bolletino" alone is marked. "the Ladies' and other Diaries" is left plain.
- **Greek letters.** α, β (PDF 12 display), δ (PDF 12), λ (PDF 13–14): their shapes are clear on zooms.
- **Faint marks.** PDF 15 "of binary" has a faint f, read as "of" (there is a comment). Accents read on zooms: Thâbit, Pervušin (PDF 10); rôle (PDF 12, 13); Cesàro (grave, PDF 12, twice); König (PDF 14); Bibliothèque, Université, Geneviève, Göttingen, Königliche (PDF 17); Gérardin (PDF 18).
- **"ind N"** (PDF 13) is written `\mathrm{ind}\,N`.
- Lists like "m=2, 4, p^k or 2p^k" and "p=2, 3, 5, 7" are split so that only the mathematical parts are in `<m>`.

## Conventions to add
- A four-dot ellipsis (Dickson's "...." in formulas and text) is written `\ldots` / `<ellipsis/>`.
- A text-size Σ used as a summation sign inline or in a display is written `\Sigma`.
- "ind N" (index) → `\mathrm{ind}\,N`.

## Renumbered divisions
- None.
