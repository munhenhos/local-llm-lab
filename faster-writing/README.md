# Faster writing and reading with Muse Glimmer 1.5 on several cards

**New (1 January 2027): patch 3.** Reading is 32 to 77 % faster and one conversation writes about 25 % faster. It also fixes a small fault with request slots.

Three patches for [Strata](https://github.com/Niko1221/Strata), on top of sen4ik's stack for several cards ([#12496](https://github.com/Niko1221/Strata/pull/12496) to [#12501](https://github.com/Niko1221/Strata/pull/12501)) and the draft tree by alexderz ([#11460](https://github.com/Niko1221/Strata/pull/11460)). It is an experiment on one machine, not an official Strata version. The code was written with an AI assistant and tested by running it.

| Patch | What it does |
|---|---|
| `1-tree-several-cards.patch` | The tree of guesses from #11460 works with more than two cards and with `--parallel`. Two settings for the shape of the tree, with the values stuchapin909 found in [#12041](https://github.com/Niko1221/Strata/pull/12041) |
| `2-several-requests-at-once.patch` | A request gives a card its work only when its data has arrived and the card is free, so requests no longer slow each other down. Also a faster hand-over between cards and one kernel instead of two for the largest part of a Q6_K layer |
| `3-faster-reading-and-two-passes.patch` | Reading: more chunks ready ahead on every card, unpacked matrices stay in free VRAM, all chunks of a prompt in one chain. Writing: up to 32 guesses in two passes, Q8_0 matrices in tiles, a smaller hand-over between cards. Fixes a slot fault: a request that arrived just as a slot became free could overwrite data the finishing one still read |

## Build
```
git clone https://github.com/Niko1221/Strata && cd Strata
git fetch origin 89c8d3f1884961215fbb695e7f85e89d0430f8dc 105705054c5b8f19932377b39cf6af3f3d899276   # the stacks of 30 December (Strata v0.2.47); #12501 has moved on since
git checkout 89c8d3f18
git merge 105705054        # one conflict in glimmer_engine.cu: keep both sides, delete only the three marker lines
git apply ../local-llm-lab/faster-writing/1-tree-several-cards.patch
git apply ../local-llm-lab/faster-writing/2-several-requests-at-once.patch
git apply ../local-llm-lab/faster-writing/3-faster-reading-and-two-passes.patch
```
Then build as usual.

## Switches
Everything is off unless you set it.
```
GLIMMER_DRAFT_TREE=1  GLIMMER_TREE_BETA=0.5  GLIMMER_TREE_TAU=1.5
STRATA_GLIMMER_LATE_HANDOUT=1      # a card gets work only when it is free (matters from two requests on)
STRATA_GLIMMER_TAPS_AFTER_HOP=1    # the copies for the drafter leave a card after the hand-over
STRATA_GLIMMER_HOP_PARTS=4         # the hand-over between two cards in 1 to 4 parts
STRATA_GLIMMER_Q6_FFN=1            # gate and up of a Q6_K layer in one kernel, same rounding as before
STRATA_GLIMMER_BP_HEAD_ROWS=1      # temperature 0 with a drafter: the plain LM head, 14 ms less per step here
```
With patch 3, reading:
```
STRATA_GLIMMER_READ_ONE_GO=1          # the chunks for the drafter and the last chunk run in the same staggered chain as the others
STRATA_GLIMMER_READ_AHEAD=4           # chunks handed out ahead per card (2 before)
STRATA_GLIMMER_READ_PARTS=4           # hand-over between cards in 1 to 8 parts
STRATA_GLIMMER_READ_WORDS_AHEAD=1     # rows of the word table are copied to the first card ahead of time
STRATA_GLIMMER_KEEP_UNPACKED=600      # keep unpacked matrices in free VRAM, leave this many MiB free on every card
STRATA_GLIMMER_READ_SMALL=2000,7000   # chunks of 128 for up to 2,000 new tokens, 256 for up to 7,000
```
With patch 3, writing (these replace the values above):
```
GLIMMER_TREE_WAVE=32  GLIMMER_TREE_WAVE_LANES=3    # up to 32 guesses in two passes one card apart, with up to 3 requests at once
GLIMMER_TREE_BETA=0.75  GLIMMER_TREE_FLOOR=0
STRATA_GLIMMER_Q80_TILES=1            # Q8_0 matrices in tiles; many matrices of a "Q6_K" file are Q8_0
STRATA_GLIMMER_Q6_QKVG=1              # q, k, v and gate of a layer in one job
STRATA_GLIMMER_HOP_BITS=12            # hand-over while writing with 12 bits instead of 16 (changes rounding a little)
STRATA_GLIMMER_HOP_PARTS=8
STRATA_GLIMMER_DRAFT_SCORES=1         # sampling scores of the guesses are worked out on the card
STRATA_GLIMMER_BP_HEAD_ROWS=0
```

## Result
Muse Glimmer 1.5 Q6_K, DFlash Q8_0, RTX 3080 + 3060 Ti + 6x 3070, PCIe 2.0 x1, 4 slots of 96K, temperature 1.0. Card memory at +800 MHz in every column. 500 tokens per answer, 2 to 4 runs, tok/s:

| One request | Linear draft | Tree | + patch 2 | + patch 3 |
|---|---|---|---|---|
| Code | 105 | 102 | 113 | 145 |
| Math | 67 | 76 | 84 | 110 |
| Agent task | 35 | 57 | 62 | 69 |
| Research | 41 | 50 | 52 | 69 |
| Summary | 33 | 42 | 46 | 68 |
| Chat | 30 | 40 | 43 | 52 |
| Translation | 32 | 38 | 41 | 51 |
| Role play | 28 | 33 | 37 | 45 |
| **Average** | **38** | **48** | **53** | **66** |

| Requests at once, total | Tree | + patch 2 | + patch 3 |
|---|---|---|---|
| 1 | 40 | 44 | 58 |
| 2 | 69 | 90 | 108 |
| 3 | 74 | 125 | 146 |
| 4 | 93 | 173 | **197** |

Prefill, tok/s:

| Prompt | Patches 1 and 2 | + patch 3 | Gain |
|---|---|---|---|
| 1.6k | 1,283 | 1,696 | +32 % |
| 4k | 1,365 | 2,419 | +77 % |
| 16k | 2,995 | 4,457 | +49 % |
| 28k | 3,436 | 5,472 | +59 % |
| 60k | 3,947 | 5,701 | +44 % |
| 4 x 16k at once | 2,968 | 4,631 | +56 % |

## Quality
- **Patch 2:** with the same seed, 28 of 32 answers to a coding task are word for word the same with and without it, and both versions get 31 of the 32 right (with the linear draft: 31 with patch 2, 30 without).
- **Patch 3, reading:** without sampling the answers are identical letter for letter with and without the reading switches (16 of 16 prompts, 155 to 8,885 tokens; `READ_SMALL` was not part of that test).
- **Patch 3, all on:** 79 of 84 coding and English tasks right (77 before), 121 of 128 repeated coding questions right (119 before).
- **Tree against no tree:** 46 long reading-and-writing jobs, four rounds each. On average 13.8 good results per round with the tree and 13.3 without it, where one round alone varies by 3 to 4. The jobs took about 19 % less time with the tree.

## Limits
- Tested on one machine: eight RTX 30 cards (sm_86), PCIe 2.0 x1, CUDA 13.1, Linux. Other card counts and generations are not tested.
- The GPU unit tests of the tree were not run, only the engine with real texts.
- With one card, patch 2 only brings the Q6_K kernel and the LM head switch; the rest is about several cards.

MIT licence, the same as Strata.
