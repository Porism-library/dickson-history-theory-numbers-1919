# Notes: ch9, Divisibility of factorials and multinomial coefficients

PDF 281–296 (printed pp. 263–278).

## What was done

- The whole chapter is in `source/entries/ch9.ptx`. It runs from the heading on PDF 281 to the last line of PDF 296 (Marks¹⁴²). Chapter X begins on PDF 297.
- There are six unnumbered sections, matching the small-capitals headings, listed in manifest.md. Every printed page begins with `<!-- page N (PDF M) -->`; there are 16 of these.
- Displays: the count on each page was checked against the scan. All agree (281: 6, 282: 8, 283: 8, 284: 5, 285: 8, 286: 6, 287: 3, 288: 5, 289: 8, 290: 3, 291: 5, 292: 6, 293: 7, 294: 4, 295: 9, 296: 3).
- The numbered displays (1)–(6) are `ch9-eq-1` … `ch9-eq-6`, and every later "(N)" is an xref to them.
- Every footnote is an `fn` at its first mark. Each later mention of a reference number is an xref showing the printed number, as in ch1, ch5 and ch10.
- `./scan validate`: "validation: clean", "references: every one has its target".
- No macros were added and no assets were made. Zooms are in `transcription/entries/ch9/zoom/`.

## References to other entries

- `Ch. XIX` (PDF 283), `Ch. V` (PDF 286), `Ch. XI` (PDF 287) and `Ch. III` (PDF 288, 289) are xrefs to the chapters.
- "Bernoulli¹⁵⁰ᵃ of Ch. V" (PDF 286) is an xref to `ch5-fn-150a`.
- "Birkeland¹⁸ of Ch. XI" (PDF 287) is an xref to `ch11-fn-18`.
- ch3 is not transcribed yet, so two references to it are printed marks with XREF comments:
  - "Leibniz⁴˒⁷ of Ch. III" (PDF 288): `<!-- XREF: ch3, footnotes 4, 7 -->`.
  - In fn 77 (PDF 289), "anon.⁴³ of Ch. III": `<!-- XREF: ch3, footnote 43 -->`.
- Fn 24 (PDF 284) says "see p. 179". p. 179 is the last page of ch6 (PDF 197), and nothing on it obviously concerns Γ(n) or n!. It is written as printed with `<!-- XREF: ch6, page 179 (PDF 197), probably; ... -->`. A reviewer may want to check whether Dickson meant another page.
- "(p. 289)" (Schönemann, PDF 283), "(303–6)" (Anton, PDF 289), "(Ex. 295)" (PDF 290), "(p. 506)" (Lucas, PDF 290) and "Liouville (p. 267)" (PDF 294) are pages in the cited works, not in this book. They are left as text.

## Renumbered divisions

None. The sections are unnumbered in print.

## Kept as printed (looks wrong in the original; each confirmed on a zoom)

