# Virtual Memory Lab — concise project report

## Project objective

Demonstrate how a finite set of physical frames handles a virtual-memory page-reference string. The application is a single integrated program: inputs feed the replacement engine and working-set analyzer, which feed the comparison view, trace exports, and activity log.

## Phase 1 — System design and planning (20 marks)

**Problem:** When a referenced page is absent from available frames, the operating system must fetch it and choose a resident page to evict. Different policies can produce different page-fault totals.

**Design/modules:** (1) validated input and CLI/menu, (2) reusable replacement engine for FIFO/LRU/Optimal, (3) working-set analyzer for recent distinct-page demand, (4) comparison and reporting to terminal/TXT/CSV, and (5) activity logging. Core data structures are a fixed-length frame list, load-time and last-use maps, and a list of per-reference `Step` records.

**Flow:** User input → validation → replacement/working-set calculation → per-step trace and aggregate metrics → console and saved evidence. Each algorithm starts from the same empty frames and same input.

**Replacement pseudocode:**

```text
for each requested page at index i:
    if page is already resident: record HIT
    else:
        record PAGE FAULT
        if an empty frame exists: place page there
        else choose victim:
            FIFO: resident with earliest load index
            LRU: resident with earliest last-used index
            Optimal: resident whose next use is farthest in the future
        evict victim and load requested page
    record frame snapshot and update access history
calculate hits, faults, and ratios
```

## Phase 2 — Core resource-management modules (20 marks)

Three related virtual-memory modules are implemented in one Python application: page replacement simulation; working-set sizing to discuss memory pressure; and comparative performance reporting. FIFO evicts the earliest loaded resident page. LRU evicts the resident with the oldest most-recent-use index. Optimal evicts the page whose next reference is farthest away (or absent from the remaining input), so it is a theoretical lower-bound comparison. The app has a menu and batch CLI, no external dependencies, and exports TXT/CSV evidence. Bash is not needed for this cross-platform Python project; optional Windows batch launchers are included.

## Phase 3 — Analysis and comparison (20 marks)

Sample reference: `7, 0, 1, 2, 0, 3, 0, 4, 2, 3`; frame count: 3.

| Policy | Faults | Hits | Fault rate | Interpretation |
| --- | ---: | ---: | ---: | --- |
| FIFO | 9 | 1 | 90% | Oldest loaded page can be evicted even if it was used recently. |
| LRU | 8 | 2 | 80% | Recent-use history avoids one fault on this trace. |
| Optimal | 6 | 4 | 60% | Uses future knowledge, unavailable to a real online policy; benchmark only. |

The trace-specific result does not prove one policy wins on all workloads. The generated comparison CSV, step traces, and comparison graph retain the observations. Menu option 6 plots faults as the frame count changes; option 3 counts distinct pages in a sliding window. If working-set demand repeatedly exceeds frames available to a process, it is a useful warning sign for possible thrashing, not a full timing model of a real OS.

## Phase 4 — Testing and reliability (20 marks)

Eight unit tests cover the known sample totals, repeated-page hit, FIFO and Optimal eviction choices, one-frame boundary, malformed/negative references, invalid frame counts and algorithm, working-set window bounds, and generated visualizations. Input validation and file errors are caught at the user boundary; rejected menu operations are logged. Run `python -m unittest discover -s tests -v`.

## Phase 5 — Documentation and demonstration (20 marks)

Start with `python app.py` and select `4` to load the included Lab 3 input and show the policy comparison. Select `6` with a maximum of 6 frames to show the frame-sensitivity table and graph. The app prints the fault/hit table and saves per-policy traces, a comparison CSV, and SVG graphs. `outputs/` contains sample console transcripts, trace exports, and visual evidence. The README contains setup, usage, file map, and test instructions.

## Limitations

The program models page residency and replacement only; it does not model actual hardware page tables, disk latency, dirty-page writeback, or concurrent processes. Optimal requires knowledge of the future reference string and is included as a comparison bound. The working-set warning is a teaching aid, not a production thrashing detector.

## Future enhancements

Possible extensions include a desktop/web interface with animated frames, custom process IDs and per-process frame quotas, dirty-page and disk-latency modeling, importing larger traces, and graph export to PNG/PDF.

## Live demonstration and individual viva

**Demo (about 2 minutes):** load the included sample (menu 4); explain one frame replacement in the Optimal trace; compare the fault totals; run option 6 to vary frames and discuss the curve; then enter a malformed reference to show validation.

**Viva prompts:** Why does Optimal provide a benchmark rather than a practical online policy? How does LRU choose a victim? What do hit ratio and fault ratio mean? Why can a small frame allocation increase paging pressure? What assumptions make this working-set view an approximation? Each student should be able to explain the code section they contributed.

**GitHub handoff:** from the project folder, run `git init`, `git add .`, and `git commit -m "Add Virtual Memory Lab capstone"`; create an empty repository in your GitHub account, then add its remote and push the main branch. Review the generated traces/log before committing if you do not want run artifacts in version control.
