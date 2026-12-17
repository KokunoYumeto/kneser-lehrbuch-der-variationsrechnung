# Adolf Kneser, *Lehrbuch der Variationsrechnung* — German text, English and Chinese translations

Adolf Kneser's textbook of the calculus of variations (Braunschweig: Vieweg, 1900): the German text, an English
translation and a Simplified Chinese translation.

| | PDF | LaTeX |
| --- | --- | --- |
| German | [PDF](pdf/Kneser_Lehrbuch_der_Variationsrechnung_German.pdf) (241 pages) | [LaTeX](tex/Kneser_Lehrbuch_der_Variationsrechnung_German.tex) |
| English | [PDF](pdf/Kneser_Lehrbuch_der_Variationsrechnung_English.pdf) (234 pages) | [LaTeX](tex/Kneser_Lehrbuch_der_Variationsrechnung_English.tex) |
| Simplified Chinese | [PDF](pdf/Kneser_Lehrbuch_der_Variationsrechnung_Chinese.pdf) (210 pages) | [LaTeX](tex/zh-hans/Kneser_Lehrbuch_der_Variationsrechnung_Chinese.tex) |

## Completeness

All three readers contain the whole book: the title page, the preface, the table of contents, the list of worked
problems, all 69 sections in eight parts, the bibliography, Kneser's list of errata and the addendum to it.

- The German is a diplomatic transcription. Spelling, notation and misprints are kept as printed. Kneser's list of
  errata is transcribed as printed; its corrections are not carried into the text.
- The 24 figures are reproduced from the scan. Figure 20 is low-resolution in the scan (416 × 214 pixels).
- The readers do not mark the page breaks of the 1900 print. The page numbers in the table of contents and in
  Kneser's cross-references refer to the print.

## How it was made

The German text was transcribed from a scan of the 1900 print, and translated into English and Chinese, by AI
(OpenAI models working in Codex, before 24 October 2026, at reasoning effort ultra). The Chinese was translated from the German, with the English as an aid. Floris Alderliefste, who coordinated the edition, checked much of the German and the
English by eye against the print during production. The Chinese was translated from the same LaTeX
transcription, with its formulas carried over from it; its Chinese wording has not been checked by a reader of Chinese.

## Checks

- During production the transcription was checked against the scan by AI. When the Chinese translation was made,
  the German from the preface to printed page 226 was compared with the print again; this found and corrected two
  formula errors.
- On 27 October 2026 Claude Opus 5.5 (Anthropic) at effort max compared the formulas of §30 and printed pages 151, 166, 246, 269
  and 278–280 with the scan. It found that the function Λ of §30 had been read as 𝒜 throughout the section
  (17 places) and that three integrals over the boundary curve 𝔏 on page 279 had ℭ instead. Both are corrected in
  all three languages.
- On 17 December 2026 Floris Alderliefste compared printed pages 146–147, 238–239 and 272–273 with the German and
  the English of this edition, chiefly the formulas, the matrix tables and the Fraktur letters, and saw no errors.
- Printed pages 227–313 have not had a second complete comparison with the print. Expect occasional misread
  symbols there, most likely among the Fraktur letters.

## Status

The book is complete in all three languages. Errors may remain in the transcription and the translations;
corrections are welcome through the
[issues page](https://github.com/KokunoYumeto/kneser-lehrbuch-der-variationsrechnung/issues).

## Source

The transcription follows the Google digitization of the University of Michigan copy, on the Internet Archive as
[lehrbuchdervari00knesgoog](https://archive.org/details/lehrbuchdervari00knesgoog).

## Building

Run `xelatex` twice on the German and the English in `tex/` (with the Noto Serif font installed). Run `lualatex` twice
on the Chinese in `tex/zh-hans/`; it uses the Fandol fonts of the TeX distribution, of which `tex/zh-hans/fonts/` holds
copies. (Until 16 December 2026 the Chinese was built with XeLaTeX; in that PDF some readers showed no Chinese text and
none could be copied from it, so it is now built with LuaLaTeX. The words are the same.)

## Rights

Kneser's text is in the public domain. The transcription, translations and typesetting are dedicated to the public
domain under [CC0 1.0](LICENSE). The Fandol fonts in `tex/zh-hans/fonts/` are under the GPL with a font exception;
see the `README` and `COPYING` files there.

---

[Sponsor this work](https://github.com/sponsors/KokunoYumeto)
