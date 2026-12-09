# Code: What My Notebook Does

All of my code is in one notebook, `multilingual_tokenization.ipynb`, in the main repo. This page walks through it in order, so someone can follow what I did without reading every cell. The notebook has six sections, and this page uses the same ones.

The basic idea is simple. I take a set of sentences, split each one with several tokenizers, count the pieces, and compare the counts. Most of the code is about doing that carefully: making the text clean, making the comparison fair, and making the results repeatable.

## 1. Setup

**Settings lists.** At the top I made three lists: which tokenizers, which languages, and which datasets to use. Everything below reads from these lists. My first, bigger version had ten tokenizers and eight languages. Changing the tokenizer list let me narrow the current report to five methods. The full results from the earlier notebook stayed in `outputs/full/`.

**Installs and imports.** The notebook installs the libraries it needs. Most versions are pinned and a few use ranges. These settings help keep runs comparable.

**Constants and helpers.** I set the random seed to 42, so the random Tatoeba sample is the same every run. I also wrote small helper functions for cleaning text and saving tables.

## 2. Data

**FLORES-200.** I load the `devtest` part, which has 1,012 sentences. I keep the zero-based original `devtest` row index as `pair_id` to match each translation to English. I check that every language I want is in the data, and I drop any row where a language is missing (none were).

**Cleaning.** I apply Unicode NFC to every sentence. Some text looks the same even when it is stored as different sequences of code points. NFC puts canonically equivalent sequences in the same form before I count them. I don't change capital letters or punctuation.

**Tatoeba.** This one was harder to load. I first tried two Hugging Face versions. One needed a login and the other uses a loading script that my library version doesn't support. So the notebook falls back to the public Helsinki-NLP v2023-09-26 test file on GitHub. The code tries each source in turn and keeps a note of which ones failed.

Tatoeba rows are English–Hindi pairs. I normalize the text with NFC, drop blank pairs, and remove exact English–Hindi duplicates. A language pair needs at least 500 usable rows. I keep all eligible rows up to 1,000, or sample 1,000 with seed 42 if there are more. For this test split, IDs have the form `eng-hin:test:<row index>`.

**Hindi (romanized, rule-based).** I make a second copy of every Hindi sentence written in Latin letters, using the `indic-transliteration` library with the IAST scheme. This runs on both datasets. Each romanized sentence keeps the same English partner as its Devanagari version, so the two can be compared directly. The notebook prints a few before-and-after rows so I can see that it worked.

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
- the unknown-token rate. I calculate the unknown-token rate as 100 × total unknown tokens ÷ total tokens within each group. I report it for mBERT and XLM-R, including measured zeros. It is blank for GPT-2 and the two baselines, or when there are no tokens to divide by.

**How the ratio is calculated.** For one sentence and one tokenizer, I divide the Hindi (or Marathi, or German) token count by the English count for the same sentence. I export the mean and median of the per-sentence ratios and plot only the mean. On FLORES, "the same sentence" means the same `pair_id`. On Tatoeba, it means the English partner in the same pair. The datasets have different English reference sentences, and some of the Tatoeba references repeat. The ratios compare each Hindi sentence with its own English partner.

Averaging per-sentence ratios is not the same as dividing two averages, so the ratio charts can differ slightly from dividing the tokens-per-sentence numbers. For example, 198.31 / 26.72 is about 7.42 for GPT-2 on Hindi, and the chart shows a mean of 7.51 for the paired ratios.

The notebook saves the summary tables as CSV files and as one Markdown file in `outputs/`.

## 5. Charts

The notebook draws and saves five charts: three ratio charts (Hindi, Marathi and German; Hindi in two scripts; Hindi on FLORES vs. Tatoeba) and two bar charts of raw averages (per sentence and per word). I used different markers and patterns in each chart, so the charts don't depend on colour alone: languages in the main ratio chart, the two forms of Hindi in the romanization chart, the datasets in the FLORES vs. Tatoeba chart, and colours plus hatch patterns in the two bar charts. The ratio charts use a log scale. Chart-by-chart explanations are on the [Results](Results) page.

## 6. Notes

The last section has the segmentation examples, a written summary of the main patterns, the limitations, and the cell that saves the tables.
