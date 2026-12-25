# Notes: ch18, Theory of prime numbers

PDF 431–458 (printed pp. 413–440).

## What was done

- The whole chapter is in `source/entries/ch18.ptx`.
  - It begins at the heading on PDF 431.
  - It ends with "…the recent papers 42–44 of Chapter XIX." on PDF 458.
- Every printed page has a `<!-- page N (PDF M) -->` comment, 28 in all. Pages that begin mid-paragraph have their comment inside the paragraph: pp. 416, 423, 426, 428, 432, 433.
- 15 unnumbered sections (see manifest).
- 74 displays. I counted them page by page on the scan, and the file has 74 `md`.
- 277 footnotes.
- The prose comes from the OCR, checked against 250 dpi zooms of every paragraph and footnote block. Formulas and doubtful marks were read at 250–900 dpi.
- Footnote placement follows ch15:
  - Each fn sits at the first mark printed on the page that carries the note.
  - Every other mention of that number is an xref with `text="custom"` showing the printed superscript.
  - That includes forward mentions, for example Tchebychef²⁶¹ on PDF 431 and Störmer²⁸⁸ on PDF 432.
- `./scan validate`: "validation: clean", "references: every one has its target".
- No macros added, no assets.

## Kept as printed (each confirmed on a zoom)

- **PDF 434**, de la Vallée-Poussin: the display is 1/φ(x) · x/log x. The line above has x/φ(k), so φ(k) is probably meant. There is a comment in the file.
- **PDF 449**: the footnote for Gegenbauer's mark ²²⁶ᵃ is printed with the number "216a". 216a is also the genuine label of Lionnet's note on PDF 447.
  - The note is attached to the mark ²²⁶ᵃ, as `ch18-fn-226a`.
  - A comment records the printed "216a".
- **PDF 449**: "The case k=1 is Sylvester's²⁰⁸" has no full stop. Also "Merten's function", with that apostrophe.
- **PDF 452**: Rogel, "the remainders t−|t|". The page prints vertical bars (900 dpi); [t] is probably meant.
- **PDF 458**: in Li x, the first integral's upper limit is "1−" with no δ.
- **PDF 446**: fn 192 has "Il Boll. Matimatica Giorn." (fn 190 on PDF 445 has "Matematica"), and "1907. 120–1" with a full stop.
- **Footnotes that end without a full stop**: fn 150 (PDF 442), fn 183 (PDF 445) and fn 307 (PDF 457). Fn 173 (PDF 444) ends with a comma.
- **PDF 444**: fn 176 has "(2). 16, 1917–8".
- **PDF 443**: fn 151 has "L'intermediaire", with no accent.
- **Lower-case "l'intermédiaire"**: fns 106 and 128 print it. Other notes have "L'intermédiaire".
- **PDF 453**: Bertrand, "between n−2 and n/2".

## Faint or broken marks (sensible reading kept, with a comment)

- PDF 436, fn 68: "Cf..Genocchi" has a second small dot. Read as "Cf. Genocchi".
- PDF 441: "E. Maillet" has a broken a that looks like ə. Read as Maillet.
- PDF 445: Zsigmondy's "α₁+α₂=β₁−β₂" has a speck under the equals sign. Read as =.
- PDF 446: fn 199 ends with a raised point. Read as a full stop.
- PDF 448: fn 223, "10,▯1883" has a stray mark after the comma.
- PDF 454: Bonolis, "proved that. if": the mark is read as a comma.
- PDF 450: Sylvester²³¹ᵇ, "q₁, . ,qⱼ" is printed with a short ellipsis. Written q_1,\dots,q_j.

## Judgments for the reviewer

- **α or a, settled by shape.**
  - The book's α is a round, heavier bowl with no stem. Its Latin italic a has a stem and a tail.
  - Catalan on PDF 453 prints both side by side: α^aβ^b, "a is the number…". That pair was my reference.
  - Read as **α**:
    - Auric's Π(αᵢ+1) and pᵢ^{αᵢ} (PDF 432).
    - Cunningham's nx+α, α<n, α>1 (PDF 435).
    - Legendre's β²+2(α+β)x…, α²+2αβ+14β², and Escott's "for α=2 … α=3" (PDF 438).
    - Bindoni's and Stasi's 2α (PDF 446) and Vecchi's α−β=N (PDF 446).
    - Gegenbauer's "difference … by α", α−1 (PDF 450).
    - Levi-Civita's "between α and β", Hayashi's α^{jm}, and Pexider's αk (PDF 451).
    - All of Pexider's continuation on PDF 452, including the limits [x/α] and p_α.
    - Bonolis's α (PDF 454) and Märcker's α/a (PDF 454).
  - Read as **Latin a**:
    - Merlin's A(b, a) and 2a (PDF 442), Vecchi's p_{h+a} (PDF 442).
    - Escott's a+210n (PDF 444), Brun's a (PDF 456).
    - The a, b, c of the quadratic forms.
  - Please check Escott's "for α=2" (PDF 438) and Pexider's summation limits (PDF 452), where the glyphs are small.
