# Exploring Multilingual Tokenization: English and Hindi

This is my Honors project for LING3000. Before a language model reads any text, it chops the text into small pieces called **tokens**. Models can only handle so many tokens at once, and many services charge per token. So it matters if one language needs a lot more tokens than another to say the same thing.

I started with three questions:

1. How many more tokens does Hindi need than English?
2. Does the answer depend on which tokenizer is used?
3. Does it hold up for other languages, other scripts, and casual text?

## Short answers

1. **It depends a lot.** On the same sentences, GPT-2's tokenizer needed 7.51 times as many tokens for Hindi as for English. mBERT needed 1.79 times as many, and XLM-R 1.25 times.
2. **Yes, the tokenizer matters.** The same Hindi sentences take anywhere from 1.25 to 7.51 times as many tokens as their English translations across the pretrained tokenizers I tested.
3. **Mostly.** Marathi is close to Hindi across the three pretrained tokenizers. Both languages use Devanagari. German uses fewer tokens relative to English than Hindi does for all three pretrained tokenizers. Hindi (romanized, rule-based) had a lower ratio for GPT-2 and higher ratios for mBERT and XLM-R. Casual sentences from Tatoeba gave a similar pattern to FLORES.

I only describe what I measured. I don't claim to know exactly what causes each difference, and the pages say where I can't tell.

## Pages

- [Background](Background): what tokenization is, the three methods, Devanagari, and the research I read
- [Methods](Methods): the data, the tokenizers, and what I measured
- [Code](Code): what my notebook does, section by section
- [Results](Results): the charts, explained one at a time
- [Examples](Examples): one sentence split up token by token
- [What I Left Out](What-I-Left-Out): the bigger run I trimmed, and why
- [Limitations](Limitations)
- [Reproduce](Reproduce): how to run it, credits, and how I made this

## Data credits

FLORES-200 (CC BY-SA 4.0, Meta AI NLLB project) and Tatoeba (CC BY 2.0, Tatoeba.org and its contributors). Full attribution is in [Reproduce](Reproduce).
