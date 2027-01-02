# Adolf Kneser, *Lehrbuch der Variationsrechnung* (1900) — German text, English and Chinese translations

Adolf Kneser's textbook of the calculus of variations (Braunschweig: Friedrich Vieweg und Sohn, 1900): the German text, an English translation and a Simplified Chinese translation, made by AI. D. H. Delphenich also translated all 69 sections of the 1900 edition. His undated *The Calculus of Variations* is online in [Part I, §§1–47](https://www.neo-classical-physics.info/uploads/3/4/3/6/34363841/kneser_-_calc_var_i.pdf) and [Part II, §§48–69 and bibliography](https://www.neo-classical-physics.info/uploads/3/4/3/6/34363841/kneser_-_calc_var_ii.pdf). We came to know this translation only after our own was made. Kneser’s corrections and his addendum (pp. 312–313), which are not in it, stand in this reader.

**Reader in German, English and Chinese, 29 December 2026:** [PDF](reader_german_english_chinese/Kneser_Lehrbuch_der_Variationsrechnung_German_English_Chinese_Reader.pdf) (633 pages) · [LaTeX source](reader_german_english_chinese/source/) · [Hexagon 2612.03253](https://hexagonmath.org/2612.03253) (German and English)

**For the phone:** [read](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Kneser_Calculus_of_Variations_original_and_English.epub) (EPUB, 1.1 MB) · [to be read aloud](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Kneser_Calculus_of_Variations_English_to_listen_to.epub) · [all books for the phone](https://kokunoyumeto.github.io/mathematical-classics-epub/)

The reader holds the whole book three times: title page, preface, table of contents, list of worked problems, all 69 sections in eight parts, the bibliography, and the author's lists of errata. The contents, the page numbers of the print in the margin and the letters at the head of each page link the three texts to each other. The 24 figures are redrawn in TikZ. An appendix gives a German–English and a German–Chinese glossary with references, guides to the notation, a list of persons, and a list of the 106 misprints of the print. The glossary is also here as a table, with English and Chinese: [glossary.tsv](glossary.tsv).

**The words, side by side.** The glossary of this book is not a list for it alone: [the German words of all our books side by side](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/glossaries/side-by-side/german.md) shows where the same word occurs in several of our books, what each has for it, and why, where they differ. Since 29 December 2026 that table is also the common list from which our translations start: one English word for one meaning, and the authors' own words kept with a note. Where this book has another English word for the same meaning, its next version takes the common one: 2 words (Functionaldeterminante: Jacobian; geodätische Linie: geodesic line). All our glossaries stand together in [one collection](https://github.com/KokunoYumeto/mathematical-glossaries), where you can [look up a word](https://kokunoyumeto.github.io/mathematical-glossaries/) in all of them.

- The German keeps the spelling, the notation and the misprints of the print. A small circle marks a misprint and leads to the list. The author's own corrections are listed there and not carried into the text.
- The running text of the English is new since 24 December 2026. The first translation was accurate, but often stiff; it is kept beside the new one, with [passages in three columns](translation/english_2026-12-24/Kneser_Before_and_After.pdf) and the [full instructions to the translator](translation/english_2026-12-24/INSTRUCTIONS.txt) ([how the new English was made](translation/english_2026-12-24/README.md)).
- The German has been read whole against the print, and the English and the Chinese whole against the German ([record of the proofreading](proofreading/README.md)).

## How it was made

OpenAI GPT-5.6 Sol, working in Codex at reasoning effort ultra, transcribed the German text from a scan of the print and translated it into English and Chinese between August and October 2026. The Chinese was translated from the German, with the English as an aid. Floris Alderliefste, who coordinated the edition, checked much of the German and the English by eye against the print during production.

Claude Opus 5.5 (Anthropic) at effort max compared §30 and seven printed pages with the scan on 27 October 2026, and single formulas again in December. On 17 December 2026 Floris Alderliefste compared printed pages 146–147, 238–239 and 272–273 with the German and the English, chiefly the formulas, the matrix tables and the Fraktur letters, and saw no errors. Claude Fable 5.2 (Anthropic) at effort max made a form of the texts for pdfLaTeX in December 2026.

On 22 December 2026 three runs of Claude Opus 5.6 (Anthropic) at effort high compared the whole German with the print, and one of them transcribed printed pages 227–262 anew. Two further runs at effort high read the whole first English and the whole Chinese against the German. Claude Opus 5.6 at effort max judged their findings, corrected the three texts, translated §§ 35–42 into Chinese anew, redrew the figures, compiled the glossaries, the notation guides and the list of misprints, and made the reader.

On 24 December 2026 GPT-6.2 Sol (OpenAI) at reasoning effort max translated the running text into English anew. Six runs of Claude Opus 5.6 at effort high compared it with the German, and Claude Opus 5.6 at effort max entered their corrections and 28 further misprints of the print.

OpenAI GPT-6.3 Astra in Codex at reasoning effort ultra compared the coverage and selected readings of Delphenich’s translation with this edition on 29 December 2026. In §26, for instance, this edition calls the *Evolvente* an involute. Delphenich calls it an evolvent. Errors may remain. Corrections are welcome through the [issues page](https://github.com/KokunoYumeto/kneser-lehrbuch-der-variationsrechnung/issues).

## Earlier files

The three files below are the versions of October to December 2026, one for each language. **The texts of the reader supersede them**; they do not have the corrections of 22 December 2026 and the new English of 24 December 2026.

| | PDF | LaTeX |
| --- | --- | --- |
| German | [PDF](pdf/Kneser_Lehrbuch_der_Variationsrechnung_German.pdf) (241 pages) | [LaTeX](tex/Kneser_Lehrbuch_der_Variationsrechnung_German.tex) |
| English | [PDF](pdf/Kneser_Lehrbuch_der_Variationsrechnung_English.pdf) (234 pages) | [LaTeX](tex/Kneser_Lehrbuch_der_Variationsrechnung_English.tex) |
| Simplified Chinese | [PDF](pdf/Kneser_Lehrbuch_der_Variationsrechnung_Chinese.pdf) (210 pages) | [LaTeX](tex/zh-hans/Kneser_Lehrbuch_der_Variationsrechnung_Chinese.tex) |

They build with `xelatex` (German and English, with the Noto Serif font installed) and `lualatex` (Chinese, with the Fandol fonts of the TeX distribution, of which `tex/zh-hans/fonts/` holds copies). In them the 24 figures are pictures from the scan.

## Source

The transcription follows the Google digitization of the University of Michigan copy, on the Internet Archive as [lehrbuchdervari00knesgoog](https://archive.org/details/lehrbuchdervari00knesgoog).

## Building the reader

Run `pdflatex main.tex` in `reader_german_english_chinese/source/` until the references settle (three runs). No Chinese fonts are needed: the shapes of the characters (Noto Serif CJK, SIL Open Font License 1.1) stand in the source.

## Rights

Adolf Kneser died in 1930, and the book appeared in 1900. It is in the public domain in the European Union and in the United States. The transcription, translations and typesetting are dedicated to the public domain under [CC0 1.0](LICENSE). The letter shapes in `zh-glyphs.tex` come from Noto Serif CJK (SIL Open Font License 1.1). The Fandol fonts in `tex/zh-hans/fonts/` are under the GPL with a font exception; see the `README` and `COPYING` files there.

---

[Sponsor this work](https://github.com/sponsors/KokunoYumeto)
