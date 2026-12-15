---
name: verify-terminal-counter
description: Verify FPGA_Accelerator terminal detection and counting changes, PS/PL interfaces, timing results and page performance claims. Use for implementation reviews, regression planning, board qualification and benchmark comparisons in this repository.
---

# Verify Terminal Counter changes

Read the root [project instructions](../../../AGENTS.md) and
[output requirements](../../../docs/requirements.md). Identify the current
revision, backend and test scope. Select the checks affected by the change.
For a documentation-only change, verify claims and links against sources.

## Check the affected boundary

- **Detector or templates.** Compare the applicable reference on the same
  inputs. Include empty, single-class, mixed, repeated and edge cases.
  Check positions, labels, ties, duplicates, counts and PDF annotations.
- **HLS or RTL.** Run the applicable golden tests, C simulation and RTL
  co-simulation. Cover arithmetic widths, rounding, equal scores, minimum
  and maximum supported geometry, stalls and repeated invocations.
- **Driver, DMA or overlay.** Follow the matching interface contract and
  board runbook. Check the bitstream and hardware handoff pair, live clocks,
  buffer sizes, byte counts, descriptor ordering, stream framing, timeout
  recovery and safe reuse. Expose any CPU fallback in the tested path.
- **Timing or throughput.** Check the routed setup, hold and pulse-width
  reports, clock constraints and relevant unconstrained paths. Compare
  the same workload and output semantics. Use [performance](../../../docs/performance.md)
  to separate measurements, implementation results and projections.

## Report what the evidence supports

For the combined B2 path, follow the
[board runbook](https://github.com/jacksongithub0425/FPGA_Accelerator/blob/7ef541db49a714e804b461446df11f39adb5f935/sw/BOARD_RUNBOOK.md) and
[qualification plan](https://github.com/jacksongithub0425/FPGA_Accelerator/blob/7ef541db49a714e804b461446df11f39adb5f935/docs/PRIORITY_B2_PROD_100MHZ_PLAN.md)
for the matching revision. Verify exact final locations and classes, absolute
score error at most 0.005 and inline matcher parity on identical patches.
Check the actual count and annotation output as well.

Report what ran, the reference and build used, failures and checks still
unverified. Keep a simulated pass separate from a board result. Record new
evidence in [progress](../../../docs/progress.md) when a milestone changes.
