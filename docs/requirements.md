# Terminal detection and counting

[Project instructions](../AGENTS.md) · [Implementation](architecture.md) · [Status](progress.md)

## Confirmed scope

The system takes PDF engineering drawings and performs one task, terminal
detection and counting. Terminal shapes come from a known template library.
The set of instances on a page is unknown until detection runs.

| What may vary | Consequence for the design |
| --- | --- |
| Number of terminals | Derive work from the input. A page with 100 terminals is an example, never an implicit buffer limit. |
| Classes and combinations | Support single-class and mixed drawings without quotas or an expected class ratio. |
| Locations and layout | Find endpoints on the current drawing. Never rely on coordinates learned from one page. |
| Supported template sizes and scales | Use the configured template bank and supported scale set. Preserve valid matches at the edges of the supported range. |

The library defines recognizable shapes. Its size does not determine the
number of detections. Check actual template assets and runtime configuration
before sizing a cache or assuming how many trials a candidate needs.

## Current output behavior to preserve

The [application](../sw/terminal_counter_endpoint_first.py) reports the
locations and classes of final detections through PDF annotations and
summarizes counts by page and document. Check `annotate_page` and
`process_pdf` on the working branch for the exact output format.

| Quantity | Meaning |
| --- | --- |
| Candidate | A possible endpoint supplied for evaluation. |
| Trial | One template match at a selected scale for one candidate. |
| Detection | A retained result after classification and post-processing. |
| Counted total | Male + Female + Ferrule. Unknown is reported separately. |

For example, a page with 2 Male, 1 Female, 1 Ferrule and 1 Unknown has
5 retained detections and a counted total of 4. This example describes
current software behavior. A change to how Unknown or Ferrule contributes
to the total is a product decision.

## Checks for changes that can affect output

- Compare final locations, classes, duplicates, per-class counts, totals and
  annotation placement. Equal totals alone can hide a missing terminal and a
  false positive.
- Include empty results, single-class pages, mixed pages, repeated symbols,
  boundary locations and workloads that cross a processing batch boundary.
  Verify that no tail entries disappear.
- Respect real per-invocation limits from the interface. Split work safely
  where supported or expose the unsupported input clearly. Never silently
  truncate a page or report partial counts as complete.
- Distinguish equality with the reference implementation from detection
  accuracy against independently labeled drawings. Report which was tested.
