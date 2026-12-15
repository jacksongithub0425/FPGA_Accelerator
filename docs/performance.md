# Performance evidence

[Status](progress.md) · [Architecture](architecture.md) · [Verification workflow](../.agents/skills/verify-terminal-counter/SKILL.md)

Optimize elapsed time per correctly processed page. Compare the same inputs,
output requirements and measurement boundaries. A clock target is a design
choice. The product goal is accurate detection and counting.

## What has been demonstrated

These links pin the development evidence at revision `7ef541d`. Each row
applies only to the listed build and workload.

| Evidence | Scope | Result |
| --- | --- | --- |
| Implemented | [Standalone B2](https://github.com/jacksongithub0425/FPGA_Accelerator/blob/7ef541db49a714e804b461446df11f39adb5f935/logs/b2_20260819/PRIORITY5_EVIDENCE.md) | 8.000 ns period, WNS +0.011710 ns, WHS +0.012492 ns. This route met timing. |
| Board-Verified | [Standalone B2 matcher](https://github.com/jacksongithub0425/FPGA_Accelerator/blob/7ef541db49a714e804b461446df11f39adb5f935/logs/b2_board_20260819/B2_BOARD_SESSION.md) | Observed 125 MHz. Phase S fixtures passed 7/7 and hardware fixtures passed 9/9. No full PDF was timed in this test. |
| Implemented | [Combined B2, selected build](https://github.com/jacksongithub0425/FPGA_Accelerator/blob/7ef541db49a714e804b461446df11f39adb5f935/logs/b2prod_20260821/GATE_B_C_EVIDENCE.md) | 10.000 ns period, WNS +0.135 ns, WHS +0.008 ns, TNS and THS zero. |
| Board-Verified | [Combined B2, Stage 1](https://github.com/jacksongithub0425/FPGA_Accelerator/blob/7ef541db49a714e804b461446df11f39adb5f935/logs/b2prod_20260821/stage1/STAGE1_EVIDENCE.md) | Live FCLK0 100 MHz. Synthetic gates passed, including 63,078,400 bytes each way through the binarizer and 9/9 matcher cases. |

These results do not establish 125 MHz operation of the combined build.
A 200 MHz request would require new implementation and board evidence.

## Estimates with different workloads

| Estimated matching time | Scope and source |
| --- | --- |
| 303.401 s/page at 125 MHz or 379.251 s/page at 100 MHz | [Production initial matching model](https://github.com/jacksongithub0425/FPGA_Accelerator/blob/7ef541db49a714e804b461446df11f39adb5f935/docs/PRIORITY_B2_PROD_100MHZ_PLAN.md). Excludes later refinement and other page stages. |
| 20.405 s/page at 125 MHz | [Phase S per-trial ROI with B2](https://github.com/jacksongithub0425/FPGA_Accelerator/blob/7ef541db49a714e804b461446df11f39adb5f935/logs/b2_20260819/PRIORITY5_EVIDENCE.md). This projection assumes a changed search region. |

Do not quote these estimates as measured PDF latency or a demonstrated
speedup. Different search regions may change the winning match.

## How to record a new result

1. Identify the revision, standalone or combined build, matching hardware
   artifacts, tool and runtime versions, backend and observed clock.
2. State the workload and timer boundaries. Record page dimensions,
   candidates, trials, refinements, detections and counted total separately.
3. Time rendering, candidate preparation, binarization, extraction, initial
   matching, refinement, post-processing and annotation. Count overlapping
   work only once. If DMA and core execution share a timer, keep them
   together. Report unmeasured portions explicitly.
4. Attach the relevant parity result and a sanitized evidence link. Mark
   each figure **Estimated** (model), **Simulated** (C/RTL simulation),
   **Implemented** (physical build) or **Board-Verified** (observed on
   hardware). Distinguish a live clock from a configured clock and inferred
   cycles from hardware counters.

For a workload with 44 candidates and 1,200 trials, the mean is about 27.3
trials per candidate. It says nothing about the size of the template bank
or the fraction of time spent in matching. Group trials by patch and template
dimensions before ranking optimization opportunities.
