# Examples

For each dataset I picked a short example where GPT-2 used many more tokens for Hindi than for its English partner. I chose them on purpose to show a big difference, so they are illustrations, not typical sentences. They show token counts only, not how well a model would understand the sentence or what it would cost.

## FLORES-200 example

Pair ID `1010`.

[FLORES-200 attribution and CC BY-SA 4.0](Reproduce#data-credits-and-licenses)

**English**

> Workplace harmony is crucial, emphasizing group effort rather than praising individual accomplishments.

**Hindi**

> कार्यस्थल सामंजस्य महत्वपूर्ण होता है, जो व्यक्तिगत उपलब्धियों की प्रशंसा की बजाय सामूहिक प्रयास पर ज़ोर देता है.

**Hindi (romanized, rule-based)**

> kāryasthala sāmaṃjasya mahatvapūrṇa hotā hai, jo vyaktigata upalabdhiyoṃ kī praśaṃsā kī bajāya sāmūhika prayāsa para zora detā hai.

**Whitespace words (n/a)** (18 tokens)

```text
['कार्यस्थल', 'सामंजस्य', 'महत्वपूर्ण', 'होता', 'है,', 'जो', 'व्यक्तिगत', 'उपलब्धियों', 'की', 'प्रशंसा', 'की', 'बजाय', 'सामूहिक', 'प्रयास', 'पर', 'ज़ोर', 'देता', 'है.']
```

**Unicode code points (n/a)** (96 tokens)

```text
['क', 'ा', 'र', '्', 'य', 'स', '्', 'थ', 'ल', 'स', 'ा', 'म', 'ं', 'ज', 'स', '्', 'य', 'म', 'ह', 'त', '्', 'व', 'प', 'ू', 'र', '्', 'ण', 'ह', 'ो', 'त', 'ा', 'ह', 'ै', ',', 'ज', 'ो', 'व', '्', 'य', 'क', '्', 'त', 'ि', 'ग', 'त', 'उ', 'प', 'ल', 'ब', '्', 'ध', 'ि', 'य', 'ो', 'ं', 'क', 'ी', 'प', '्', 'र', 'श', 'ं', 'स', 'ा', 'क', 'ी', 'ब', 'ज', 'ा', 'य', 'स', 'ा', 'म', 'ू', 'ह', 'ि', 'क', 'प', '्', 'र', 'य', 'ा', 'स', 'प', 'र', 'ज', '़', 'ो', 'र', 'द', 'े', 'त', 'ा', 'ह', 'ै', '.']
```

**GPT-2 BPE (50,257)** (182 tokens)

```text
['à¤', 'ķ', 'à¤¾', 'à¤', '°', 'à¥', 'į', 'à¤', '¯', 'à¤', '¸', 'à¥', 'į', 'à¤', '¥', 'à¤', '²', 'Ġà¤', '¸', 'à¤¾', 'à¤', '®', 'à¤', 'Ĥ', 'à¤', 'ľ', 'à¤', '¸', 'à¥', 'į', 'à¤', '¯', 'Ġà¤', '®', 'à¤', '¹', 'à¤', '¤', 'à¥', 'į', 'à¤', 'µ', 'à¤', 'ª', 'à¥', 'Ĥ', 'à¤', '°', 'à¥', 'į', 'à¤', '£', 'Ġà¤', '¹', 'à¥', 'ĭ', 'à¤', '¤', 'à¤¾', 'Ġà¤', '¹', 'à¥', 'Ī', ',', 'Ġà¤', 'ľ', 'à¥', 'ĭ', 'Ġà¤', 'µ', 'à¥', 'į', 'à¤', '¯', 'à¤', 'ķ', 'à¥', 'į', 'à¤', '¤', 'à¤', '¿', 'à¤', 'Ĺ', 'à¤', '¤', 'Ġà¤', 'ī', 'à¤', 'ª', 'à¤', '²', 'à¤', '¬', 'à¥', 'į', 'à¤', '§', 'à¤', '¿', 'à¤', '¯', 'à¥', 'ĭ', 'à¤', 'Ĥ', 'Ġà¤', 'ķ', 'à¥', 'Ģ', 'Ġà¤', 'ª', 'à¥', 'į', 'à¤', '°', 'à¤', '¶', 'à¤', 'Ĥ', 'à¤', '¸', 'à¤¾', 'Ġà¤', 'ķ', 'à¥', 'Ģ', 'Ġà¤', '¬', 'à¤', 'ľ', 'à¤¾', 'à¤', '¯', 'Ġà¤', '¸', 'à¤¾', 'à¤', '®', 'à¥', 'Ĥ', 'à¤', '¹', 'à¤', '¿', 'à¤', 'ķ', 'Ġà¤', 'ª', 'à¥', 'į', 'à¤', '°', 'à¤', '¯', 'à¤¾', 'à¤', '¸', 'Ġà¤', 'ª', 'à¤', '°', 'Ġà¤', 'ľ', 'à¤', '¼', 'à¥', 'ĭ', 'à¤', '°', 'Ġà¤', '¦', 'à¥', 'ĩ', 'à¤', '¤', 'à¤¾', 'Ġà¤', '¹', 'à¥', 'Ī', '.']
```

**mBERT WordPiece (119,547)** (42 tokens)

```text
['कार्य', '##स', '##्थल', 'स', '##ाम', '##ं', '##ज', '##स', '##्य', 'महत्वपूर्ण', 'होता', 'है', ',', 'जो', 'व्यक्ति', '##गत', 'उपलब्ध', '##ियों', 'की', 'प', '##्र', '##श', '##ंस', '##ा', 'की', 'ब', '##जा', '##य', 'स', '##ाम', '##ू', '##हिक', 'प', '##्र', '##यास', 'पर', 'ज', '##़', '##ोर', 'देता', 'है', '.']
```

**XLM-R Unigram (250,002)** (26 tokens)

```text
['▁कार्य', 'स्थल', '▁साम', 'ंज', 'स्य', '▁महत्वपूर्ण', '▁होता', '▁है', ',', '▁जो', '▁व्यक्तिगत', '▁उपलब्ध', 'ियों', '▁की', '▁प्रशंसा', '▁की', '▁बजा', 'य', '▁सामूहिक', '▁प्रयास', '▁पर', '▁ज़', 'ोर', '▁देता', '▁है', '.']
```

## Tatoeba example

Pair ID `eng-hin:test:1126`.

[Tatoeba attribution and CC BY 2.0](Reproduce#data-credits-and-licenses)

**English**

> I am learning for you.

**Hindi**

> मैं आपके लिये ज्ञान/विद्या अर्जित कर रहा हूँ।

**Hindi (romanized, rule-based)**

> maiṃ āpake liye jñāna/vidyā arjita kara rahā hū~।

**Whitespace words (n/a)** (8 tokens)

```text
['मैं', 'आपके', 'लिये', 'ज्ञान/विद्या', 'अर्जित', 'कर', 'रहा', 'हूँ।']
```

**Unicode code points (n/a)** (38 tokens)

```text
['म', 'ै', 'ं', 'आ', 'प', 'क', 'े', 'ल', 'ि', 'य', 'े', 'ज', '्', 'ञ', 'ा', 'न', '/', 'व', 'ि', 'द', '्', 'य', 'ा', 'अ', 'र', '्', 'ज', 'ि', 'त', 'क', 'र', 'र', 'ह', 'ा', 'ह', 'ू', 'ँ', '।']
```

**GPT-2 BPE (50,257)** (72 tokens)

```text
['à¤', '®', 'à¥', 'Ī', 'à¤', 'Ĥ', 'Ġà¤', 'Ĩ', 'à¤', 'ª', 'à¤', 'ķ', 'à¥', 'ĩ', 'Ġà¤', '²', 'à¤', '¿', 'à¤', '¯', 'à¥', 'ĩ', 'Ġà¤', 'ľ', 'à¥', 'į', 'à¤', 'ŀ', 'à¤¾', 'à¤', '¨', '/', 'à¤', 'µ', 'à¤', '¿', 'à¤', '¦', 'à¥', 'į', 'à¤', '¯', 'à¤¾', 'Ġà¤', 'ħ', 'à¤', '°', 'à¥', 'į', 'à¤', 'ľ', 'à¤', '¿', 'à¤', '¤', 'Ġà¤', 'ķ', 'à¤', '°', 'Ġà¤', '°', 'à¤', '¹', 'à¤¾', 'Ġà¤', '¹', 'à¥', 'Ĥ', 'à¤', 'ģ', 'à¥', '¤']
```

**mBERT WordPiece (119,547)** (21 tokens)

```text
['म', '##ैं', 'आ', '##प', '##के', 'लिये', 'ज्ञान', '/', 'वि', '##द्य', '##ा', 'अ', '##र', '##्ज', '##ित', 'कर', 'रहा', 'ह', '##ू', '##ँ', '।']
```

**XLM-R Unigram (250,002)** (12 tokens)

```text
['▁मैं', '▁आपके', '▁लिये', '▁ज्ञान', '/', 'विद्या', '▁अर्ज', 'ित', '▁कर', '▁रहा', '▁हूँ', '।']
```

## A byte check

GPT-2 works on bytes. A code point in the basic Devanagari block takes 3 bytes in UTF-8. ASCII letters take 1 byte. The table uses the full FLORES Hindi example above, including spaces and punctuation.

| | Count |
|---|---|
| Total Unicode code points (including spaces) | 113 |
| Non-whitespace Unicode code points | 96 |
| UTF-8 bytes | 301 |
| GPT-2 tokens | 182 |
| mBERT tokens | 42 |
| XLM-R tokens | 26 |

GPT-2 used 182 tokens for a sentence that is 301 bytes long, so it averaged about 0.6 tokens per byte. That is well below one token per byte, so GPT-2 does merge some byte sequences, but it still used about 7 times as many tokens as XLM-R (26) and about 4 times as many as mBERT (42) on the same sentence. I only checked one sentence, and I chose it because GPT-2 split it into many tokens, so I can't say how typical this is. The check across all 1,012 sentences is on the [Results](Results) page.
