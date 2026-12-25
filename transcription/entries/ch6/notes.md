# Notes: ch6, Chapter VI (printed pp. 159–179, PDF 177–197)

## What was done

- Read every page image (PDF 177–197) beside the OCR from `./scan pagetext`. Every formula, every superscript footnote number and every footnote was zoomed at 250–300 dpi, and a few doubtful glyphs at 600 dpi.
- Wrote `source/entries/ch6.ptx`: the chapter from its heading to the end of PDF 197 (the next page, PDF 198, is blank; ch7 begins on PDF 199). There is a page comment at each printed page and an `Original: footnote N` comment before each footnote.
- All 154 footnotes, plus 1a, 7a, 27a, 32a, 39a, 39b, 54a and 110a, are `fn` elements `ch6-fn-N`, placed at the first mark that carries them. Every other mention of a footnote number in this chapter (before or after its note) is an `xref` showing the printed superscript, as ch1, ch4 and ch16 do.
- 35 displays, counted page by page against the scan: 177:1, 178:1, 180:3, 181:3, 182:1, 184:3, 185:2, 186:1, 187:3, 189:1, 190:5, 192:4, 194:1, 195:4, 196:3.
- The closing small-capital heading "Further Papers Involving No Theory of Numbers" (PDF 197) is a titled `paragraphs`, as in ch1 and ch16.
- No macros were added to `main.ptx`. `./scan validate`: clean, and every reference has its target.

## References to other entries

- `xref` to existing ids: `ch1-fn-104` (fn 28, "See Chapter on Perfect Numbers.¹⁰⁴", PDF 181), `ch1-fn-108` (fn 40, "Ch. I.¹⁰⁸", PDF 183), `ch16-fn-49` (fn 107, PDF 193), `ch12-fn-37` (Levänen, PDF 197), `ch14-fn-115` (Cullen, PDF 197). Also `ch7`, `ch12`, `ch14`, `ch16`, `ch1` for "Ch. N".
- Comments, since ch7 is not yet transcribed: `XREF: ch7, footnote 60a` (Barillari, PDF 185), `ch7, footnote 62a` (fn 74, PDF 188), `ch7, footnote 201` (Cunningham, PDF 193–194), `ch7, footnotes 123-4` (fn 138, PDF 195), `ch7, footnote 125` (Kraitchik, PDF 197).

## Kept as printed (look wrong in the original); each confirmed on a zoom

- PDF 177, fn 1a: "Bibliotheca Matb.": a closed b, unlike "Math." in fn 2. Comment in the file.
- PDF 183, fn 40: "Errata, Bork,¹⁰⁵ Hertzer,¹¹⁹ Cunningham.¹²¹". It is clearly 121 at 600 dpi, but footnote 121 is Tagiuri's; Cunningham's errata are probably those of footnote 124 (cf. PDF 192, 194). The xref goes to `ch6-fn-121`, as printed, and a comment says so.
- PDF 184, fn 48: "atrributed". Comment in the file.
- PDF 192, Kraus's last display: the second term's exponent is printed φ(n−2), not φ(n)−2. Comment in the file.

## Judgments for the reviewer

- **a / α** (conventions rule; settled by shape on zooms):
  - PDF 179, Gauss: i = αf + β and "the first α digits" are α.
  - PDF 181, Druckenmüller: α/x + α₁/x² are α.
  - PDF 182, Thibault: 1/p^α, "for α>n", mp^{α−n}, mp^{α−1} are α. The main-line letter in "for α>n" at 600 dpi is round with a flick and has no stem; the superscripts are too small to read alone and follow it.
  - PDF 185, Lionnet: p^α, p^{α+β} are α, since they appear beside β. In Sanio's paragraph, m^a n^b is Latin.
  - PDF 187, Broda: the base is α (x/α^r, α−1, "to base α") and the digit is Latin a (a(10^r−1)/9, Z = 9x + a, R + Z = a(10^r+1)). In the display, the numerator a + (α−1)x and the condition x + y = a(α^r−1)/(α−1) mix the two, as I read the zoom.
  - PDF 191, Lugli: p₁^α p₂^β and the like are α. In Mayer's paragraph, (α−α′)(β−β′) and p₁^α p₂^β p₃^γ are α, but the fixed factors p₁^a p₂^β p₃^γ and p₁^α p₂^b p₃^γ "where a<α, b<β" mix Latin a, b with α, β.
  - PDF 196, Ghezzi: α₁α₂α₃ are α. Stasi: A = A′α, q = αq′, and p_i^{α_i}, p_i^{β_i} are α.
  - Latin a, by shape: Schuh's q_a, p^a (PDF 195), Hudson's "periods of α, β digits" (α, β Greek, PDF 184), Glaisher's "a digits" (PDF 188).
- **φ**: in small exponents on PDF 191 (10^{φ(p)}) and PDF 192 (Kraus) the glyph is the open φ. Written `\phi`, per the conventions.
- PDF 186, fn 62: "Bertram³⁵". The superscript is smudged, and 35 is Bertram's footnote. Comment in the file.
- PDF 186, Glaisher's display: `.012\dots\overline{r-3}\;\dot{\overline{r-1}}`, with a bar over each digit group and the repetend dot over the last group.
- PDF 189: the final b of the first line of Hausted's display is set upright in the print. Written as math b, with a comment.
- PDF 190, Johnson: the stars over 0, 2, 1, 5, 7, 8, 4, 3, 6 were placed from their measured positions, and check against the binary string printed below them (reversed, starred = 1). Written with `\overset{*}{}`.
- PDF 180, 186, 189, 190, 195: repetend dots placed as printed (`.0868\dot{9}024`, `\dot{9}024\dot{3}`, `.\dot{0}1234567\dot{9}`, `0.\dot{3}369663\dot{9}`, `.\dot{0}2564\dot{1}`).
- PDF 181: the period of 1/403 is printed letter-spaced on its own line. Set as a display of digits without the spacing.
- PDF 183, fn 37: "115-7" is printed with what looks like a hyphen. Written with an en dash like every other range.
- Fn 22 and 23 share one mark on "Goodwyn" (PDF 180); they are two adjacent `fn`s.
- Asterisks before author names (*F. van Henekeler, *Th. Schröder, *A. J. M. Brogtrop, *A. Rieke, *K. W. Lichtenecker) are kept as typed characters, as ch1 does.
- PDF 187, "Mansion's proof (*ibid.*, 5, 1876, 33)" is its own short paragraph, as printed.

## Renumbered divisions

None.

## Conventions to add

- Repetend dots over digits: `\dot{d}`. A bar over a digit group: `\overline{...}`.
- Starred digits (a mark printed above a digit): `\overset{*}{d}`.