- **PDF 448, Cesàro, ω₁,…,ω_ν**: the last subscript is tiny. I read it as ν by its v shape at 900 dpi. Latin v is possible.
- **PDF 435, Landau**: t≡−∜log x with the root index γ ("where γ is a constant"). Written `\sqrt[\gamma]{\log x}`.
- **PDF 436, fn 68**: the superscript in "Genocchi^{22, 51} of Ch. XVII" is blurred even at 1200 dpi, and the 51 could be 61. Please check it against ch17 when that chapter is transcribed.
- **PDF 435, "Landau^{46, 47}"**: one printed double mark. It is written as two adjacent fns (46, 47) with no comma between, and a comment records the printed form.
- **PDF 454, "asymptotic^{315–6}"**: a single xref to fn 315, showing "315–6".
- **PDF 444, "Cipolla¹⁷² and¹⁷⁶ Cole¹⁷³ of Ch. I"**: 172 and 173 are Ch. I's footnotes (XREF comments). The bare "and¹⁷⁶" is this chapter's own fn 176 (the note on Cole's test), so the fn is placed there.
- **PDF 455, "Tchebychef's²⁸⁶ result"**: 286 is Markow's paper. The xref goes to fn 286.
- **Unattributed starred items**: "*G. Giovannelli, Sul teorema di Goldbach, Atri, 1913." (PDF 442) is a paragraph of its own with its asterisk kept. "*L. Lorenz" (PDF 448) and "*M. Kössler" (PDF 453) keep their asterisks, which mark works not available to the author.
- **Page references to cited works, not to this book**, are plain text with a comment:
  - Lévy pp. 242–4; Dupré p. 61; Kronecker pp. 442–92 etc.; Hensel's p. 508 (fn *); Gegenbauer (pp. 89–93) and formulas (29)–(36).
  - Also Rogel pp. 1815, 1818; Catalan p. 31; Landau pp. 908–961.
- **PDF 457**: "Diatomic Series" is a section of its own, although the running head on that page reads "Asymptotic Distribution of Primes".

## References to other entries (XREF comments, bare superscripts)

Each is followed by an xref to the chapter:

| reference | PDF |
|---|---|
| ch11 fn 14 (Hacks) | 432 |
| ch10 fn 90 (Pfeiffer) | 435 |
| ch17 fns 22, 51 (Genocchi, in fn 68) | 436 |
| ch17 fn 39 (Lucas) | 436 |
| ch16 fn 30 (Lefébure) | 436 |
| ch16 fns 33, 34 (Bang, in fn 70) | 436 |
| ch7 fn 78 (Zsigmondy) | 436 |
| ch16 fn 62 (Birkhoff and Vandiver) | 436 |
| ch11 fn 35 (Bouniakowsky) | 439 |
| Ch. III fns 7, 18, 24, 85, 106, 273 | 444 |
| Ch. I fns 172, 173 | 444 |
| Ch. VI fn 6 | 444 |
| Ch. VII fn 79 | 444 |
| Ch. X fns 80, 92 | 444 |
| Ch. XIII fn 84 | 444 |
| Ch. XIV fns 26–43, 52, 100, 141 | 444 |
| Ch. XV fns 41, 45 | 444 |
| ch5 formula (5) of Legendre | 447 |
| ch11 fn 22 (Rogel) | 452 |
| ch5 fn 64 (Cesàro) | 453 |
| ch11 fn 12 (Gegenbauer) | 453 |
| ch13 papers 62–81 | 453 |
| ch19 papers 42–44 | 458 |

Mentions of "Ch. XVII", "Ch. XIX" and "Chapter III" without a footnote number are xrefs to the chapter.

## Renumbered divisions

None. The sections are unnumbered in print, and PreTeXt numbers them 18.1–18.15. Nothing in the book cites them by number.

## Conventions to add

- **Raised decimal point** (0·921Q, PDF 457): `0{\cdot}921`. A baseline decimal point stays a period.
- **Lunate ε** (Tchebychef's ε, Haussner's ϵ): `\epsilon`.
- **Fraktur G** (Landau's 𝔊ₙ, PDF 441): `\mathfrak{G}`.
- **Prime-type superscript before a subscript** ({P^2}_{2n}, {p^2}_h, {P^2}_{x+1}, {p^2}_{n+1}): written with braces as printed.

## Open questions

None that need a person beyond the reviewer checks above.
