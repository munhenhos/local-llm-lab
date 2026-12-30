# Mistral 5 Nano (95B-A7B) on eight small NVIDIA cards (patches for Strata)

Ten patches against [Strata](https://github.com/Niko1221/Strata) v0.2.45.

This started with Muse Glimmer 1.5: Strata ran it on one or two cards, and we made it work on [all eight](../README.md). That went well, so we decided to adapt the idea to Mistral 5 Nano. Mistral has its own engine inside Strata, so this is new code and not the same patch.

Strata has two Mistral engines. The one in its downloads runs on one or two cards. The other one (`strata-nemochonk`, built from source) reads GGUF files and spreads the model over more cards, but the cards take turns: while one works, the others wait. With these patches they all work at the same time, both while reading a prompt and while writing the answer. Since 30 December there is also room for [several conversations at once](#several-conversations-at-once). In the tables, "Strata v0.2.45" is this second engine without the patches, on the same eight cards.

**Status:** an experiment that works on one machine: an RTX 3080 10 GB, a 3060 Ti and six 3070s, each on PCIe 2.0 x1. It is not an official Strata version. The code was written with an AI assistant and tested by running it; read it before you rely on it.

## Results
One request at a time, 96k context, 16-bit context storage, a community-modified MXFP4 GGUF (53 GB) with its MTP file (3.5 GB), completely on the cards: 5.3 to 8.4 GiB each, 59 GiB in total with all buffers. Temperature 1.0, low reasoning effort. All speeds were measured with the cards limited to 150 W (the 3080 to 220 W); at 135 W and 190 W they are 1 to 3 % lower.

**Reading (tokens per second)**

| Prompt | Strata v0.2.45 | with the patches |
|---|---|---|
| 1.6k | 314 | 3,312 |
| 6.4k | 318 | 5,283 |
| 17k | 317 | 7,291 |
| 32k | | 8,148 |
| 65k | | 8,413 |
| 95k | | 8,174 |

Empty: not measured.

**Writing (tokens per second)**

| Kind of text | Strata v0.2.45 | with the patches |
|---|---|---|
| Code | 58 | 132 |
| Agent | 52 | 121 |
| Role play | 50 | 120 |
| Research | 51 | 124 |
| Math | 55 | 146 |
| Chat | 48 | 113 |
| Summary | 51 | 131 |
| Translation | 53 | 137 |
| **Average** | 52 | 128 |

500 tokens each, both versions with the MTP file.

Answers that repeat text from the prompt are faster still: a small change in a 1,900-token program 202, a corrected text 267, a table 193, a summary with quotes 198.

## Several conversations at once
Strata v0.2.45 answers one request after the other. With `--parallel 4` four conversations share the cards, each with its own 96k context. To make room for them the context is stored in 8 bits (`--kv q8_0`) instead of 16.

**Four requests of the same kind sent together, 500 tokens each (tokens per second, all four added up)**

| Kind of text | Strata v0.2.45 | with the patches |
|---|---|---|
| Code | 48 | 303 |
| Agent | 45 | 251 |
| Role play | 48 | 300 |
| Research | 28 | 189 |
| Math | 53 | 301 |
| Chat | 47 | 287 |
| Summary | 46 | 273 |
| Translation | 48 | 306 |
| **Average** | 45 | 276 |

With Strata v0.2.45 the last of the four answers starts after 38 s on average, with the patches after 2.3 s.

| Conversations writing | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| All together, tokens per second | 125 | 232 | 298 | 360 |

**Reading and writing in this mode, one request at a time**

| Prompt | Reading, tokens per second |
|---|---|
| 0.9k | 2,230 |
| 3.6k | 4,094 |
| 9.4k | 5,442 |
| 18k | 6,600 |
| 36k | 7,316 |

Writing alone: 130 tokens per second on average over the eight kinds.

Four long prompts sent together (4,465 tokens each) are read one after the other at 3,809 tokens per second. While one request reads 22k tokens, another one goes on writing at 48 tokens per second and never stops for more than 0.09 s; the prompt is then read at 4,500 instead of about 6,600.

## Pictures
Strata works out a picture partly on the card and partly with the processor. Behind our narrow PCIe slots that takes minutes. With `--mmproj-on-card 1` every step runs on one card, in 32 bits.

| Picture | Seconds until the answer is complete, default | with `--mmproj-on-card 1` |
|---|---|---|
| Two shapes, 640 x 480 | 49 | 1.7 |
| Receipt, 900 x 1,200 | 121 | 5.1 |
| Bar chart, scaled to 1,540 x 1,176 | about 200 | 10 |

It is a switch, off by default, because the result is not exactly the same: the default rounds every product to BF16, and this encoder is sensitive to it (mean cosine between the two 0.98 per picture token). Run in 32 bits, the original code gives the same result as the switch (cosine 1.0000). It needs 1 GB of free memory on one card, and 3 GB to keep the weights there too; otherwise they are sent for each picture, which adds about 5 s on our slots.

## Tasks
**Tasks with a checkable answer** (17 code and 11 English tasks a round, three rounds, temperature 0.3)

| | Code | English | Time per round |
|---|---|---|---|
| Mistral 5 Nano, low | 49/51 | 31/33 | 163-194 s |
| Glimmer 1.5 Q6, low | 51/51 | 27/33 | 90-98 s |
| Qwen4 35B-A3B Q6*, thinking on | 40/51 | 32/33 | 231-278 s |

\* A community-modified version. All three on the same eight cards. Glimmer and Qwen4 worked on several tasks at a time, Mistral on one after the other.

One round with high effort: 15/17 and 10/11 in 493 s. Two of the three misses were still thinking when they reached our token limit.

## What the patches do

| Patch | What it does |
|---|---|
| 1 | Strata pull request #10635 by Brazzo978, merged onto v0.2.45: prompt pieces overlap on the cards |
| 2 | hand-over between cards through main memory when they cannot reach each other directly; `--layer-split` |
| 3 | 16-bit hand-over without waiting while writing |
| 4 | layers whose experts are all on their card pick them there, without asking the processor (`--card-dispatch`, on by default) |
| 5 | experts of all cards are loaded at the same time |
| 6 | only the tokens that survive `min_p` leave the card, not the whole row of 262,144 values |
| 7 | reading: a faster tensor-core kernel for the experts, large Q8_0 matrices multiplied without unpacking them first, a faster form of the recurrence for RTX 30 cards, hand-over in parts, piece size by prompt length |
| 8 | writing: `--draft-line N`. Every token is a pass of its own through the cards, and guesses for the next ones follow right behind it. A wrong guess is dropped and the cards go back to the state before it. Guesses come from the model's MTP head or from an earlier passage of the text, whichever has been right more often. Also a two-step choice of the next token with a 4-bit copy of the output matrix |
| 9 | `--parallel N`: several conversations at once, each with its own context. One request reads its prompt while the others write; on every card the tokens of the writers go first, and a prompt waits for them in pieces of 512. A conversation that writes alone fills the line of cards with guesses, several fill it with their certain tokens and few guesses. Also pictures (`--mmproj`) in this mode and `GET /slots` |
| 10 | `--mmproj-on-card 1`: the whole picture encoder on one card, in 32 bits |

## Use
```
git clone https://github.com/munhenhos/local-llm-lab
git clone https://github.com/Niko1221/Strata && cd Strata && git checkout v0.2.45
git apply ../local-llm-lab/mistral-5-nano/00*.patch
cmake -S engine/src/nemochonk -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CUDA_ARCHITECTURES=86
ninja -C build strata-nemochonk
```
This needs the CUDA toolkit with `nvcc` in the `PATH` (built here with 13.1), CMake and Ninja. `86` is for RTX 30 cards.

The start line used for the results (the 10 GB card is last because it also holds the output matrix and the MTP head):
```
build/strata-nemochonk --model <first part of the GGUF> --mtp-gguf <MTP file> --host 127.0.0.1 --port 8111 \
  --gpus 8 --gpu-ids 1,2,3,4,5,6,7,0 --layer-split 5,5,5,5,5,5,5,5 --ctx 98304 --chunk 512 --kv bf16 \
  --prefill-pipeline 1 --draft-line 4 --promote 0 --expert-profile off --vram-reserve-gb 0.05 \
  --temp 1.0 --top-p 1.0 --min-p 0.005
```
It answers OpenAI-style requests on that port. `--draft-line` needs three or more cards and every expert on its card.

For four conversations at once: `--parallel 4 --kv q8_0` instead of `--kv bf16`; the rest stays. It loads in about two minutes and then uses up to 7.8 of 8 GB on our cards. `--parallel` needs a GGUF model, `--draft-line` and `--port`, and does not go together with `--elastic`, `--peer-device` and `--lookup`.

For pictures: `--mmproj mmproj-Q8_0.gguf`, and `--mmproj-on-card 1` if your cards sit behind narrow slots.

## Same question, same words?
Not always, with or without the patches: the engine adds up the experts of a token in whatever order the card finishes them, so the last digits differ between runs and sometimes tip a close choice. Guesses do not change the text: the model's own result decides every token, with the same random numbers for the guess and the real token.

## Checked
- The unit tests of the engine pass, with new ones for the parts above.
- Every patch builds; 7 and 8 were also run one by one.
- Finding one numbered line in a long list of random words and copying it: 79 of 80 right at 4.4k tokens, 19 of 24 at 36k. The wrong answer is almost always the neighbouring line. Strata v0.2.45 without the patches gives the same wrong lines for all five (and the one at 4.4k), and with a 16-bit context they stay the same, so this is the model file and not the patches.
- Endurance: aborted requests, 12 requests at once, changing settings in one conversation, 4,500 tokens in one answer, a context filled to its last token. 129 checked answers in a random mix, none wrong.
- With `--parallel 4`: six clients at once for two minutes, 206 of 206 checked answers right, longest wait 9 s. Pictures read correctly alone, beside three writers and two at once.

## Known limits
- Without `--parallel` one request at a time; others wait in a queue.
- Prompts are read one after the other, also with `--parallel`.
- With `--parallel` a new request can only continue a conversation that is still in one of the places; the oldest one makes room.
- `min_p 0` is slow (about 25 tokens per second), because then the whole row of 262,144 values goes to the processor for every token. Any `min_p` above 0 avoids that.
- All results are from one machine under Linux, built with CUDA 13.1 for RTX 30 cards (sm_86). Other card counts and generations are not covered.
- We haven't tested it on Mac, Intel or AMD GPUs yet, but we plan to test on AMD in due time. So far the engine's core has only been compiled for AMD (ROCm 7.2.4, gfx1030), not run.
- Not tried: experts in main memory together with `--draft-line` (it switches itself off then).

MIT licence, the same as Strata (see `LICENSE`).
