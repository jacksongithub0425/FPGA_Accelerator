# Engineering decisions

[Project instructions](../AGENTS.md) · [Requirements](requirements.md) · [Current status](progress.md)

## Confirmed product scope

**Detect and count terminals in PDF engineering drawings using a known
template library.** The drawing determines how many instances occur and
where. The application must handle changing mixes of terminal types.
Keep those requirements independent of the choice of hardware, number of
processing elements, clock frequency and scheduling policy.

## Accepted for the combined implementation

- **Keep per-candidate classification on the PS.** The host already sequences
  trials and can retain the winning score and box. Keep the trial order and
  strict greater-than comparison for equal scores. Revisit the parked
  classification IP if measured classification cost justifies it.
  [Partition decision](https://github.com/jacksongithub0425/FPGA_Accelerator/blob/7ef541db49a714e804b461446df11f39adb5f935/README.md)
- **Keep anchor-adjusted refinement on the PS.** A best raw score and its
  coordinates cannot reconstruct the full correlation map. Moving this step
  requires equivalent information and a new parity check.
  [Refinement implementation](https://github.com/jacksongithub0425/FPGA_Accelerator/blob/7ef541db49a714e804b461446df11f39adb5f935/sw/terminal_counter_endpoint_first.py)
- **Use the matching production reference for B2 qualification.** The older
  CPU backend differs in binarization and patch organization. Compare
  `pl-all` with `cpu-production` in the same runtime environment and check
  matcher results on identical extracted patches.
  [Qualification plan](https://github.com/jacksongithub0425/FPGA_Accelerator/blob/7ef541db49a714e804b461446df11f39adb5f935/docs/PRIORITY_B2_PROD_100MHZ_PLAN.md)

## Proposals awaiting evidence

| Proposal | Evidence needed to decide |
| --- | --- |
| Reduce trials or crop the search area | Demonstrate that the winning location and class survive across supported inputs. An interior ROI winner alone cannot rule out a better match outside. |
| Cache templates or reuse patches | Measure repeated identical data, saved transfers and BRAM pressure for the configured banks and scales. |
| Add parallel lanes or raise FCLK0 | Profile the limiting stage, then compare achieved throughput, routing, timing, memory traffic and output parity on the same workload. |

Record a new decision with its scope, reason, supporting evidence and what
would justify reopening it. Mark superseded decisions explicitly so an old
experiment cannot silently become a requirement.
