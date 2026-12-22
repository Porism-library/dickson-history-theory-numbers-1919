# Manifest: ch10, Sum and number of divisors

Dickson, *History of the Theory of Numbers*, vol. I (1919), chapter X.
Printed pages 279–325 = PDF 297–343. Root `chapter` (`xml:id="ch10"`), file `source/entries/ch10.ptx`.
The chapter heading opens on PDF 297. PDF 344 (p. 326) is blank. Chapter XI's heading on PDF 345 is not part of this entry.

## Divisions

None. The chapter has no section headings: it is a single run of paragraphs, one per author or paper, from the heading to the end of PDF 343.

## Numbered items

Equations (1)–(18) are numbered at the left margin in print. Each is `number="yes"`, either on a one-line `md` or on the `mrow` that carries the label, and each has an `<!-- Original: (N) -->` comment. Every later "(N)" that means the equation is `<xref ref="ch10-eq-N" text="custom">(N)</xref>`.

| label | id | PDF | placement |
|---|---|---|---|
| (1) | `ch10-eq-1` | 297 | one-line md |
| (2) | `ch10-eq-2` | 297 | one-line md |
| (3) | `ch10-eq-3` | 297 | one-line md |
| (4) | `ch10-eq-4` | 297 | one-line md |
| (5) | `ch10-eq-5` | 298 | first mrow |
| (6) | `ch10-eq-6` | 299 | one-line md |
| (7) | `ch10-eq-7` | 300 | one-line md |
| (8) | `ch10-eq-8` | 301 | first mrow |
| (9) | `ch10-eq-9` | 301 | first mrow |
| (10) | `ch10-eq-10` | 302 | first mrow |
| (11) | `ch10-eq-11` | 302 | one-line md |
| (12) | `ch10-eq-12` | 310 | one-line md |
| (13) | `ch10-eq-13` | 310 | one-line md |
| (14) | `ch10-eq-14` | 319 | one-line md |
| (15) | `ch10-eq-15` | 325 | one-line md |
| (16) | `ch10-eq-16` | 325 | one-line md |
| (17) | `ch10-eq-17` | 325 | one-line md |
| (18) | `ch10-eq-18` | 331 | second mrow of a two-row md |

There are no theorem-like blocks, figures or tables. There are 292 `md` displays in all.

## Footnotes

- Every numbered reference note is an `fn` with `xml:id="ch10-fn-N"`.
  - It sits at the first mark on the page that prints the note, and is preceded by `<!-- Original: footnote N -->`.
  - Ids with letter suffixes are kept: 15a, 37a, 51a, 64a, 86a, 86b, 92a, 92b, 92c, 93a, 97a, 106a, 113a, 132a, 133a, 137a, 145a, 177a.
- Any other mark that cites a note is `<xref ref="ch10-fn-N" text="custom"><m>{}^{N}</m></xref>`.
  - Several marks: `{}^{63,}` + `{}^{64}`.
  - A printed range "25–29": `{}^{25-}` + `{}^{29}`.
- The printed numbering runs 1–186. The only gap is 154, which is not printed (153 is on PDF 338, then 155 on PDF 339).
- A footnote of another chapter is the printed mark `<m>{}^{N}</m>`, an `<!-- XREF: footnote N of Chapter X (chX) -->` comment, and an xref to the chapter (ch5, ch8, ch11, ch18, ch19). Ch. XI of Vol. II (fn 84) is outside the book: comment only.

## Other markup

- Macros: none added to `main.ptx`.
- Figures, images, assets: none.
- Conventions from `transcription/conventions.md`: a/α by glyph shape; `\phi`; `\leqq`/`\geqq`; `[x]` for the integral part.
- Page references to this book: "p. 282 above" (PDF 319) → `ch10-eq-7`, "p. 284 above" (PDF 323) → `ch10-eq-11`. Page references inside cited works are not linked; each has a comment.

## Render risks

- Fraktur `\mathfrak{F}`, `\mathfrak{G}` (PDF 324–325).
- Two-row arguments and braces set with `\left(\begin{matrix}…\end{matrix}\right)` and `\left\{\begin{matrix}…\end{matrix}\right\}` (PDF 328–329).
- `\mathop{{\sum}'}` for a primed sum with limits (PDF 337).
- `\sqrt[\nu]{…}`, `\sqrt[3]{n}`.
