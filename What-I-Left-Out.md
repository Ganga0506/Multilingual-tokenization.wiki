# What I Left Out, and Why

My first version of this project was much bigger. I kept it in the repo's `outputs/full/` folder as an appendix, but I trimmed the main report so I could explain every part properly.

**Tokenizers.** The bigger run also had cl100k_base and o200k_base (OpenAI), Qwen3, BLOOM, and MuRIL (an Indic-focused tokenizer). I cut them because ten tokenizers were too many to explain well. I kept GPT-2, mBERT, and XLM-R because they are the three methods from my course: BPE, WordPiece, and Unigram.

**Languages.** The bigger run also had Spanish, Bengali, Tamil, and Urdu. I kept Marathi (same script as Hindi) and German (close to English) because those two let me start separating "script" from "language." Tamil also had too few Tatoeba pairs to use (356, with 500 as my cutoff).

**Tatoeba.** The bigger run used 10 methods and eight original FLORES languages plus Hindi (romanized, rule-based). I screened seven Tatoeba pairs and used six. The main report only has English–Hindi, as one check that the FLORES pattern holds on casual text.
