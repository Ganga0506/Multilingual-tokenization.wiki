# Background

## What a token is, and why anyone cares

A language model doesn't read letters or words. It reads a list of numbers, where each number stands for a piece of text called a token. A **tokenizer** is the part that splits text into pieces and turns each piece into a number. A common word like "the" might be one token. A rare word might be split into several.

This matters for three practical reasons:

- Models have a limit on how many tokens fit in one go (the context window).
- Longer token sequences take more computation. In a standard transformer, the cost of attention grows faster than the length of the input.
- Many services charge per token.

So if a language needs more tokens for the same meaning, its speakers get less text per request and may pay more for it.

## Three ways to build a tokenizer

All three methods learn a vocabulary of pieces from a big pile of text. They differ in how they pick the pieces.

**BPE (byte-pair encoding).** Start with the smallest units (characters, or in GPT-2's case, raw bytes). Look for the pair of neighbouring units that appears most often, and merge it into one new unit. Repeat until the vocabulary is the size you want. Common sequences end up as single tokens, and rare ones stay split into smaller bits. GPT-2 uses a byte-level version, so it can write out any text, but only as bytes if it has to.

**WordPiece.** This is also built by merging, but the merges are chosen by how much they help a statistical model of the text, not just by raw frequency. When splitting a word, it greedily takes the longest piece in its vocabulary that fits, and marks the pieces that continue a word with `##`. BERT-style models use it.

**Unigram.** This one works in reverse. It starts with a huge list of possible pieces, gives each piece a probability, and removes the pieces whose loss hurts the model least, until the vocabulary is the right size. To split a sentence, it picks the segmentation that is most probable overall. It is used through the SentencePiece library, and XLM-R uses it.

The thing I learned from setting these side by side is that the *method* is only part of the story. Two tokenizers using the same method can behave very differently if they were trained on different text or have different vocabulary sizes.

## Why Hindi is an interesting test

Hindi is written in **Devanagari**, a script where letters combine into syllables. A consonant carries a built-in vowel. A vowel sign (a *matra*) attaches to a consonant to change it. A *virama* cancels the built-in vowel so consonants can join into a cluster. Unicode stores each of these as its own code point, so what looks like one unit on screen can be several code points underneath.

A small example: the word हिन्दी is 6 Unicode code points. In UTF-8 (the way text is stored as bytes), each Devanagari code point takes 3 bytes, so the word is 18 bytes. The English word "Hindi" is 5 code points and 5 bytes. A byte-level tokenizer can split those extra bytes into more pieces when its vocabulary lacks longer matches.

Two other things about Hindi matter for my project:

- Hindi writes postpositions like का, में, and को as separate words. In my FLORES sample, the Hindi sentences had more space-separated words on average than their English translations.
- Marathi uses the same Devanagari script but is a different language, which is why I included it.

## What other researchers have found

I read about these papers to understand where my small project fits. I describe each in one line, in my own words.

- Sennrich et al. (2016) brought BPE into machine translation so models could handle rare words.
- Kudo (2018) introduced the unigram approach, and Kudo & Richardson (2018) released SentencePiece.
- Radford et al. (2019) is the GPT-2 paper, which uses byte-level BPE.
- Devlin et al. (2019) is BERT, and its multilingual version (mBERT) is one of my tokenizers.
- Conneau et al. (2020) is XLM-R, trained on text from about 100 languages.
- Rust et al. (2021) looked at how much the tokenizer affects a multilingual model's performance on different languages.
- Petrov et al. (2023) and Ahia et al. (2023) measured how much more some languages cost than others when they are tokenized, which is the question my project asks on a small scale.
- NLLB Team (2022) is the project behind FLORES-200, my main dataset.

My project is much smaller than those. I use two datasets and three real tokenizers, and I only count. But the question is the same one they ask.

## References

1. Rico Sennrich, Barry Haddow, and Alexandra Birch (2016). [Neural Machine Translation of Rare Words with Subword Units](https://aclanthology.org/P16-1162/).
2. Taku Kudo (2018). [Subword Regularization: Improving Neural Network Translation Models with Multiple Subword Candidates](https://aclanthology.org/P18-1007/).
3. Taku Kudo and John Richardson (2018). [SentencePiece: A simple and language independent subword tokenizer and detokenizer for Neural Text Processing](https://aclanthology.org/D18-2012/).
4. Alec Radford, Jeffrey Wu, Rewon Child, David Luan, Dario Amodei, and Ilya Sutskever (2019). [Language Models are Unsupervised Multitask Learners](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf).
5. Jacob Devlin, Ming-Wei Chang, Kenton Lee, and Kristina Toutanova (2019). [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](https://aclanthology.org/N19-1423/).
6. Alexis Conneau, Kartikay Khandelwal, Naman Goyal, Vishrav Chaudhary, Guillaume Wenzek, Francisco Guzmán, Edouard Grave, Myle Ott, Luke Zettlemoyer, and Veselin Stoyanov (2020). [Unsupervised Cross-lingual Representation Learning at Scale](https://aclanthology.org/2020.acl-main.747/).
7. Phillip Rust, Jonas Pfeiffer, Ivan Vulić, Sebastian Ruder, and Iryna Gurevych (2021). [How Good is Your Tokenizer? On the Monolingual Performance of Multilingual Language Models](https://aclanthology.org/2021.acl-long.243/).
8. Aleksandar Petrov, Emanuele La Malfa, Philip Torr, and Adel Bibi (2023). [Language Model Tokenizers Introduce Unfairness Between Languages](https://proceedings.neurips.cc/paper_files/paper/2023/hash/74bb24dca8334adce292883b4b651eda-Abstract-Conference.html).
9. Orevaoghene Ahia, Sachin Kumar, Hila Gonen, Jungo Kasai, David Mortensen, Noah Smith, and Yulia Tsvetkov (2023). [Do All Languages Cost the Same? Tokenization in the Era of Commercial Language Models](https://aclanthology.org/2023.emnlp-main.614/).
10. NLLB Team, Marta R. Costa-jussà, James Cross, Onur Çelebi, Maha Elbayad, Kenneth Heafield, Kevin Heffernan, Elahe Kalbassi, Janice Lam, Daniel Licht, Jean Maillard, Anna Sun, Skyler Wang, Guillaume Wenzek, Al Youngblood, Bapi Akula, Loic Barrault, Gabriel Mejia Gonzalez, Prangthip Hansanti, John Hoffman, Semarley Jarrett, Kaushik Ram Sadagopan, Dirk Rowe, Shannon Spruit, Chau Tran, Pierre Andrews, Necip Fazil Ayan, Shruti Bhosale, Sergey Edunov, Angela Fan, Cynthia Gao, Vedanuj Goswami, Francisco Guzmán, Philipp Koehn, Alexandre Mourachko, Christophe Ropers, Safiyyah Saleem, Holger Schwenk, and Jeff Wang (2022). [No Language Left Behind: Scaling Human-Centered Machine Translation](https://arxiv.org/abs/2207.04672).
