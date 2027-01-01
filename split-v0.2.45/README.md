# The patch in six parts, for Strata v0.2.45

The same work as in [`../split`](../split/README.md), moved to Strata v0.2.45. That version already contains #11503, so nothing else has to be applied first.

```
git checkout v0.2.45
for p in 1 2 3 4 5 6; do git apply ../local-llm-lab/split-v0.2.45/$p-*.patch; done
```

| Part | Lines | Needs | Changes the numbers? |
|---|---|---|---|
| 1 `more-than-two-cards`: planner and weights for up to 8 cards, `--layer-split`, a host buffer per card boundary | +186 -100 | nothing | no |
| 2 `overlapped-reading`: every card works on its own piece of a long prompt; the layers are handed out in turn, one per card | +259 -90 | 1 | not meant to: same kernels, but token embedding moves to the first card |
| 3 `request-lanes`: `--parallel N` with several cards, one engine per request on shared weights, and the server side | +353 -24 | 1, 2 | no |
| 4 `int8-reading-q6k`: Q6_K straight to INT8 under the existing opt-in `GLIMMER_SM86_INT8_PREFILL=1` | +125 -2 | nothing | only with that switch |
| 5 `16bit-hand-off`: the data between two cards in 16 bits instead of 32 (for slow PCIe links) | +41 -9 | 1, 2 | yes, slightly; always on in this version |
| 6 `large-unpack-pool`: with 3 or more sm_86 cards, the 256 MiB unpack pool wherever it fits, not only with 3 GiB free | +21 -1 | 1, 3 | possibly slightly: the pool size decides how a product is cut |

New against the version for v0.2.44:
- Part 2 no longer has its own progress ring. It widens the one from #11431 to one event per card; with two cards that is the official behaviour.
- Tensor parallel (`--tp`) stays as it is and is left out of lanes, `--layer-split` and the staggered reading.
- `--slot-cache-mib` is one budget: with N lanes each lane gets 1/N of it.
- The first norm after a card change also calls `sm120_w2.invalidate_q8()`, as every other norm in v0.2.45 does.

## Checked
- The six parts apply in this order to a clean v0.2.45. Each step builds (CUDA 13.1, sm_86, GCC 15). The full version also builds for HIP (ROCm 7.2.4, gfx1030); it was not run there.
- Planner: 7,200 made-up setups with one or two cards give the same plan as v0.2.45; 21,600 with three to eight cards all give a valid split.
- `glimmer_protocol_tests` pass. Strata's 21 server test files that touch request slots give the same result with and without the patch (two tests in `test_v0245_r3_lane1_all.py` fail in both).
- `tools/check_no_ggml.py --sources`: 0 problems.

- Ran on eight RTX 30 cards (PCIe 2.0 x1), Q6_K, `--prefill-chunk 512 --layer-split 7,7,7,7,7,7,7,3`, INT8, with v0.2.45's own server: 11 of 11 lines copied right, and the same answers letter by letter as the v0.2.44 form on the three texts of 28k tokens.

Prefill in tokens per second on those eight cards:

| | v0.2.44 form | v0.2.45 form |
|---|---|---|
| one conversation, 28k | 3,632 | 3,504 |
| four at once, 16k each | 2,870 | 2,893 |
| four at once, 60k each | 3,782 | 3,944 |

## Known limits, and not checked
- With part 3 and the default chunk size, two conversations of 40k ran out of card memory on three 8-10 GB cards; `--prefill-chunk 1024` was needed there (measured on the v0.2.44 form).
- The v0.2.45 form on two, three and four cards was not run. The v0.2.44 form was, see [`../split`](../split/README.md).
- Two sm_120 cards, tensor parallel, `--slot-cache-mib` with lanes, SYCL and Metal builds, Golden-36.

## Added on 1 January 2027
`7-slot-reuse.patch`, to be applied last: a request that arrived just as a slot became free could overwrite data the finishing one still read. Also corrected: the comment in part 4 said the direct way to INT8 has the same rounding as the way over BF16. It doesn't: it rounds once instead of twice, and 3.8 % of the weights differ by one step.
