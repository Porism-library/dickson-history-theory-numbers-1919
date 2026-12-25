# Notes: ch4, Chapter IV. Residue of (u^(p-1)-1)/p modulo p

## What was done

- Pass 1: read the OCR text of PDF 123-130 and every page image; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch4.ptx` from the heading on PDF 123 to the foot of PDF 130
  (ch. V starts on PDF 131). Prose from the OCR checked against the page zooms; every formula
  read from zooms (300 dpi, and 600-1200 dpi where a glyph was in doubt). Page comments
  `<!-- page N (PDF M) -->` at each page's start. Markup follows ch2, ch10, ch11, ch15
  (footnote at its mark with an `Original: footnote N` comment, later mentions of the same
  reference number as xrefs showing the superscript number).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted on each page and in the file: 6, 6, 7, 8, 8, 6, 6, 4 (PDF 123-130). They agree.
- No macros added to `main.ptx`; no figures.

## Cross-references

- Inside the chapter: (1) and (2) are xrefs to `ch4-eq-1`, `ch4-eq-2` ("By (2)" in Mirimanoff,
  PDF 125, and "a generalization of (2)" in Lerch, PDF 127, both mean Eisenstein's (2) of this
  chapter). Repeated footnote numbers (Euler 41, Meissner 33, Desmarest 4, Eisenstein 3,
  Plana 6, Sylvester 5, Stern 8, Mirimanoff 12, Jacobi 2, Proth 7, Grave 29, Wieferich 26,
  Lerch 21) are xrefs to those footnotes, including the forward ones (Euler 41 on PDF 124,
  Meissner 33 on PDF 124 and 128).
- Into ch6 (not yet transcribed): `Thibault<m>{}^{31}</m><!-- XREF: ch6, footnote 31 -->` (PDF 123) and,
  in footnote 13a, `Cunningham<m>{}^{128}</m><!-- XREF: ch6, footnote 128 -->` (PDF 125; the
  superscript is a clear 128 at 1200 dpi). "Ch. VI" is an xref to `ch6`.
- "In the chapter on Fermat's last theorem" (PDF 129) is Volume II: marked
  `<!-- XREF: Volume II, not in this book -->`.

## Looks wrong in the original (kept as printed)

- PDF 129, Bastien: "if p=4p±1 is a prime" (a clear p at 1000 dpi); 4h±1 is presumably meant.
  Kept, with a comment.
- PDF 128, Hertzer: "a^{p-1}-1 is divisible by p^3 only for a=68, p=113; ...". The exponent is a
  clear 3 at 1200 dpi. Kept as printed, with a comment; the reviewer may judge whether it is a
  misprint for p^2 (the chapter's subject), but the page prints 3.

## Judgments for the reviewer

1. **α / a (PDF 123, 125, 127, 128, 129).** Following the conventions, the round stemless glyph is
   α, the one with a stem and tail is a.
   - α: Abel's (1), Jacobi's and Desmarest's solutions, "α≡u+puq_u" (PDF 123); Mirimanoff's
     α_i/β_i formula and the two following lines (PDF 125); Lerch's e Σα/β, mα+β≡0 (mod a),
     0≦α<a (PDF 128); all of Hertzer's (PDF 128); Bastien's α=19 (PDF 129).
   - a: Panizza (PDF 124-125), Meyer's A=a+..., Palmström-Pollak, Lerch's q(a, m) and (mod a),
     Bachmann, Brocard, Verkaart, Nielsen.
   - **Least certain, PDF 127**, Lerch's last display: read as
     q_α≡2Σ_a (1/(aα))[aα/p], q_a≡2Σ_b ..., q_b≡2Σ_a q_a−2Σ_β q_β+2Σ_a (1/(ab))[ab/p].
     The subscripts are small and at 800-1200 dpi the q subscript of the first line is round (α),
     the others have a stem (a). The text says "a, α are quadratic residues", so either letter
     makes sense in Σ_a q_a; please check those subscripts on the scan.
2. **v / ν (PDF 123, 127, 128).** Eisenstein's and Lerch's q_{uv}, q_{u+pv}, vφ(p) are Latin v
   (pointed, like the v of Eisenstein's (2)); Lerch's summation variable ν (ranges over integers
   <p, <m), with [uν/p], r_ν, Σ_ν, is Greek ν (hooked).
3. **Footnote * (PDF 127).** "Then,*" in Lerch's paragraph; its text "The greatest integer ≦x is
   denoted by [x]." is printed at the end of the line of footnote 20. It is an `fn` at the
   star (`ch4-fn-star`).
4. **Asterisks before *H. Brocard and *H. G. A. Verkaart (PDF 129)** are printed in the text
   (the book's mark for papers not seen); kept as typed asterisks, not footnotes.
5. **Hertzer (PDF 128)**: the OCR garbles the name ("i, Mertaen"); the page reads "H. Hertzer".
6. **Meissner³⁹ (PDF 130)**: "h^{p^{m-1}}" read with m−1 as the exponent of p (the superscript
   of p sits above the line of h's exponent).
7. **Sums.** Σ with limits is `\sum`; a bare Σ before a fraction is also `\sum` (no limits). The
   "sgn." of Bachmann's formula (PDF 129), italic on the page, is `\operatorname{sgn}.`.
8. **Small fractions** (½, ⅓ set in small type in displays) are `\tfrac`.
9. **Braces** {k}, {p'δ}, {N'm_i} (least positive residue, PDF 125, 128) are `\{ \}`.
10. **Multi-line displays**: Plana, Stern, Sylvester's q_5 and q_2, Eisenstein's (2), Lerch's
    two systems, Glaisher's h_1−g_1 (with the centred r^{p^i(p-1)} line), Hertzer's solutions,
    Bachmann's identity and Nielsen's two congruences are `md` with one `mrow` per printed line.

## Conventions to add

- Braces for "least positive residue" ({k}) are written `\{k\}`.
- A bare Σ (no limits) is written `\sum`.
- An italic "sgn." in a formula is `\operatorname{sgn}.`.

## Renumbered divisions

None.
