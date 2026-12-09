# Code: What My Notebook Does

All of my code is in one notebook, `multilingual_tokenization.ipynb`, in the main repo. This page walks through it in order, so someone can follow what I did without reading every cell. The notebook has six sections, and this page uses the same ones.

The basic idea is simple. I take a set of sentences, split each one with several tokenizers, count the pieces, and compare the counts. Most of the code is about doing that carefully: making the text clean, making the comparison fair, and making the results repeatable.

## 1. Setup

**Settings lists.** At the top I made three lists: which tokenizers, which languages, and which datasets to use. Everything below reads from these lists. My first, bigger version had ten tokenizers and eight languages. Changing the tokenizer list let me narrow the current report to five methods. The full results from the earlier notebook stayed in `outputs/full/`.

**Installs and imports.** The notebook installs the libraries it needs. Most versions are pinned and a few use ranges. These settings help keep runs comparable.

**Constants and helpers.** I set the random seed to 42, so the random Tatoeba sample is the same every run. I also wrote small helper functions for cleaning text and saving tables.

## 2. Data

**FLORES-200.** I load the `devtest` part, which has 1,012 sentences. The same sentences exist in every language, so row 17 in English is the translation of row 17 in Hindi. I keep that row number as a `pair_id`. I check that every language I want is in the data, and I drop any row where a language is missing (none were).

**Cleaning.** I apply Unicode NFC to every sentence. Some characters can be stored in more than one way even though they look identical. NFC puts canonically equivalent character sequences in the same form before I count them. I don't change capital letters or punctuation.

**Tatoeba.** This one was harder to load. I first tried two Hugging Face versions. One needed a login and the other uses a loading script that my library version doesn't support. So the notebook falls back to the public Helsinki-NLP v2023-09-26 test file on GitHub. The code tries each source in turn and keeps a note of which ones failed.

Tatoeba rows are English–Hindi pairs. I apply NFC, drop blank rows and exact duplicate pairs, and then randomly pick 1,000 pairs with seed 42. I also keep the original row numbers so the sample can be checked later.

**Romanized Hindi.** I make a second copy of every Hindi sentence written in Latin letters, using the `indic-transliteration` library with the IAST scheme. This runs on both datasets. Each romanized sentence keeps the same English partner as its Devanagari version, so the two can be compared directly. The notebook prints a few before-and-after rows so I can see that it worked.

## 3. Tokenizers

I compare five methods.

- **Whitespace words** splits on whitespace and counts the pieces.
- **Unicode code points** counts the individual Unicode code points, excluding whitespace.
- **GPT-2, mBERT and XLM-R** are loaded from Hugging Face. I pin a specific revision of each one, so everyone gets the same tokenizer files.

For each tokenizer, the notebook reads its vocabulary size straight from the loaded tokenizer and saves it to a small table. The two baselines have no vocabulary, so those show "n/a" in the charts.

When I count tokens, I leave out the special start and end markers that some tokenizers add automatically. I only want to count the pieces of the sentence itself.

I also wrote a small helper function that shows exactly how a tokenizer splits one sentence, piece by piece. I use it for the [Examples](Examples) page.

## 4. Results (the counting)

This is the part that does the measuring. For every sentence, in every language, with every tokenizer, the notebook counts the tokens. From those counts it works out:

- the average tokens per sentence,
- the average tokens per whitespace word,
- the **ratio to English**, and
- the unknown-token rate for the tokenizers that use that measure.

**How the ratio is calculated.** For one sentence and one tokenizer, I divide the Hindi (or Marathi, or German) token count by the English count for the same sentence. Then I average those ratios over all sentences. On FLORES, "the same sentence" means the same `pair_id`. On Tatoeba, it means the English partner in the same pair. The datasets have different English reference sentences, and some of the Tatoeba references repeat. The ratios compare each Hindi sentence with its own English partner.

Averaging per-sentence ratios is not the same as dividing two averages, so the ratio charts can differ slightly from dividing the tokens-per-sentence numbers. For example, 198.31 / 26.72 is about 7.42 for GPT-2 on Hindi, and the chart shows a mean of 7.51 for the paired ratios.

The notebook saves the summary tables as CSV files and as one Markdown file in `outputs/`.

## 5. Charts

The notebook draws and saves five charts: three ratio charts (Hindi, Marathi and German; Hindi in two scripts; Hindi on FLORES vs. Tatoeba) and two bar charts of raw averages (per sentence and per word). I gave each language a different colour *and* a different shape or pattern, so the charts don't depend on colour alone. The ratio charts use a log scale. Chart-by-chart explanations are on the [Results](Results) page.

## 6. Notes

The last section has the segmentation examples, a written summary of the main patterns, the limitations, and the cell that saves the tables.

## What I checked

When I narrowed the main report from seven methods to five, the AI coding agent reran the notebook and compared the new tables with the previous ones. Every retained data row matched exactly. The agent also checked that the chart labels were readable and nothing was cut off. I describe how I used AI in [Reproduce](Reproduce#how-i-made-this).
