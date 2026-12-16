# LLM API Pricing: Token Prices by Model and Platform

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Compare published LLM API text\-token prices across platforms, including input, output, cached\-input and batch prices per 1 million tokens\.

[Get the full dataset for free](https://www.jsonify.com/datasets/llm-api-pricing-30a0181a4f3a?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 12
- Last published: 2026-12-14T06:18:28.014168Z

## The brief

> I need this data: Compare published LLM API text\-token prices across platforms, including input, output, cached\-input and batch prices per 1 million tokens\.

Summary from the public dataset description.

## LLM API token prices / main

7,179 total rows · 50 sampled · Output revision 20
Published: 2026-12-14T06:18:28.014168Z · Producing pipeline version: 12

[CSV sample](outputs/65257665d6fa/main-0d6e4079e367/sample.csv) · [JSON sample](outputs/65257665d6fa/main-0d6e4079e367/sample.json) · [Schema](outputs/65257665d6fa/main-0d6e4079e367/schema.json)

| model | model\_maker | platform | input\_usd\_per\_1m | output\_usd\_per\_1m | cached\_input\_usd\_per\_1m | deployment\_type | captured\_date |
| --- | --- | --- | --- | --- | --- | --- | --- |
| anthropic/claude\-opus\-5\.5 | Anthropic | OpenRouter | 4 | 20 | 0\.2 | standard | 2026\-12\-14 |
| DeepSeek\-V4\.1 Flash1017 | DeepSeek | Azure | 0\.3 | 1\.2 | 0\.006 | global | 2026\-12\-14 |
| scaledown/toolcall:free | scaledown | OpenRouter | 0 | 0 | None | standard | 2026\-12\-14 |
| google/gemini\-3\.8\-flash:batch | Google | OpenRouter | 0\.375 | 1\.875 | 0\.0375 | standard | 2026\-12\-14 |
| Devstral | Mistral | Amazon Bedrock | 0\.4 | 2 | None | regional | 2026\-12\-14 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| model | text |
| model\_maker | text |
| platform | text |
| input\_usd\_per\_1m | double precision |
| output\_usd\_per\_1m | double precision |
| cached\_input\_usd\_per\_1m | double precision |
| deployment\_type | text |
| captured\_date | text |
| batch\_input\_usd\_per\_1m | double precision |
| batch\_output\_usd\_per\_1m | double precision |
| long\_context\_note | text |
| source\_url | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["history"]
  n1["prepare"]
  n2["collect"]
  n3["clean#95;models"]
  n4["validate"]
  n5["main"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n0 --> n1
  n0 --> n1
```

- **history**: Saved weekly price snapshots used to preserve history and enforce the monthly collection ceiling\.
- **prepare**: Reserve this snapshot within the 5,000\-row monthly budget and prepare the ten approved pricing sources\.
- **collect**: Read the ten approved live pricing sources and all Azure continuation pages, normalize text\-token prices, and count unreadable entries\.
- **clean\_models**: Exclude video, image and audio generation models, live, robotics and OCR models, clean Azure model names, and round all token prices to six decimal places\.
- **validate**: Keep only complete, finite, unique model/deployment quotes, record skips, and enforce the per\-run and monthly output budget\.
- **main**: Weekly text\-token API prices in USD per million tokens, with one row per platform, model, deployment type and capture date\.

## Version history

- 2026-10-23T13:38:18.530024Z: v1: Added private weekly LLM text\-token pricing snapshots with corrected modality filtering, Azure regional references, readable\-price skip counts and a monthly collection ceiling\.
- 2026-10-23T13:49:26.143682Z: v2: Removed image\-generation, live/audio and robotics models, cleaned Azure model names, and rounded prices to six decimal places\.
- 2026-10-26T20:04:44.202012Z: v3: Fixed saved price history loading so updates can proceed while retaining prior snapshots and duplicate protection\.
- 2026-10-30T07:57:31.980067Z: v4: Exclude Gemini Omni and other video, image and audio generation models from future text\-token price snapshots, while retaining Computer Use\-Preview\.
- 2026-10-30T10:33:00.441921Z: v5: Corrected Gemini billing\-tier separation and Azure abbreviated token\-meter labels to restore missing deployment offers and cache prices\.
- 2026-10-30T17:20:25.393321Z: v6: Adds direct OpenAI and Anthropic prices plus Amazon Bedrock, OpenRouter and Together, including published Anthropic batch discounts\. Keeps dated snapshots and the existing monthly collection limit\.
- 2026-10-30T18:31:43.440462Z: v7: Made cleanup and same\-day corrections part of every refresh, fixed Vertex batch pricing and robotics exclusions, and removed the old five\-source default run limit\.
- 2026-10-30T18:41:15.290477Z: v8: Fixed repeat\-refresh Phi name corruption and added complete OpenAI life\-sciences table verification\.
- 2026-10-30T18:46:42.617221Z: v9: Recognize explicit NVIDIA branding in model\-maker attribution and repair missing attribution during scheduled history reconciliation\.
- 2026-11-16T06:08:13.516022Z: v10: Updated OpenAI pricing collection for its reorganized specialized\-models table and corrected exclusion of fine\-tuning prices\.
- 2026-12-10T19:16:52.395919Z: v11: Match Anthropic rates to named columns and reject output below input\.
- 2026-12-14T06:18:05.915836Z: v12: Read Anthropic’s two\-level pricing headings and preserve long\-prompt prices in the notes\.

## Recorded repairs

- 2026-10-26T20:03:37.319465Z: no change
- 2026-10-26T20:04:52.329390Z: repaired
- 2026-11-16T06:04:10.645837Z: no change
- 2026-11-16T06:05:28.605159Z: repaired
- 2026-11-16T06:08:24.079314Z: repaired
- 2026-11-16T06:09:02.876078Z: repaired
- 2026-12-14T06:15:16.914487Z: no change
- 2026-12-14T06:17:16.502398Z: no change
- 2026-12-14T06:18:13.649860Z: repaired
- 2026-12-14T06:19:33.126562Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/llm-api-pricing-30a0181a4f3a?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
