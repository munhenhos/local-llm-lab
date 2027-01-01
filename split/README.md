# The patch in five parts

For Strata v0.2.44 (`464a7bde8`). Together they are `../glimmer-multi-gpu.patch`, with two differences:
- The per-card shared-memory limit is not in here: it is the same fix as Strata pull request #11503. **Apply #11503 first.**
- The code for more than two cards is now switched off for the HIP, SYCL and Metal engines. They share `glimmer_main.cpp`, and the single patch made it call two functions that only the CUDA engine has, so those builds would not link.

| Part | Lines | Needs | Changes the numbers? |
|---|---|---|---|
| 1 `more-than-two-cards`: planner and weights for up to 8 cards, `--layer-split`, a host buffer per card boundary | +183 -99 | #11503 | no |
| 2 `overlapped-reading`: every card works on its own piece of a long prompt | +223 -38 | 1 | not meant to: same kernels, but token embedding moves to the first card |
| 3 `request-lanes`: `--parallel N` with several cards, one engine per request on shared weights, and the server side | +348 -22 | 1, 2 | no |
| 4 `int8-reading-q6k`: Q6_K straight to INT8 under the existing opt-in `GLIMMER_SM86_INT8_PREFILL=1` | +125 -2 | nothing, also applies alone | only with that switch |
| 5 `16bit-hand-off`: the data between two cards in 16 bits instead of 32 (for slow PCIe links) | +41 -9 | 1, 2 | yes, slightly; always on in this version |

```
git checkout v0.2.44
gh pr diff 11503 --repo Niko1221/Strata | git apply
for p in 1 2 3 4 5; do git apply split/$p-*.patch; done
```

## Checked
- The five parts apply in this order and add up to the full version. Each step builds (CUDA 13.1, sm_86, GCC 15); part 4 also builds alone.
- Planner: 7,200 made-up setups with one or two cards give the same plan as v0.2.44; 21,600 with three to eight cards all give a valid split.
- Strata's server tests that touch request slots give the same result with and without part 3 (all pass).
- `glimmer_main.cpp` compiled for Metal no longer asks for functions the Metal engine does not have.
- `tools/check_no_ggml.py --sources` and `tools/check_no_mmq.py`: 0 problems.
- Every part ran on RTX 30 cards (PCIe 2.0 x1) and copied the right line out of every test text (up to 30k tokens). With the same chunk size and no reused prefix, parts 1 to 3 give the same greedy output.

Prefill in tokens per second, one conversation:

| Cards and file | Version | 6k | 16k | 30k |
|---|---|---|---|---|
| 3 (3080, 3060 Ti, 3070), IQ3_XXS | part 1 | 644 | 688 | |
| | parts 1-2 | 1,215 | 1,585 | 1,710 |
| | parts 1-4, INT8 | 1,321 | 1,745 | 1,896 |
| | parts 1-5, INT8 | 1,513 | 1,867 | 1,974 |
| | parts 1-5, INT8, `--prefill-chunk 512` | 1,363 | 1,550 | 1,597 |
| 4 (3080, 3060 Ti, two 3070), Q6_K | parts 1-3 | 742 | 1,005 | 1,114 |
| | parts 1-5, INT8 | 1,572 | 2,241 | 2,521 |
| 8, Q6_K, `--prefill-chunk 512` | part 1 | 407 | 410 | |
| | parts 1-2 | 1,330 | 2,078 | 2,549 |
| | parts 1-4, INT8 | 1,485 | 2,395 | 2,726 |
| | parts 1-5, INT8 | 2,008 | 3,053 | 3,480 |

INT8 = `GLIMMER_SM86_INT8_PREFILL=1`.

## Known limit, and not checked
- With part 3 and the default chunk size, two conversations (40k each) ran out of card memory on the three cards above and the engine did not start.
- HIP and SYCL builds.
- Golden-36 for parts 4 and 5.
- #11757, #11456 and #11439 change the same reading loop as part 2; only one of them can go in.

## Added on 1 January 2027
`6-slot-reuse.patch`, to be applied last: a request that arrived just as a slot became free could overwrite data the finishing one still read. Also corrected: the comment in part 4 said the direct way to INT8 has the same rounding as the way over BF16. It doesn't: it rounds once instead of twice, and 3.8 % of the weights differ by one step.
