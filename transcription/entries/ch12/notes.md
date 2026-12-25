# Notes: ch12, Criteria for divisibility by a given number

PDF 355–364 (printed pp. 337–346).

## What was done

- The whole chapter is in `source/entries/ch12.ptx`. It runs from the chapter heading (PDF 355) to the last line of PDF 364, "G. Schröder, … 152–5." Chapter XIII begins on PDF 365.
- Every printed page has a `<!-- page N (PDF M) -->` comment: 10 in all.
- There are 10 displays, matching a count on the page images (PDF 357: 1; PDF 358: 2; PDF 360: 1; PDF 361: 6). None is numbered in print.
- There are 72 footnotes, with no gaps in the printed run.
- The prose comes from the OCR, checked line by line against zooms (250–600 dpi). Every formula was read from a zoom.
- `./scan validate`: "validation: clean", "references: every one has its target". The first run gave one warning, a Unicode degree sign in fn 5. It is now `<degree/>`.
- No macros were added and no assets were made.

## Structure

- There are no sections. The chapter is a run of paragraphs, followed by two small-capital list headings, "Further Papers Giving Tests for a Given Divisor *d*" and "Papers on Divisibility not Available for report".
- Each list is a titled `paragraphs` block, as in ch1. Each entry is a `p`.
- The titles keep the printed capitals: the small caps print "not" and "report" in lower case. ch1 used full Title Case for its list heading.
- **For the reviewer:** decide whether the book should normalise these titles to Title Case.

## Kept as printed (each confirmed on a zoom)

- PDF 361: "supressing" (single p). There is a comment.
- PDF 362: Gorini, "1,1841" with no space. There is a comment.
- PDF 363: Conti, "207-9" with a short hyphen, where the other ranges have an en dash. There is a comment.
- PDF 356: fn 7, "Comm. Ac. Sc. Petrop, 7", with no period after "Petrop".
- PDF 360: L. T. Riess, "10b+a(a<10) … b−xa …, where mp=10x+α (α<10)". The first formula uses Latin a and the second uses α (600 dpi). Kept as printed.
- PDF 359: Perrin, "the residues modulo p of 1, q, q², …". The q has no subscript 1, though the text defines q₁.
- PDF 364: the running head reads "[Chap. XIII" on a page of Chapter XII. Running heads are not transcribed, so nothing in the file reflects it.

## Faint marks (sensible reading kept, with a comment)

- PDF 355: a speck after "the" in "a proof of the test".
- PDF 356: a speck before "by" in "divisibility by 7".
- PDF 356: fn 5 "240* 6 (8°)". The asterisk is raised, and is written as a plain `*`.
- PDF 357: a faint raised dot after "periods of p".
- PDF 358: fn 24 "(3\". The closing parenthesis is broken, and is written "(3)".
- PDF 359: a speck over the second e of "difference", and a speck after "of" (Perrin).
- PDF 360: fn 40 ends "765" with a faint period. The period is kept.

## Letter shapes (a / α), by glyph on 450–600 dpi zooms

- PDF 356, Liljevalch: "10ⁿα−β", "a−10ⁿb", "αa−βb". The first letter of each pair is α.
- PDF 357, Transon "10^a·n±1": Latin a.
- PDF 358, Delboeuf: "pa+qb" has Latin a. "N=Aα+Bβ" and "D=aα+bβ" have α.
- PDF 359, Perrin: α, β, γ throughout.
- PDF 359, Fontès³⁶: "λ_m, …, α_m" and "f(x)=α_m xⁿ+β_m x^{n−1}+…+λ_m" have α.
- PDF 359, Dietrichkeit "Z=10k+a": Latin a.
- PDF 360, Börgen: every a in the display and the text is Latin.
- PDF 360, Riess: see "Kept as printed".
- PDF 361, Loria⁴⁷: the a in "divisible by a", "ka±1", "½φ(a)" is Latin.
- PDF 361, Tagiuri: the subscript in N_{ρm} is ρ.
- PDF 362, Niegemann "d=10^m·n+a": Latin a.
- PDF 364, Ayza "d=a·10ⁿ±1" and Miceli "un numero a…": Latin a.

## Relation signs

Each is read on a zoom.

- ≦ (`\leqq`): Folie "p≦37" (PDF 358), Fontès "M≦149" (PDF 360), Terquem "d≦19" (PDF 362).
- Every other inequality is a plain `<`.
- ∓ and ± are as printed: Herter, Folie, Möller, Dostor, Bělohlávek, Loria⁴⁸, Tagiuri, Stuyvaert.

## References

- Footnote 1c is cited twice, at Alkarkhi and at Sibt el-Mâridini (PDF 355). Both marks read "1c" at 600 dpi. The note is placed at Alkarkhi, and Mâridini's mark is an xref.
- Fontès³⁹ on PDF 355 is a forward xref to fn 39 (PDF 360).
- Fn 8 is placed at its first mark, "Castelvetri.⁸" in De Fontenelle's paragraph. This puts it before fn 7 in the source; ch10 did the same with its fn 137.
- Page references to cited works, not to this book, are left unlinked, each with a comment:
  - "ibid., p. 508", Catalan, PDF 358;
  - "(p. 247)", Christie, PDF 359;
  - "(pp. 316–7)", Dietrichkeit, PDF 359;
  - "p. 156", Mennesson, PDF 363.
- References to other entries, PDF 364:
  - Barlow⁴⁸, Tarry⁸⁶, Lebon⁸⁷: `<!-- XREF: ch13, footnote N -->` and an xref to `ch13` ("Ch. XIII");
  - Harmuth³¹: `<!-- XREF: ch14, footnote 31 -->` and an xref to `ch14` ("Ch. XIV").
- The `ibid.` and `Ibid.` in the notes, the lists and the text are `<em>`, as printed in italic.

## Markup choices

- Journal and book titles in the footnotes and lists are `<pubtitle>`, though the book prints them in roman (book rule). The same holds for *Liber Abbaci*, *Hist. Literariae Italiae* and Gelin's *Arithmétique* in the prose.
- "a … b … etc." and similar sequences of digits are text. Every expression with an operator or a variable is math.
- Spaced dots ". . ." in titles and prose are `<ellipsis/>`. In formulas they are `\dots`.
- Fontès³⁹'s quotation "extension of the method of Pascal," is `<q>`.

## Renumbered divisions

None.

## Conventions to add

- A list heading in small capitals at the end of a chapter with no sections is a titled `paragraphs` block at chapter level. The question is whether its title keeps the printed capitalisation (as here) or is set in Title Case (as in ch1).
- "(mod m)" is written `\pmod{m}` (as in ch10).
