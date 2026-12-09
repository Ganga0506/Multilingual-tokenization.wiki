# Reproduce

## Run it

Code and results are in the main repo: https://github.com/Ganga0506/Multilingual-tokenization

Open `multilingual_tokenization.ipynb` in Google Colab and run the code. 


## Data credits and licenses

**FLORES-200** is from Meta AI’s No Language Left Behind project and distributed under CC BY-SA 4.0. This notebook uses the devtest Parquet mirror by yash9439. Changes include language selection, removal of incomplete rows, NFC normalization, and derivation of **Hindi (romanized, rule-based)**. [Original FLORES-200 documentation and citation](https://github.com/facebookresearch/flores/blob/main/flores200/README.md) · [NLLB Team et al. (2022)](https://arxiv.org/abs/2207.04672) · [Hugging Face mirror](https://huggingface.co/datasets/yash9439/flores200) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

**Tatoeba** sentences are credited to Tatoeba.org and its contributors under CC BY 2.0. Changes include selection of pairs, NFC normalization, removal of incomplete and duplicate pairs, sampling, and derivation of **Hindi (romanized, rule-based)**. [Tatoeba.org terms of use](https://tatoeba.org/en/terms_of_use) · [Challenge dataset card and license statement](https://huggingface.co/datasets/Helsinki-NLP/tatoeba_mt#licensing-information) · [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/)

Jörg Tiedemann. 2020. *The Tatoeba Translation Challenge – Realistic Data Sets for Low Resource and Multilingual MT*. In *Proceedings of the Fifth Conference on Machine Translation*, pages 1174–1182, Online. Association for Computational Linguistics. [ACL Anthology](https://aclanthology.org/2020.wmt-1.139/)

Keep the applicable attribution and license with any redistributed sampled sentences or adapted excerpts.