- **PDF 281, Anton's second congruence:** n!/p^{v+v'} ≡ (p−1)^{v+v'} a!a'!**v!**v'! (487 dpi). The factor v! looks superfluous, since Stickelberger's (2) gives a!a'!v'!. Kept, with a comment.
- **PDF 284, fn 29:** "Heine.²⁹ᵃ" (600 dpi). Heine's note is 39a (PDF 285). The mark shows "29a" and links to `ch9-fn-39a`, with a comment.
- **PDF 286, Landau:** the condition is printed Σu_i ≧ Σv_i, with no brackets for the integral part (600 dpi). Kept, with a comment.
- **PDF 294, Korkine:** the formula ends "(mod p)" where the context (the parity of m) suggests mod 2. Kept, with a comment.
- **PDF 295, Bouniakowsky:** "(−1)^δ" and "(−1)^{δ+λ}". δ is clear at 600 dpi, though s is not otherwise defined as δ. Kept.
- **Titles and punctuation:**
  - fn 31, "Nouvi Lincei".
  - fn 35, "(2), 2 1885", with no comma.
  - fn 50, "Casopis", with no háček.
  - fn 61, "Messenger Math. 22", with no comma.
  - fn 64, "Vestnik. Ceske Ak.", with a faint point.
  - fn 65, "Messinger Math.".
  - fn 141, "(7), 10 1913", with no comma.
- **Hyphens:** fn 22 "37-39" and fn 92 "349-366" print a short hyphen where other footnotes have an en dash. They are kept as hyphens, as ch10 did.
- **Missing footnotes:** footnotes 15–17, 54–59, 66–68, 105–109 and 124–128 are not printed anywhere in the chapter. The numbers jump, which is the book's own numbering, so there are no gaps in the text.

## Judgments for the reviewer

**Footnote 123 (PDF 294).** The text prints "*J. Ouspensky gave a rule…" with an asterisk before the name. No superscript 123 appears anywhere (600 dpi), but footnote 123 (Bull. Soc. Phys. Math. Kasan, (2), 21.) is printed at the foot of the page. The asterisk is kept as text; Dickson uses it elsewhere to mark papers he had not seen. The fn is hung after "Ouspensky", so PreTeXt prints a mark the page lacks. There is a comment in the source.

**Letter shapes (a / α), from zooms against the conventions.md rule:**
- PDF 281: de Brun's h(α; k)=1^k+…+α^k is α (600 dpi).
- PDF 284: André's α₁,…,α_n and "the α's" are α. In Weill's two formulas, α+β and α!β! are α. Catalan's a+b, (2a)! and a! are Latin a.
- PDF 285–286: Pincherle's n=Πp^α and Πp^{α+β} are read as α. The exponent is tiny; it has a round bowl and no stem at 600 dpi, and is paired with β. **Please check.**
- PDF 286: MacMahon's α₁, α₂, …, α_m is α.
- PDF 289: Kummer's α=Σa_i is α, beside Latin a_i.
- PDF 291: Mertens' n_a=[n/2^a] is read as Latin a. It is small and stemmed, but uncertain.
- PDF 292: Fontené's P=p^α, α≧0 is α (round, with no stem), against the stemmed Latin a of Fleck's a+b just below (600 dpi). **Please check.**
- PDF 293: Fleck's binomials are all α, and so is "The case α=1".
- PDF 295: Teixeira's a=2^{2p−1}p−α, α<2p−1, "α=1, a=95": the first a is Latin and the others are α (487–600 dpi).

**Other symbol readings:**
- PDF 283: Stridsberg's "p^v, v=H_{t+1}+A_t" uses Latin v, which is rounded, unlike ν in τ_ν (600 dpi). Cunningham's exponent is ζ.
- PDF 288: Segar's "=ν" and "N^λP" are Greek. Kummer's ϵ_i is written `\epsilon`.
- PDF 291: Mertens' p^π, 2^ν.
- PDF 291: in Dickson's congruence, the exponent of the second factor is read a_{n−1}. The exponent p^n of x₁ in the last factor has a small mark over the n, read as worn type.
- PDF 287: Jenkins' φ, γ are variables. φ is still written `\phi` per conventions.md.

**Layout choices:**
- PDF 287: the two lists of proofs (binomial and multinomial coefficients), set in small type without bullets, are `ul marker=""` inside the introducing paragraph.
- PDF 287: Cayley's m(m−n)…(m−\overline{r−1}n)·n^r keeps the vinculum over r−1.
- PDF 291: Dickson's congruence and Teixeira's congruence (PDF 295) break onto a second line in print, with the modulus right-set. Each is two `mrow`s.
- PDF 292: Cunningham's "(mod p³, p>3)" is written `\ (\text{mod } p^3,\ p\gt 3)`.

**Specks (ignored, each with a comment):**
- PDF 283: after "ν," in Schönemann.
- PDF 285: a dot in the right margin.
- PDF 291: a mark over n in p^n.
- PDF 294: after "odd." in Arndt.
- PDF 295: over ρ³ and ρ², and over "=" in "585=".
- PDF 296: before (p−1)^{p−1} in Beeger.

## Conventions to add

- Lunate epsilon (ϵ, Kummer and Hermite, PDF 288–290) is written `\epsilon`.
- Binomial coefficients printed as small parenthesized stacks in running text are written `\binom{n}{m}` (not `\tbinom`).
