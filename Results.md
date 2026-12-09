# Results

This is the main part of my project. Each section shows one chart and goes through it in four steps:

- **How to read it:** what the chart shows.
- **What I see:** what the numbers say.
- **Why this might happen:** my explanation. These are ideas, not proven facts.
- **What I can't conclude:** where my data stops.

## How to read the charts

There are two kinds of chart.

**Ratio charts** show the *mean of the per-sentence ratios to English*. For one sentence and one tokenizer, the ratio is the other language's token count divided by the English count for the same sentence. A ratio of 1 means the same number of tokens, and 2 means twice as many. The dashed line marks 1, and dots further to the right mean more tokens than English. The horizontal axis is a **log scale**, so the gap from 1 to 2 is the same size as the gap from 2 to 4 and from 4 to 8. The number in brackets next to a tokenizer is its vocabulary size.

**Bar charts** show raw averages. They are useful because a ratio can hide how big the actual numbers are.

Here is every ratio in one table, so the charts are easier to follow.

| Tokenizer | Hindi (FLORES) | Marathi | German | Hindi, romanized | Hindi (Tatoeba) |
|---|---|---|---|---|---|
| Whitespace words | 1.18 | 0.88 | 1.00 | 1.18 | 1.14 |
| Unicode code points | 0.96 | 1.04 | 1.20 | 1.17 | 1.03 |
| GPT-2 BPE | 7.51 | 7.94 | 2.16 | 3.33 | 6.27 |
| mBERT WordPiece | 1.79 | 1.99 | 1.27 | 2.41 | 1.76 |
| XLM-R Unigram | 1.25 | 1.22 | 1.17 | 2.14 | 1.20 | cell from outputs/ratio_summary.csv (mean of pair-level ratios, 2 decimals). Check the other numbers in this table against it too.]]

## 1. The baselines: is Hindi just longer text?

![Mean tokens per sentence](images/average_tokens_per_sentence.png)

**How to read it.** I start with the two baselines because they don't use a trained tokenizer. They show whether Hindi is simply a longer way to write the same thing. The top group of bars is whitespace words, and the second group is Unicode code points (characters, not counting spaces).

**What I see.** The Hindi sentences have about 25.3 space-separated words, against 21.6 for English, so Hindi has more words (a ratio of about 1.18). But Hindi has about 105 characters against 110 for English, so slightly fewer (a ratio of about 0.96). The two measures point in opposite directions. Neither shows a gap on the scale of GPT-2’s token counts.

**Why this might happen.** Hindi writes small grammar words like का, में and को as separate words, which raises the word count. I did not test how much this explains the word count or why the code-point count comes out slightly lower.

**What I can't conclude.** Counting words by spaces is a rough tool, and languages don't draw word boundaries the same way. The baselines tell me Hindi isn't much longer *as text*, which is all I use them for. The much larger GPT-2 ratio comes from how that tokenizer splits these sentences.

## 2. Hindi vs. English, by tokenizer

![Hindi, Marathi and German ratios to English](images/ratios_to_english.png)

**How to read it.** This is my main chart. For now, look only at the circles (Hindi). Each row is a tokenizer, and the position of the circle is the mean Hindi-to-English token count ratio.

**What I see.** The three real tokenizers are very far apart. GPT-2 is at about 7.5, so a Hindi sentence needs about 7.5 times as many tokens as the English one. mBERT is at about 1.8 and XLM-R at about 1.25. Both baselines are close to 1, which matches the section above.

**Why this might happen.** GPT-2 works on bytes, and every Devanagari character takes 3 bytes in UTF-8, while an English letter takes 1. With no merges, a byte-level tokenizer would use one token per byte. The Hindi example on the [Examples](Examples) page has 301 UTF-8 bytes and 182 GPT-2 tokens. The saved pieces show that some tokens span several bytes and others contain only part of a character. I did not measure merge frequency or verify a separate training corpus for GPT-2’s tokenizer.

mBERT and XLM-R were trained on text from many languages, including Hindi. That could explain why common Hindi words are short in their vocabularies. XLM-R also has the biggest vocabulary of the three (250,002 pieces, against 119,547 for mBERT and 50,257 for GPT-2).

**What I can't conclude.** The three tokenizers differ in method, vocabulary size and training text all at the same time. So I can't say which of those makes XLM-R better than mBERT, or mBERT better than GPT-2. The tokenizer table on the [Methods](Methods) page shows the three differences side by side.

