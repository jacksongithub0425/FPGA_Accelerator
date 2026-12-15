# FPGA_Accelerator

## Highest project priority — correct terminal detection and counting

Apply these instructions only to this repository. Use this section as the
authoritative statement of the intended product output. It takes precedence
over conflicting examples, roadmaps, benchmark targets and implementation
shortcuts in project documents. Follow higher-priority instructions and any
explicit change the user makes to these requirements.

- Accept engineering drawings as PDFs. Detect, locate, classify and count
  terminals using the known template library. Preserve the annotated drawing
  and the counts users rely on.
- Drawings vary in layout, terminal count, positions and mix. Handle all-male,
  all-female and mixed pages. Never infer a quota, class balance, fixed search
  location or maximum count from a sample. Treat 50 and 100 as examples.
- Preserve supported inputs and final results when optimizing. Never trade
  missed terminals, duplicates or changed classes for better latency without
  an explicit change to the product requirements.
- Separate candidates, matching trials, detections and counted terminals.
  Preserve current counting semantics in [requirements](docs/requirements.md).

If an implementation disagrees with this contract, identify the discrepancy.
Do not redefine the requested output to match a run. Reuse confirmed decisions
without asking the user to repeat them. Ask only about unresolved choices
that affect the requested work.

## Where to start

Read [requirements](docs/requirements.md) and [progress](docs/progress.md)
before design or implementation work. Check the actual branch and revision.
The two branches may contain different code even when these notes match.

| Task | Read next |
| --- | --- |
| PS/PL partition, HLS, RTL, DMA, memory or driver changes | [Architecture](docs/architecture.md) and the applicable interface contract |
| Latency, bottlenecks, clock targets or resource tradeoffs | [Performance](docs/performance.md) and [decisions](docs/decisions.md) |
| Validation, behavior changes or readiness claims | [Verification workflow](.agents/skills/verify-terminal-counter/SKILL.md) and the applicable board runbook |

## Keep the project current

- Record an accepted change in the relevant document alongside the code.
  Update progress after a milestone with evidence, remaining gaps and the
  next actionable check. Keep proposals distinct from decisions.
- When the user changes the product contract, update this section and the
  detailed requirements together. Keep run-specific numbers in performance.
- Attribute every timing or speed claim to its workload, build, clock and
  validation level. Distinguish standalone IP from a combined overlay.
- Keep private drawings, identifiers, local paths, per-detection geometry and
  raw customer data out of this public repository. Follow its data policy.
