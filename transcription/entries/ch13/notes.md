# Notes: ch13, Factor tables, lists of primes

PDF 365–374 (printed pp. 347–356).

## What was done

- The whole chapter is in `source/entries/ch13.ptx`. It runs from the chapter heading (PDF 365) to the last line of PDF 374, "…while Kulik¹³⁴ gave a graphical determination of primes." Chapter XIV begins on PDF 375.
- Every printed page has a `<!-- page N (PDF M) -->` comment: 10 in all.
  - Two pages begin in the middle of a paragraph: p. 350 (Lambert's appeals) and p. 352 (Kulik).
- There are no displays. Every formula on these pages is set inline, and I checked this page by page.
- There are no section headings, figures or tables.
- There are 126 footnotes: 1–101 with no gaps, plus 25 with letters (listed in manifest.md).
- The prose comes from the OCR, checked line by line against 216–250 dpi zooms of every page. The right margin, which the gutter cuts on the verso pages, was checked separately. Every formula and every doubtful mark was checked at 400–600 dpi.
- `./scan validate`: "validation: clean", "references: every one has its target".
- No macros were added and no assets were made.

## Footnote placement (as in ch12)

- Each fn sits at the first mark printed on the page that carries the note. Every other mention is an `xref` showing the printed number as a superscript.
- Forward references made this way:
  - Hinkley⁵⁵ (PDF 365) points to fn 55 (PDF 369).
  - Felkel.³⁸ (PDF 367) points to fn 38 (PDF 368).
  - Meissel.⁶⁶ (PDF 368) points to fn 66 (PDF 370).
  - Lehmer⁹² (PDF 370, 371) points to fn 92 (PDF 373).
  - Lehmer⁹⁵ (PDF 370) points to fn 95 (PDF 374).
  - Committee,⁶⁸ (PDF 370) points to fn 68 (PDF 371).
  - "Cunningham.⁸⁵" in fns 44, 46, 54, 55a and 60 points to fn 85 (PDF 373).
  - "Wallis,¹⁰" in fn 7 (PDF 365) points to fn 10 (PDF 366).
  - "Lambert.²³" in fn 15 points to fn 23.
- Fn 19 and fn 22 are placed at their first marks, in Poetius's paragraph ("Willigs,¹⁹ and Lambert.²²", PDF 366). So they come before fns 15–18 in the source.
- Fn 70 is placed at "his father⁷⁰" (Glaisher⁶⁹'s paragraph, PDF 371), before fns 69a–e. "James Glaisher⁷⁰" is an xref.
- Fn 98a is attached to "He^98a" (Gérardin), which precedes "C. Boulogne⁹⁸" in the text.
- ch12 refers to this chapter's fns 48, 86 and 87 (Barlow, Tarry, Lebon). They have the ids `ch13-fn-48`, `ch13-fn-86` and `ch13-fn-87`.

## References to other entries

- Fn 1, "full titles in the chapter on perfect numbers": an xref to `ch1`.
- PDF 371, "the end of Ch. XVIII": an xref to `ch18` with `<!-- XREF: ch18, the end of the chapter (the definition of li x) -->`.
- Fn 80, "Cf. Kronecker, p. 416 below" (PDF 372): printed text with `<!-- XREF: ch18, page 416 (PDF 434), the report on Kronecker -->`.
- PDF 374, closing paragraph:
  - Chapter mentions are xrefs to `ch16`, `ch1`, `ch5`, `ch18`, `ch11` and `ch14`.
  - Noviomagus²⁹ is an xref to `ch1-fn-29`; I checked that it is Noviomagus's note.
  - Saint-Loup¹³ is an xref to `ch11-fn-13`; I checked that it is Saint-Loup's note.
  - ch16 (Euler^{4, 7}, Escott⁵⁸, Cunningham⁶³, Woodall⁶⁴, Gauss¹³, Cunningham^{68, 84–9}), ch5 (Poretzky⁶⁶), ch18 (Merlin¹³⁹, de Polignac^{305–7}) and ch14 (Reymond¹⁵¹, Kempner¹⁵², Kulik¹³⁴) are not transcribed yet. Each of these is a superscript with an `<!-- XREF: chN, footnote(s) … -->` comment.
- Page references to cited works, not to this volume, are left unlinked, each with a comment:
  - Krause, "(pp. 25–28)", PDF 368;
  - "Briefwechsel,³³ p. 140", PDF 368;
  - "Committee,⁶⁸ p. 39", PDF 370;
  - "(pp. 34–9)" of the Report, PDF 371.
- "Wallis,¹⁰ p. 214" (fn 7), "Cf. 3, p. 523 …" (fn 66), "Ibid., p. 81" (fn 69d) and "Cf. pp. 244–5" (fn 99) are page numbers of journals or books, and are plain text.

## Kept as printed (each confirmed on a zoom)

- PDF 368: "Desfaviaae gave a like table in the same year." The name is spelled so at 600 dpi.
- PDF 371: "Gudila-Godlewksi" ("ksi").
- PDF 372: "paralellogram".
- PDF 374: "Ch..I", with two periods (600 dpi). It is kept as the xref's text, with a comment.
- PDF 374: Hansen, "N=6xy±x+y or 6xy−x−y". The ± stands before x alone, with no brackets round x+y.
- PDF 371: fn 71b, "15-23", has a short hyphen where the book's ranges have an en dash.
- PDF 372: fn 83a, "145-175", likewise. There is a comment.
- PDF 372: fn 77, "Sphinx–Oedipe", with an en dash. Everywhere else the chapter prints "Sphinx-Oedipe" with a hyphen. Kept as `<ndash/>`.
- PDF 373: fn 87 reads "Comptes Rendus Paris, 151, 1905, 78" (volume 151 with year 1905). Kept as printed.
- PDF 366: fn 9, "Nurnb." without an umlaut. The text has "Nürnberg".
- PDF 368: fn 39, "Pinacothéque", with an acute accent.
- PDF 369: fn 56, "jusqu' à 10201", with a space after the apostrophe.
- PDF 373: Tarry's paragraph, "(as did Barlow in 1819)", has no reference mark.

## Faint marks (sensible reading kept, with a comment)

- PDF 370: Davis, "10⁸". The top of the 8 is faint, but its shape is an 8 at 600 dpi.
- PDF 373: fn 86, "39–41." A speck above the period makes it look like a colon. Read as a period.

## Letters and signs (zoomed)

- PDF 367, Euler "p=30a±t": Latin a, with a stem (600 dpi).
- PDF 373, Morehead/Dines "ma^k+b", "a=2", "a=6": Latin a.
- PDF 374, Lebon "ρ, ρ′": Greek rho.
- ≦ (`\leqq`), each read on a zoom:
  - PDF 365: "≦113", "≦√n", "≦√l";
  - PDF 371: Lucas "≦ q";
  - PDF 373: "≦11";
  - PDF 374: "M≦14867" (twice), "≦12000".
- Every other inequality is a plain < or >.
- The radicals √n, √l and √N are printed with an overbar over the single letter.
- Glaisher's "lix′−lix, where lix=∫dx/log x" (PDF 371) is three italic letters in print. It is written `lix`, not `\operatorname{li}`.

## Markup choices

- Journal and book titles in the footnotes are `<pubtitle>`, as are the titles named in the prose: *Arithmetic* (of Nicomachus), *Talkhys*, *Encyclopédie*, Rees' *Cyclopaedia*, Lambert's *Zusätze*, *Briefwechsel*, *Report on Mathematical Tables*, and *Ladies' Diary*.
- In fn 8, the whole long title is one `pubtitle`, including the bracketed interpolations "[of Rahn's⁷ Algebra]" and "[=Dr. Pell]" and the xref to fn 7. This validates.
- In fn 43, the title contains `<m>\lt 102\,000</m>`.
- *ibid.* (PDF 367, prose) and *Ibid.* (fns 69a, 69c, 69d, 83a, 91, 98) are `<em>`, as printed in italic.
- "patrone" (Hindenburg) and Marci's "in quater centenis millibus," are `<q>`.
- The asterisk before "V. Bouniakowsky", "V. Di Girio" and "J. R. Akerlund" (the book's sign for a work not seen) is kept as a typed `*`.
- Spaced dots ". . ." in prose and titles are `<ellipsis/>`. In formulas they are `\dots`.
- Large numbers keep the printed spacing: "100 000" as text, `100\,000` in math. Some numbers print with no space ("10000", "102000" in Lambert²³'s paragraph, PDF 366), and those are kept so.
- Superscript ranges in cross-chapter marks use an en dash inside `\text{}`: `84\text{–}9`, `305\text{–}7`.

## Renumbered divisions

None.

## Conventions to add

- A footnote mark that refers to another chapter's note (the closing paragraph of PDF 374) is written as a bare superscript `<m>{}^{N}</m>` followed by `<!-- XREF: chN, footnote N -->`. Where that chapter is already transcribed, it is an xref to `chN-fn-N`. This follows ch12.
- A range in a superscript footnote mark ("84–9") is written `84\text{–}9`.
