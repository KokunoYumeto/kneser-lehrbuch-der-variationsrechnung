# *Lehrbuch der Variationsrechnung*: the English of 24 December 2026

The first English of this book (August to October 2026) was accurate, but often stiff. On 24 December 2026 the running text was translated again from the German, preface included.

- [Kneser_Before_and_After.pdf](Kneser_Before_and_After.pdf): the preface and eight other places in three columns, the German, the first English and the new English.
- [Kneser_English_first_translation.tex](Kneser_English_first_translation.tex): the whole first translation as it stood on 22 December 2026. It is the file `english.tex` of the reader's LaTeX source of that day.
- [INSTRUCTIONS.txt](INSTRUCTIONS.txt): the full instructions to the translator, with the glossary.

The new text is in the [reader](../../reader_german_english_chinese) in German, English and Chinese.

## How it was made

- **Translation:** GPT-6.2 Sol (OpenAI) at reasoning effort max, OpenAI Batch API, 8 requests, $2.11. It received whole paragraphs, with the displayed formulas in their places in the sentence, and returned the English words and the marks of the formulas; a script put the formulas back unchanged. The headings, the table of contents and the list of problems were brought into line with the new text by Claude Opus 5.6 (Anthropic) at effort max. The bibliography and the author's own corrections keep the first translation.
- **What the instructions ask:** every sentence in full, nothing added and nothing left out; mistakes of the original translated as they stand and reported; the author as they would speak today, neither old-fashioned nor slangy; their images kept; exactly as formal as they meant to sound; technical words after the glossary; negations, conditions and quantifiers with their exact force.
- **Reading:** six readers (Claude Opus 5.6 at effort high) compared all of the new English with the German, sentence by sentence. Forty-two mistakes had been put into their copies on purpose, and they found all 42. They reported 110 places, the 42 and the misprints of the print among them; Claude Opus 5.6 at effort max looked at each of them and corrected the text where they were right.
- **Formulas:** compared with the German by script. They are the same, apart from ordinal numbers and the comma or full stop that the English sentence needs at the end of a formula.
- **Misprints of the print:** 28 more were found in this reading and in the translator's reports, and looked up in the scan. They are marked in all three languages and listed in the reader and in [misprints_of_the_print.tsv](../../proofreading/misprints_of_the_print.tsv), which has 106 rows. One of them is a mistake in the mathematics, on p. 86: equation (65) always has exactly two finite roots, a negative and a positive one. Kneser's conclusion there does not depend on it.

All of this is dedicated to the public domain under [CC0 1.0](../../LICENSE).
