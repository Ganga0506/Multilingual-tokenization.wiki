# Methods

## Datasets

**FLORES-200.** Sentences released by Meta AI and translated into 200 languages. I used the 1,012 sentences in the `devtest` part. They are the same sentences in every language, so for each sentence I can compare Hindi, Marathi, or German to the English version of exactly the same sentence. I keep the zero-based original `devtest` row index as `pair_id`. I cleaned the text with Unicode NFC and kept capital letters and punctuation.

**Tatoeba.** A website where volunteers write and translate sentences, and many of the sentences are short and casual. That makes it a useful contrast with FLORES, which is formal translated text. I used English–Hindi pairs from the public Helsinki-NLP v2023-09-26 test file on GitHub. Two Hugging Face versions didn't work for me (one needed a login, and the other used a loading script my library version doesn't support). I normalize the text with NFC, drop blank pairs, and remove exact English–Hindi duplicates. A language pair needs at least 500 usable rows. I keep all eligible rows up to 1,000, or sample 1,000 with seed 42 if there are more. For this test split, IDs have the form `eng-hin:test:<row index>`.

The Tatoeba sample has its own English reference sentences, and some repeat. To compare datasets, I use each Hindi sentence’s ratio to its own English partner.

## Languages

| Language | Why I picked it |
|---|---|
| English | The reference everything is compared to |
| Hindi | The main language of the project |
| Hindi (romanized, rule-based) | Same sentences in Latin letters, to see how much the script matters |
| Marathi | Same script as Hindi, different language |
| German | A language written in Latin letters like English, but not English |

Romanized Hindi was made with the `indic-transliteration` library using the IAST scheme (version 2.3.75). IAST is a fixed rule set that uses marks like ā and ṇ. It is **not** how people casually type Hindi online ("Hinglish"), where spelling varies a lot.

## Tokenizers

| Method | Type | Vocabulary size | Trained on |
|---|---|---|---|
| Whitespace words | Baseline I wrote | none | none |
| Unicode code points | Baseline I wrote | none | none |
| GPT-2 | Byte-level BPE | 50,257 | [no separate public description of the tokenizer's training text](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf) |
| mBERT | WordPiece | 119,547 | [Smoothed multilingual Wikipedia word counts](https://github.com/google-research/bert/blob/master/multilingual.md#data-source-and-sampling) |
| XLM-R | Unigram (SentencePiece) | 250,002 | [Multilingual filtered Common Crawl text](https://aclanthology.org/2020.acl-main.747.pdf) |

The two baselines are there to show whether Hindi is just longer text. Whitespace words counts space-separated words. The code-point baseline counts Unicode code points, excluding whitespace. I chose GPT-2, mBERT, and XLM-R because they are three different methods (BPE, WordPiece, Unigram) and because the model documentation describes different language coverage.

## What I measured

- **Tokens per sentence:** the average number of tokens.
- **Tokens per whitespace word:** tokens divided by space-separated words, per sentence, then averaged. Spaces are only a rough way to count words.
- **Ratio to English:** for the same sentence and tokenizer, the other language's token count divided by the English one. A ratio of 1.00 means equal and 2.00 means twice as many. I export both the **mean and median of the per-sentence ratios** and plot only the mean. This is not the same as dividing the two averages, so the ratios in the charts can differ a little from dividing the tokens-per-sentence numbers.
- **Unknown-token rate:** I calculate the unknown-token rate as 100 × total unknown tokens ÷ total tokens within each group. I report it for mBERT and XLM-R, including measured zeros. It is blank for GPT-2 and the two baselines, or when there are no tokens to divide by.

Token counts leave out the special start and end markers that tokenizers add automatically.