## 3. The raw numbers behind the ratios

![Mean tokens per sentence](images/average_tokens_per_sentence.png)

**How to read it.** This is the bar chart from section 1, now looking at the three real tokenizers. Each group of bars is one tokenizer, with one bar per language.

**What I see.** A ratio only compares a tokenizer with *itself*, so it hides how the tokenizers compare with each other. In raw numbers, GPT-2 needs 198.31 tokens for a Hindi sentence, mBERT 50.61 and XLM-R 37.77. So XLM-R uses about 5 times fewer tokens than GPT-2 on the same Hindi text, and mBERT about 4 times fewer.

The English bars tell a different story. GPT-2 needs 26.72 tokens for English, mBERT 28.53 and XLM-R 30.30. So GPT-2 is actually the *cheapest* of the three on English, and the two multilingual tokenizers spend a bit more (about 7% more for mBERT and 13% more for XLM-R).

**Why this might happen.** Part of why GPT-2's Hindi ratio is so large is that its English count is small. The multilingual tokenizers seem to give up a little efficiency on English to cover more languages. I did not test that trade-off with controlled training data and vocabulary sizes.

**What I can't conclude.** I measured counts, not quality. A tokenizer with a bigger vocabulary might make a model bigger or slower in other ways that my project doesn't look at.

## 4. Tokens per word

![Mean tokens per whitespace word](images/average_tokens_per_word.png)

**How to read it.** For each sentence I divide the token count by the number of space-separated words, then average. A value of 1 means one token per word, and 5 would mean each word is split into five pieces. Whitespace words are always 1.00 by definition.

**What I see.** English costs 1.24 to 1.41 tokens per word for the three real tokenizers. Hindi costs 7.87 for GPT-2, 2.02 for mBERT and 1.51 for XLM-R. So under XLM-R, Hindi words are about as cheap as English words (1.51 vs. 1.41), while under GPT-2 a single Hindi word is split into nearly eight pieces on average. The code point baseline shows that Hindi words are about 4.2 characters long and English words about 5.1, so GPT-2's eight pieces per Hindi word means it is splitting words into pieces smaller than a character in some places.

**Why this might happen.** A Devanagari code point takes 3 bytes, so a byte-level tokenizer can split it into several pieces. The [Examples](Examples) page shows those pieces for one full sentence.

**What I can't conclude.** This is the least fair measure across languages, because languages don't mark word boundaries the same way. Marathi is a good example. It has fewer space-separated words than English (18.8 vs. 21.6 per sentence), and GPT-2 averages 11.22 tokens per whitespace word in Marathi. That larger per-word value depends in part on the smaller word count used as the denominator. I'd trust the per-sentence ratios more than this chart for comparing languages.

## 5. Marathi and German

![Hindi, Marathi and German ratios to English](images/ratios_to_english.png)

**How to read it.** This is the same chart as in section 2, now looking at the squares (Marathi) and triangles (German). I picked Marathi because it uses the same Devanagari script as Hindi but is a different language. I picked German because it uses Latin letters like English but is a different language.

**What I see.** Marathi lands close to Hindi for GPT-2 (about 7.9 vs. 7.5) and mBERT (about 2.0 vs. 1.8). For XLM-R it is almost the same (1.22 vs. 1.25). In raw numbers, GPT-2 uses 209.95 tokens for a Marathi sentence and 198.31 for a Hindi one.

German is cheaper than Hindi for all three tokenizers: about 2.2 for GPT-2, 1.27 for mBERT and 1.17 for XLM-R. But GPT-2 still uses 57.24 tokens for a German sentence against 26.72 for English. So even a Latin-script language costs more than twice as much as English under GPT-2. On the code point baseline, German is above 1 as well (about 1.20), because German words are longer (6.17 characters per word vs. 5.11 for English), so German does have a few more characters to begin with.

**Why this might happen.** The Marathi result fits the idea that the *script* is a big part of GPT-2's problem. I saw that pattern in these two Devanagari languages. The German result shows that using Latin letters does not guarantee a token count close to English.

**What I can't conclude.** I only have one other Devanagari language and one other Latin-script language. That isn't enough to separate "script" from "language." So these are suggestions, not findings. I also can't explain why Marathi has fewer space-separated words than Hindi (18.8 vs. 25.3). My guess is that Marathi attaches endings to words that Hindi writes separately, but I didn't check that.

