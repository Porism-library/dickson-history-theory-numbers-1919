# Notes: Subject index (entry `subject-index`)

## What was done

- Read job, skill (SKILL.md, scans.md, pitfalls.md), conventions, and the Author index's
  file for the book's index layout.
- Pass 1: manifest written (`manifest.md`).
- Pass 2: `source/entries/subject-index.ptx` from the OCR (`./scan pagetext 502 504`) checked
  entry by entry against 300-dpi zooms of each column, with 600-dpi zooms of every formula
  and doubtful mark. Page comments for pp. 484, 485, 486 (PDF 502, 503, 504).
- Pass 3: `./scan validate` — clean; every reference has its target (the entry has no xrefs).
- No macros added; no figures; no displays (0 per page, 0 in the file); no xml:ids beyond the root.

## Layout decisions (reviewer, please check)

- One `<p><ul cols="3">` per printed page, an `li` per printed entry, entries broken between
  columns joined (Quadratic residues, PDF 504 col. 1→2). Blank lines between initial letters
  dropped, as in the Author index.
- A sub-entry's ditto rules are kept as rules: each printed rule is written `<mdash/><mdash/>`
  whatever its printed length (short rules in "— — — — — Jordan", PDF 502; "Sum of divisors
  — — — — — integers", "— — four squares", PDF 504), rules printed apart separated by
  spaces. The count of rules is as printed. The alternative (nested lists, words restored)
  would mean interpreting what each rule stands for; I did not do it.
- Apostrophes written `<rsq/>`.

## Marks kept at their sensible reading (comments in the file)

- PDF 502, Euler's constant: "136. 281–3" — worn mark after 136, read as comma.
- PDF 502, Congruence ——, higher / identical: specks on the rules, ignored.
- PDF 503, "Highly composite number,|323": stray vertical rule (spacing lead), ignored; space supplied.
- PDF 504, Quotient (a^{φ(m)}−1)/m: the opening parenthesis of the exponent is broken (speck); supplied.
- PDF 504, "463–4 ⁏": speck after, ignored.
- PDF 504, Wilson's theorem "generalizat.on": broken i, read "generalization".
- PDF 503, "W i l-son's": letterspaced at line end, written "Wilson's".
- PDF 502, "Complementaryfractions", "Cyclotomicfunction": tight spacing, written with spaces.

## Looks wrong in the original (kept as printed, zoom-confirmed)

- PDF 503: "Highest prime power in *m*.!" — written `<m>m.!</m>`.
- PDF 503: "Möbius' (Merten's) function".
- PDF 504: "Superfluos, 3, 4"; "Überflussig, 3".

## Typography normalised

- Upright letters in formulas set as math italic: "≡c (mod m)" (PDF 502), "Excess E" (PDF 502),
  "aⁿ±bⁿ" under Factors (PDF 502; italic under Primitive divisor, PDF 504), final m of
  "(a^{φ(m)}−1)/m" (PDF 504), x of "[x]" (PDF 504).
- Euler's ∫n (Symbols, PDF 504) written `\int n` per conventions.
- Page ranges with en dashes `<ndash/>`; "361‑‑5" (PDF 504, a doubled-looking dash) as an en dash.
- Legendre–Jacobi and Quasi–Mersenne printed with an en dash (zoom-confirmed): `<ndash/>`.

## Renumbered divisions

None.

## Conventions to add

- Ditto rules in the indexes: one printed rule = `<mdash/><mdash/>` (proposed; Author index has none).

## Open questions

None that change the sense.
