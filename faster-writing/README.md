# Faster writing with Muse Glimmer 1.5 on several cards

Two patches for [Strata](https://github.com/Niko1221/Strata), on top of sen4ik's stack for several cards ([#12496](https://github.com/Niko1221/Strata/pull/12496) to [#12501](https://github.com/Niko1221/Strata/pull/12501)) and the draft tree by alexderz ([#11460](https://github.com/Niko1221/Strata/pull/11460)). It is an experiment on one machine, not an official Strata version. The code was written with an AI assistant and tested by running it.

| Patch | What it does |
|---|---|
| `1-tree-several-cards.patch` | The tree of guesses from #11460 works with more than two cards and with `--parallel`. Two settings for the shape of the tree, with the values stuchapin909 found in [#12041](https://github.com/Niko1221/Strata/pull/12041) |
| `2-several-requests-at-once.patch` | A request gives a card its work only when its data has arrived and the card is free, so requests no longer slow each other down. Also a faster hand-over between cards and one kernel instead of two for the largest part of a Q6_K layer |

## Build
```
git clone https://github.com/Niko1221/Strata && cd Strata
git fetch origin pull/12501/head pull/11460/head
git checkout 89c8d3f18
git merge 105705054        # one conflict in glimmer_engine.cu: keep both sides, delete only the three marker lines
git apply ../local-llm-lab/faster-writing/1-tree-several-cards.patch
git apply ../local-llm-lab/faster-writing/2-several-requests-at-once.patch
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

## Result
Muse Glimmer 1.5 Q6_K, DFlash Q8_0, RTX 3080 + 3060 Ti + 6x 3070, PCIe 2.0 x1, 4 slots of 96K, temperature 1.0. Card memory at +800 MHz in every column. 500 tokens per answer, 2 to 4 runs, tok/s:

| One request | Linear draft | Tree | Tree + patch 2 |
|---|---|---|---|
| Code | 105 | 102 | 113 |
| Math | 67 | 76 | 84 |
| Agent task | 35 | 57 | 62 |
| Research | 41 | 50 | 52 |
| Summary | 33 | 42 | 46 |
| Chat | 30 | 40 | 43 |
| Translation | 32 | 38 | 41 |
| Role play | 28 | 33 | 37 |
| **Average** | **38** | **48** | **53** |

| Requests at once, total | Tree | Tree + patch 2 |
|---|---|---|
| 1 | 40 | 44 |
| 2 | 69 | 90 |
| 3 | 74 | 125 |
| 4 | 93 | **173** |

Prefill doesn't change (3,436 tok/s on a 28K prompt). With the same seed, 28 of 32 answers to a coding task are word for word the same with and without patch 2, and both versions get 31 of the 32 right (with the linear draft: 31 with patch 2, 30 without).

## Limits
- Tested on one machine: eight RTX 30 cards (sm_86), PCIe 2.0 x1, CUDA 13.1, Linux. Other card counts and generations are not tested.
- The GPU unit tests of the tree were not run, only the engine with real texts.
- With one card, patch 2 only brings the Q6_K kernel and the LM head switch; the rest is about several cards.

MIT licence, the same as Strata.
