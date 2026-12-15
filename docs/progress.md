# Project handoff

[Requirements](requirements.md) · [Architecture](architecture.md) · [Evidence](performance.md) · [Decisions](decisions.md)

## Which revision am I looking at?

- The original [main snapshot](https://github.com/jacksongithub0425/FPGA_Accelerator/tree/f004d8cbfffd9560eed1cc419c153cbd51727d33)
  contains the initial HLS and software layout. Check the available files
  before applying later driver or board procedures.
- [PR #1](https://github.com/jacksongithub0425/FPGA_Accelerator/pull/1)
  contains the development work on `agent/publish-hls-sw-docs`. The evidence
  below refers to [revision 7ef541d](https://github.com/jacksongithub0425/FPGA_Accelerator/blob/7ef541db49a714e804b461446df11f39adb5f935/README.md). Shared documentation
  does not bring that implementation into the earlier branch.

## Last verified milestones in the development evidence

| Scope | Status |
| --- | --- |
| Standalone B2 matcher | Timing closed and board fixtures passed at 125 MHz. |
| Combined B2 overlay | Timing closed and synthetic board gates passed at 100 MHz. |
| Full qualification | The cited records do not demonstrate complete on-board production parity or a verified end-to-end latency target. |

The [board plan](https://github.com/jacksongithub0425/FPGA_Accelerator/blob/7ef541db49a714e804b461446df11f39adb5f935/docs/PRIORITY_B2_PROD_100MHZ_PLAN.md) records the
Gate 7 recovery rerun and the remaining checks. The standalone and combined
results have separate [evidence](performance.md).

## Before choosing an optimization

1. Check for newer results on the actual working revision. Identify the
   loaded overlay and live FCLK0. Keep an unversioned wall time separate
   from a qualified measurement.
2. For the combined B2 qualification path, check runtime equivalence and
   maximum-page memory feasibility. Verify the first real PDF, a stress
   page followed by a small rerun, and the full 36-page production parity
   run. Keep any incomplete stage open until its own evidence is available.
3. On a verified page, record the stage times and trial-size distribution
   described in [performance](performance.md). Compare output parity and
   seconds saved per page before committing to a new clock or datapath.

When a milestone changes, update this page with the exact build, date,
result, remaining gap and next check. Keep detailed measurements and
decision history in their own documents.
