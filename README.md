# Dotspeak models

Core ML files of the speech models that [Dotspeak](https://github.com/ysrdevs/dotspeak) can write your words down with. Each model is a release here.

Dotspeak fetches a model itself when you choose it, so you do not need to download anything from this page.

The same files are on Hugging Face, as [cohere-transcribe-2.0-nano-coreml](https://huggingface.co/ysrdevs/cohere-transcribe-2.0-nano-coreml) and [cohere-transcribe-2.0-coreml](https://huggingface.co/ysrdevs/cohere-transcribe-2.0-coreml). Dotspeak asks Hugging Face first and comes here if that fails.

| Release | Model | Languages | Size |
| --- | --- | --- | --- |
| `transcribe2-nano` | Cohere Transcribe 2 Nano | 14 | 448 MB |
| `transcribe2` | Cohere Transcribe 2 | 14 | 2.1 GB |

The languages are Arabic, Chinese, Dutch, English, French, German, Greek, Italian, Japanese, Korean, Polish, Portuguese, Spanish and Vietnamese.

Parakeet, the third model Dotspeak offers, is not kept here. It comes from [FluidInference's Core ML files](https://huggingface.co/FluidInference/parakeet-tdt-0.6b-v3-coreml) of NVIDIA's Parakeet TDT 0.6B v3.

## What is in a release

Three compiled Core ML models and the word list:

| | What it does | Weights |
| --- | --- | --- |
| `Frontend.mlmodelc` | Turns 35 seconds of sound at 16 kHz into a picture of it | 32-bit |
| `Encoder8.mlmodelc` | Reads the picture | An 8-bit palette |
| `Decoder8.mlmodelc` | Writes the text, a piece of a word at a time | 8-bit integers |
| `vocab.json` | The pieces of words | |

The `transcribe2-nano` release also holds what gives the time of each word, 160 MB:

| | What it does | Weights |
| --- | --- | --- |
| `Timing8.mlmodelc` | Says, for every 80 ms of the picture, which piece of a word is heard there | An 8-bit palette |
| `timing.json` | The tables the text is laid over those answers with | |

They time the words of both models, and Dotspeak fetches them only when asked to in Settings.

A release cannot hold folders, so each file is named by its path with `__` where the path has `/`: `Encoder8.mlmodelc__weights__weight.bin` is `Encoder8.mlmodelc/weights/weight.bin`. `SHA256SUMS` lists the checksum of every file under its real path.

The models need macOS 15 or later.

## Where they come from

- Transcribe 2 Nano: [CohereLabs/cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano), revision `5c711e69110b7a9759876fe2e1ad4d831ab7bdc8`
- Transcribe 2: [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0), revision `48365bd792a8542f8a833ee468c261106a9dc80d`

Both are by Cohere, under the Apache License 2.0, a copy of which is in this repository.

The files here are changed from the originals: converted from PyTorch to Core ML, split into the three models above with fixed sizes, and stored with 8-bit weights. Of the two parts of a model that give the time of each word, the first is `Timing8`, made from Transcribe 2 Nano. The second, which moves each time to the nearest 10 ms, is left out, so a word's times are in steps of 80 ms.

[Scripts/convert](https://github.com/ysrdevs/dotspeak/tree/main/Scripts/convert) in Dotspeak's repository holds the scripts that made them and says how to check the result against the original.

## How close they are to the originals

Each was run over a set of test clips, as said and tidied, with the language given and with it left to the model, and its text compared with what the original model writes.

| | Same text as the original |
| --- | --- |
| Transcribe 2 Nano | 80 of 80 runs |
| Transcribe 2 | 141 of 148 runs |

The 7 runs that differ are in 3 clips: a citation at the end of one English clip, and punctuation and an abbreviation in two Polish ones.