## 6. Hindi in two scripts

![Hindi vs romanized Hindi](images/hindi_to_english_ratios.png)

**How to read it.** The orange circle is Hindi in Devanagari and the teal diamond is the same Hindi sentences written in Latin letters with the IAST rules. Both are compared with the same English sentences. A diamond to the *left* of its circle means romanization lowered the token count relative to English.

**What I see.** The direction changes depending on the tokenizer.

- GPT-2 got much better: from 7.51 to 3.33. In raw numbers, 198.31 tokens dropped to 87.96.
- mBERT got worse: from 1.79 to 2.41 (50.61 tokens rose to 67.83, about 34% more).
- XLM-R got worse: from 1.25 to 2.14 (37.77 tokens rose to 64.38, about 70% more).

Whitespace words stay exactly the same, because romanizing doesn't change where the spaces are. That also means tokens per word is a fair comparison here: for the three tokenizers, it goes from 7.87 to 3.50 (GPT-2), 2.02 to 2.70 (mBERT) and 1.51 to 2.56 (XLM-R). Romanized text is longer in characters (about 128 vs. 105 per sentence), because vowel signs and joined consonants turn into extra letters.

One more pattern: in Devanagari the three tokenizers are far apart (198, 51 and 38 tokens). In Latin letters they are much closer (88, 68 and 64).

**Why this might happen.** GPT-2 may have more matching pieces for the Latin-letter version. mBERT and XLM-R may have more useful matches for the Devanagari spellings than for the IAST forms. The romanized spellings are unusual strings of Latin letters with marks like ā and ṇ, which probably split into more pieces. The fact that the three tokenizers end up close together on romanized text fits the idea that most of their differences on Hindi come from how well each one covers Devanagari. That's my interpretation and I didn't test it directly.

**What I can't conclude.** IAST uses marks that people don't type, and it isn't natural Hinglish. People spell Hindi in Latin letters in many different ways, and a different scheme could change all of these numbers. So I can say what happened with this one scheme, and nothing about how people really write Hindi online.

## 7. Does it hold on casual text?

![Hindi on FLORES-200 vs Tatoeba](images/hindi_flores_vs_tatoeba.png)

**How to read it.** The circle is Hindi on FLORES-200 and the diamond is Hindi on Tatoeba. Each one is compared with *its own* English sentences. The dashed line at 1 marks equal counts within each dataset.

**What I see.** The pattern is the same on both datasets, and Tatoeba is a bit lower for the three real tokenizers: GPT-2 6.27 vs. 7.51, mBERT 1.76 vs. 1.79 and XLM-R 1.20 vs. 1.25. The order of the tokenizers doesn't change. For the baselines, the Tatoeba values are 1.14 for whitespace words (FLORES: 1.18) and 1.03 for Unicode code points (FLORES: 0.96).

**Why this might happen.** I'm not sure. One idea is that short casual sentences use common everyday words, which might be easier for tokenizers. Another is that my sample was just different. I didn't test either one.

**What I can't conclude.** Tatoeba sentences are short and written by many different volunteers, so their quality varies. Some English sentences also appear more than once. I only used one Tatoeba pair (English–Hindi), so this is a single check that the pattern doesn't disappear on casual text. It doesn't show anything about casual text in general.

## Putting it together

- **How many more tokens does Hindi need than English?** On FLORES, about 1.25 to 7.5 times as many across the three pretrained tokenizers.
- **Does it depend on the tokenizer?** Yes. Switching tokenizers changed the ratio substantially. The same Hindi text goes from close to English (XLM-R) to 7.5 times as long (GPT-2). Hindi isn't just longer text: the baselines are close to 1.
- **Does it hold up in other languages and on casual text?** Mostly. Marathi follows Hindi, German costs less, and Tatoeba shows the same pattern with slightly lower numbers.
- **Romanizing Hindi doesn't simply make it cheaper.** It helped GPT-2 and hurt mBERT and XLM-R.
- **What I can't say.** I can describe all of this, but I can't say what *causes* it, because method, vocabulary size and training text changed together. To separate them, I would need to train my own tokenizers on the same text with the same vocabulary size. I would also add a UTF-8 byte-count baseline to test the 3-bytes idea directly, and more languages from each script family. I didn't do these, but they are the next steps I would take.
