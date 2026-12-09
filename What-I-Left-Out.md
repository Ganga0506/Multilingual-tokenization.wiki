# What I Left Out, and Why

My first version of this project was much bigger. I kept it in the repo's `outputs/full/` folder as an appendix, but I trimmed the main report so I could explain every part properly.

**Tokenizers.** The bigger run also had cl100k_base and o200k_base (OpenAI), Qwen3, BLOOM, and MuRIL (an Indic-focused tokenizer). I cut them because ten tokenizers were too many to explain well. I kept GPT-2, mBERT, and XLM-R because they are the three methods from my course: BPE, WordPiece, and Unigram.

**Languages.** The bigger run also had Spanish, Bengali, Tamil, and Urdu. I kept Marathi (same script as Hindi) and German (close to English) because those two let me start separating "script" from "language." Tamil also had too few Tatoeba pairs to use (356, with 500 as my cutoff).

**Tatoeba.** The bigger run had Tatoeba for six language pairs. The main report only has English–Hindi, as one check that the FLORES pattern holds on casual text.

**What the appendix showed.** In the earlier run, the newer o200k_base needed about 1.59 times as many tokens for Hindi and BLOOM about 1.29 times, both much closer to English than GPT-2. These two tokenizers used fewer tokens for Hindi on this sample. I haven't explained why.

**One honest note.** The appendix was made with an earlier version of my notebook, so the current notebook doesn't reproduce it. The numbers are in `outputs/full/`, but I can't regenerate them with the current code.

**Never included.** The Llama 3 and Gemma tokenizers need a login, so I left them out.
