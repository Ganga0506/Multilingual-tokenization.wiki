# Results

The ratio charts compare each sentence with its English partner. The dashed line at 1 means "same number of tokens as English." On the ratio charts, the horizontal axis is a log scale, so the gap from 1 to 2 is the same as from 2 to 4 and from 4 to 8. The number in brackets next to a tokenizer is its vocabulary size.

## 1. Hindi vs. English, by tokenizer

![Hindi, Marathi and German ratios to English](images/ratios_to_english.png)

**What I see.** On FLORES-200, GPT-2 averages about 198 tokens per Hindi sentence and 27 per English sentence. The mean of the paired Hindi-to-English ratios is 7.51 for GPT-2, 1.79 for mBERT, and 1.25 for XLM-R. The corresponding Hindi and English averages are 50.6 and 28.5 for mBERT, and 37.8 and 30.3 for XLM-R. The two baselines show that Hindi isn't just longer text: Hindi has about 25.3 words per sentence against 21.6 for English, and about 105 characters against 110.

**Why this might happen.** GPT-2 works on bytes, and each Devanagari character takes 3 bytes in UTF-8. If its vocabulary has few longer matches for Devanagari text, it can split the text into shorter byte pieces. One number fits this: 198 tokens for about 105 non-whitespace code points is nearly 2 tokens per code point. I checked this on one sentence on the [Examples](Examples) page.

**What I can't conclude.** The three tokenizers differ in vocabulary size, training text, and method all at once, so I can't say which of those causes the gap. XLM-R has the biggest vocabulary and was trained on many languages, but that doesn't tell me which of the two helps more.

## 2. Marathi and German

I use the same chart for Marathi and German.

**What I see.** Marathi tracks Hindi closely for GPT-2 (7.9 times vs. 7.5 times) and sits a bit higher than Hindi for mBERT (about 2.0 vs. 1.79). For XLM-R, Marathi is 1.22 and Hindi 1.25. German has a lower ratio than Hindi for all three pretrained tokenizers: 2.2 times for GPT-2, 1.27 for mBERT, and 1.17 for XLM-R. GPT-2 uses 57 tokens for a German sentence against 27 for English, so even a Latin-script language costs twice as much.

**Why this might happen.** Marathi and Hindi share a script, and the Marathi/Hindi similarity for GPT-2 fits the idea that the script is a big part of GPT-2's problem. GPT-2’s German result also shows that sharing the Latin script with English does not guarantee a similar token count.

**What I can't conclude.** I only have one other Devanagari language and one other Latin-script language. That isn't enough to separate "script" from "language," so these are suggestions, not findings.

## 3. Hindi in two scripts

![Hindi vs romanized Hindi](images/hindi_to_english_ratios.png)

**What I see.** Writing Hindi in Latin letters (IAST) cut GPT-2's ratio from 7.51 to 3.33. For the other two it went up: mBERT from 1.79 to 2.41 and XLM-R from 1.25 to 2.14. The romanized text is also longer in characters (about 128 vs. 105), because vowel signs and clusters become extra letters.

**Why this might happen.** GPT-2 may have more usable pieces for the Latin-letter version. mBERT and XLM-R may have more useful pieces for the Devanagari spellings than for the IAST forms. I did not measure how often those pieces occurred in the training data.

**What I can't conclude.** IAST uses marks like ā and ṇ that people don't type, and it isn't natural Hinglish. A different romanization scheme could change these numbers, so I can only say this is what happened with this one scheme.

## 4. Does it hold on casual text?

![Hindi on FLORES-200 vs Tatoeba](images/hindi_flores_vs_tatoeba.png)

**What I see.** The pattern is the same on Tatoeba, just a little lower for the three real tokenizers: GPT-2 6.27 vs. 7.51, mBERT 1.76 vs. 1.79, and XLM-R 1.20 vs. 1.25. The order of the tokenizers is unchanged.

**What I can't conclude.** Tatoeba sentences are short and written by many different volunteers. Each dataset has its own English reference sentences. I can compare the two paired ratios, but the datasets differ in more than how casual the sentences are. I don't know why the ratios are a bit lower on Tatoeba.

## Supporting charts: raw averages

![Mean tokens per sentence](images/average_tokens_per_sentence.png)

![Mean tokens per whitespace word](images/average_tokens_per_word.png)

These show the raw averages behind the ratio charts. The per-word chart is the least comparable across languages, because languages don't write word boundaries the same way. For example, Marathi has fewer space-separated words than English (18.8 vs. 21.6 per sentence), and GPT-2 averages 11.2 tokens per whitespace word in Marathi. These counts use spaces as word boundaries.

## Putting it together

- The answer to "how many more tokens does Hindi need?" is "about 1.25 to 7.51 times as many on FLORES across the pretrained tokenizers I tested."
- Switching tokenizers changed the ratio substantially even though the Hindi and English text stayed the same.
- Romanizing Hindi does not simply make things cheaper. It flipped the direction depending on the tokenizer.
- I can describe all of this, but I can't say what causes it. Vocabulary size, training text, and method changed together.
