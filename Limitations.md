# Limitations

- **Several things differ at once.** The tokenizers differ in vocabulary size, training text, and method. So I can't attribute any result to just one of those.
- **FLORES is formal translated text.** Translated text can read differently from text people write naturally.
- **Tatoeba is crowdsourced.** Quality varies by volunteer, the sentences are short, and some English sentences appear more than once. Its English sentences also differ from FLORES's, so I only compare each sentence to its own English partner.
- **Spaces are a rough way to count words.** Languages don't all write word boundaries the same way, so tokens-per-word isn't directly comparable across languages.
- **Hindi (romanized, rule-based).** IAST uses marks that people don't type, and real Hinglish spelling varies a lot.
- **Mean of ratios.** I average per-sentence ratios, which is not the same as dividing two averages.
- **Tokens aren't the whole story.** Token counts say how long the input is, not how well a model understands it or what a particular service would charge.
- **No statistical tests.** This is a descriptive project. I report averages and show them, but I don't claim any difference is statistically significant.
- **Tokenizers I couldn't use.** Llama 3 and Gemma need a login.
- **Smaller main report.** The wider earlier run is in `outputs/full/`, and my current notebook doesn't reproduce it.
