# How the accelerator produces a count

[Output requirements](requirements.md) · [Decisions](decisions.md) · [Performance](performance.md)

This describes the combined three-core design at
[development revision 7ef541d](https://github.com/jacksongithub0425/FPGA_Accelerator/blob/7ef541db49a714e804b461446df11f39adb5f935/README.md).
Check the current checkout before using its commands or interfaces. Early
revisions of `main` describe a planned four-core pipeline.

## Data flow for one page

| Step | Owner | Work and result |
| --- | --- | --- |
| 1. Prepare the drawing | ARM processing system (PS) | Read the PDF, render a grayscale raster and extract text and vector information for endpoint analysis. |
| 2. Binarize | FPGA programmable logic (PL), `binarize_core` | Filter and threshold pixels. Write the binary page to shared DDR. |
| 3. Find candidates | PS | Apply the configured text handling and endpoint rules. Build candidate descriptors and choose the applicable template bank. |
| 4. Extract patches | PL, `patch_extract_core` | Read the binary page from DDR. Return patch pixels and metadata so software can associate results with the right candidates. |
| 5. Match | PS and PL, `tme_top` | The PS schedules each trial. The matcher consumes a patch and a scaled template and returns the best score and local coordinates. |
| 6. Resolve and report | PS | Reduce scores, translate local coordinates, refine where needed, suppress duplicates, annotate the PDF and report counts. |

PDF is the system input. The PL consumes pixels, descriptors and templates.
The detector can return geometry for a separate annotation step. Include that
step when measuring complete PDF turnaround.

## Combined overlay interfaces

The [driver](https://github.com/jacksongithub0425/FPGA_Accelerator/blob/7ef541db49a714e804b461446df11f39adb5f935/sw/tme_driver.py) uses one AXI4-Lite control window
per core. Use the hardware handoff matching the bitstream for offsets.
The five DMA instances have distinct jobs.

| DMA | DDR to stream | Stream to DDR |
| --- | --- | --- |
| `axi_dma_binarize` | Gray pixels | Binary pixels |
| `dma_pe_data` | Candidate descriptors | Patch pixels |
| `dma_pe_meta` | — | Patch metadata |
| `axi_dma_patch` | Patch pixels for matching | — |
| `axi_dma_templ` | Scaled template pixels | — |

The extractor also reads the page through its AXI memory master. A valid
patch ends with its own pixel `TLAST`. The matcher returns score and coordinates
through registers. It does not export the score map needed for anchor-adjusted
refinement. The PS performs that step and the final classification.
`class_score_core` is parked in this design.

Use the applicable revision of `docs/pl_interface_contract.md` for coordinate
frames, descriptor validity, numeric behavior, framing, status and recovery.
See the [pinned interface contract](https://github.com/jacksongithub0425/FPGA_Accelerator/blob/7ef541db49a714e804b461446df11f39adb5f935/docs/pl_interface_contract.md)
when comparing this snapshot with an older checkout.
