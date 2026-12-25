# Notes: ch17, Recurring series; Lucas' u_n, v_n

PDF 411–429 (printed pp. 393–411).

## What was done

- The whole chapter is in `source/entries/ch17.ptx`. It runs from the heading on PDF 411 to the last line of PDF 429. PDF 430 is blank, and Chapter XVIII begins on PDF 431.
- Every printed page has a `<!-- page N (PDF M) -->` comment: 19 in all.
- The prose comes from the OCR, checked line by line against the page images. Every formula was read from zooms at 240–300 dpi, and doubtful glyphs at 600–1200 dpi.
- Counts:
  - 79 displays (`md`). They match a count on the page images, page by page (the table is in the manifest).
  - 3 numbered rows: (1), (2), (3).
  - 8 theorem blocks: Lucas' (I)–(VIII).
  - 169 footnotes: 143 numbered (1–143, none missing), 25 lettered, and one asterisk note.
- `./scan validate`: "validation: clean", "references: every one has its target".
- No macros were added and no assets were made. HTML and PDF were not built, as the job asks.

## Structure and markup choices (for the reviewer)

- **Theorems I–VIII** (PDF 414). Lucas' statements are printed as paragraphs headed "(I)", …, "(VIII)", and the text later cites them as "Theorem VII", "law V", "theorems I–IV". Under the standing rule they are `theorem` blocks titled with the bare numeral. PreTeXt will print "Theorem 17.n (I)" and set the statements in italic, where the page uses roman.
  - VIII comes after a paragraph of prose, so it is a separate block after that paragraph.
- **Algebraic Theory of Recurring Series** (PDF 425). This small-capital heading is the chapter's only heading. It is a titled `paragraphs` block that runs to the end of the chapter, as ch1 and ch12 treat such headings.
- **Footnote marks.** Each footnote is an `fn` at its first mark. Later reuses of a number are xrefs to that `fn`, showing the superscript (as in ch1, ch10, ch14).
  - The asterisk note at "form*" (PDF 416) is `ch17-fn-29-star`. It is printed at the end of footnote 29's line.
- **Boutin⁹⁵ and Malo⁹⁵** (PDF 424). The page prints 95 after both names (600 dpi), and there is one footnote 95. The note hangs on Boutin. Malo's mark is an xref to it, since it is a second citation of the same note rather than a doubled mark.
- **Displays (1) and (2)** (PDF 414) are two rows of one `md`, each with `number="yes"`. Each row holds two formulas, as printed.

## Cross-references outside the entry

- To whole chapters, as xrefs: Ch. VII, Ch. X, Ch. XV (twice), Ch. XVI (twice), Ch. XVIII, Ch. XIX.
- To footnotes of other chapters, as plain superscripts with `<!-- XREF: ... -->` comments:
  - ch7, footnotes 33 and 61 (Arndt, Sancery; PDF 415).
  - ch15, footnotes 18, 19, 22, 23 (PDF 416, fn 30).
  - ch16, footnote 36 (Kronecker; PDF 420, fn 54).
  - ch19, footnote 21 (von Sterneck; PDF 416, fn 28).
- To ch10's footnote 7 (Lambert; PDF 422), as an xref to `ch10-fn-7`, which exists.
- Outside the book:
  - Fn 111 (PDF 425): "See Partitions in Vol. III of this History."
  - Fn 123 (PDF 428): "Vol. 11".
  - Both are marked `XREF: Volume …, not in this book`.
- Page references such as "(p. 228)", "(page 309)" and "(p. 86)" are pages of the cited works, not of this book, so they are kept as plain text.

## Kept as printed (each confirmed on a zoom)

- PDF 423, Emmerich: "u_{n+5} ≡ u_n (mod 2)". The page prints n+5 (900 dpi), though the next line says u₀, u₃, u₆ are the even terms (period 3). Kept, with a comment.
- PDF 418/419, Lucas⁴⁰: "v_{pr}/v_{2r}". The second subscript is clearly "2r" at 900 dpi, and the v before it is slightly broken. Kept.
- PDF 414 (III): "the g. c. d of u_m, u_n" has no period after the second d.
- PDF 416: "q≡1( mod 4)" is printed with the space inside the bracket. Written `\pmod{4}`, with a comment.
- PDF 422, fn 69: "Peridico di Mat." Kept, with a comment.
- PDF 428, fn 123: "Vol. 11]". It looks like two figures, where Vol. II is probably meant.
- Footnotes with no closing full stop: fn 61b (PDF 421), fn 64 (PDF 422), fn 86 (PDF 423), fn 96 (PDF 424). Each has a comment.
- Fn 22 (PDF 415): "Atti. R. Accad." has a full stop after Atti. Fn 118a (PDF 427): "Sitzungsber Ak." has none after Sitzungsber.
- PDF 426, de Longchamps, and PDF 429, Nicita: the page prints two dots ("+..+", "2,..") where an ellipsis is meant. These are written `\dots`, with a comment (clarity over typography).

## Faint marks

- PDF 414 (I): a speck below the line near "relatively". Ignored, with a comment.
- PDF 416: a pencil bracket in the left margin (a reader's mark). Not transcribed; there is a comment.

## Letter shapes (settled by glyph, on zooms)

These are α (heavy, round bowl with no stem) by the convention:
- Genocchi²², PDF 415: α=a+√b, β.
- Lucas²³, PDF 415: "rank α", "2^α k±1".
- Lucas²⁹, PDF 416: "α (α<q)", "2αAk+1"; also fn * "2^α AK±1".
- d'Ocagne⁵², PDF 420: the inserted terms α₁, …, α_p, α₀=a, α_{p+1}=b, "series of α's". The a, b they start from are Latin.
- Niewiadomski, PDF 424: U^Z_{N±α}.
- Carmichael, PDF 424: α, β and (α, β)_p.
- Pierce, PDF 425: roots α_i.
- Lagrange¹⁰⁸ and de Longchamps, PDF 425–426: roots α, β, with y_x = aα^x + bβ^x.
- André¹¹⁵, PDF 426: x^{αn+β}, (αn+β)!.
- d'Ocagne¹¹⁹, PDF 427: common root α.
- Pincherle, PDF 427: α_n, β_n.

These are Latin a:
- Euler, Lagrange, Dirichlet (PDF 411).
- Magnon's a₁, a₂, a₃ (PDF 420).
- Bastien's a_i (PDF 424).
- Carmichael's exponents p_i^{a_i} (900 dpi: a stem is visible).
- Pepin's u_{a+1} ≡ u_a² − 2 (PDF 419).

Tagiuri (PDF 422): the letter in U_{n+δ}, (−1)^δ, u_{δ±1} is read as δ.

## For the reviewer to check

- PDF 427, Gegenbauer: "ψ_n = 2^{2λ+ρ+aσ_n} u_{2n}", "g_n = 2^{κna} u_{1n}". At 1200 dpi the letter after 2λ+ has an open bowl and a descender. It is read as ρ, but it could be an italic g. The two a's in the exponents are read as Latin a, though they are too small to be sure.
- PDF 420, d'Ocagne: α for the inserted terms. The shape is α; the reading changes notation only.

## Conventions to add

- A heading that stands alone late in a chapter, with no heading at its start, is a titled `paragraphs` block (as ch1 and ch12 already do). This may already be the book's practice.
- Lucas-style lists of statements labelled (I), (II), … and later cited as "Theorem II" are `theorem` blocks titled with the bare numeral.

## Renumbered divisions

None.
