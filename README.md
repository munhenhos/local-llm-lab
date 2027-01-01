# Muse Glimmer 1.5 on up to 8 NVIDIA cards, several conversations at once (patch for Strata)

**Also here:** [Mistral 5 Nano on the same eight cards](mistral-5-nano/README.md), and [this patch for Strata v0.2.45](split-v0.2.45/README.md) in six parts.

**New (1 January 2027):** [faster reading and writing](faster-writing/README.md), third patch: a 28K prompt is read at 5,472 tokens per second instead of 3,436, and four conversations write 197 tokens per second together. It also fixes a small fault with request slots; for the version on this page the fix is [split/6-slot-reuse.patch](split/6-slot-reuse.patch), to be applied last.

**31 December 2026:** [faster writing](faster-writing/README.md). About 37% faster with one conversation and 173 tokens per second with four at once, with a tree of guesses and cards that get work only when they are free.

A patch against [Strata](https://github.com/Niko1221/Strata) v0.2.44 (engine 0.1.94, server 0.1.96). Strata's Glimmer engine runs on one or two cards; this lets it use up to eight, with `--parallel` conversations sharing the same weights.

**Status:** an experiment that works on one machine: eight RTX 30 cards of 8 to 10 GB, each on PCIe 2.0 x1. It is not an official Strata version. The code was written with an AI assistant and tested by running it; read it before you rely on it.

## What it changes
- `--gpus N` up to 8 for Glimmer, and `--layer-split a,b,c,...` to choose how many of the 52 layers each card holds.
- `--parallel N` together with several cards: every conversation has its own context, the weights are loaded once.
- While reading a long prompt all cards work at the same time, each on a different piece of the text.
- Server: a request that reaches its thinking limit continues in its own slot instead of reading the whole text again in another one.

Earlier work on the same reading problem with two cards: Strata issue #11431 and pull request #11757. #11757 changes the same loop, so it does not apply on top of this patch. Requests for more cards: #11731 and #11865.

## Use
```
git clone https://github.com/Niko1221/Strata && cd Strata && git checkout v0.2.44
git apply glimmer-multi-gpu.patch
cmake -S engine -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DSTRATA_ENABLE_CUDA=ON -DSTRATA_BUILD_GLIMMER=ON -DSTRATA_BUILD_TESTS=OFF -DSTRATA_BUILD_INKLING2=OFF -DSTRATA_BUILD_INKLING=OFF -DCMAKE_CUDA_ARCHITECTURES=86
ninja -C build strata-glimmer
```
Settings used for the results (the 10 GB card is last because it also holds the drafter):
```
GLIMMER_SM86_INT8_PREFILL=1 CUDA_DEVICE_MAX_CONNECTIONS=32
--gpus 8 --layer-split 8,7,7,7,7,7,7,2 --ctx 98304 --parallel 4 --prefill-chunk 512 --kv auto --draft <DFlash Q8_0 file>
```

## Same question, same words?
With randomness off and `--suffix 0`, a long prompt read from the start gave the same words in every slot, alone and with three others running (five texts of 8k to 29k tokens, four reads each for four of them, three for the fifth). A prompt the server still remembers is computed a little differently from one read again, so those two can drift apart, and so can runs with the suffix helper on (Strata's default).

## Known limits
- All results are from one machine with eight RTX 30 cards (sm_86) under Linux, built with CUDA 13.1. Other card counts and other generations are not covered by them.
- Long texts are read one after the other. A request that reaches its thinking limit while another long text is being read waits for it (10 to 12 s in our worst test).
- Four conversations write in turns, not in one shared pass, so the total for four is about twice one alone, not four times.

MIT licence, the same as Strata (see `LICENSE`).
