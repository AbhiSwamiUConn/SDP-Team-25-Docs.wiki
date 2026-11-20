# OCR Module (What We Took From the POC)

The OCR module, packaged as `ocr_extract`, is our rebuild of the STCA POC's extraction code. The POC's logic was tuned against real TE drawings, so starting from scratch would have cost accuracy. Instead, we copied the parts that worked, rewrote the parts that caused problems, and dropped the parts that belonged to other modules. The POC itself stays in the repository unmodified as a reference.

## The pipeline we kept

For each page, the module runs the same five steps the POC did:

1. **Route the page.** The module checks how much selectable text the page contains and whether it includes images. Pages with plenty of real text take the **native** route and read text straight from the PDF. Scanned pages take the **OCR** route. Pages in between take the **hybrid** route, which tries native text first and switches to OCR if the result looks weak.
2. **Render the page** to an image at a resolution that depends on the route: 200 DPI for native, 300 for hybrid and 400 for OCR.
3. **Find table layouts.** Drawings are inconsistent, so the POC tries three strategies and keeps them all as competing "hypotheses": bordered contours (finding drawn rectangles with OpenCV), line morphology (finding horizontal and vertical lines), and borderless whitespace (grouping characters by spacing).
4. **Build a cell graph.** Each hypothesis becomes a grid of cells with stable ids like `p0-r3-c2` (page, row, column).
5. **Recognize text.** Native pages assign PDF text spans to cells by their center point. OCR pages crop each cell, rotate tall crops, and run PaddleOCR, retrying on a cleaned-up crop when confidence is below 0.82. If nothing works, a geometric check tries to recognize a lone dash or the digit 1, which are common in quantity columns and hard for OCR.

We kept the POC's thresholds and parameters exactly as defaults, so a fresh install behaves like the POC.

## What we changed

| POC | OCR module |
|---|---|
| Every OCR call in the process waits on one shared lock | A pool of OCR predictors, so several cells can be recognized at once |
| Thresholds hard-coded in the source | All settings in `ExtractionConfig` |
| Writes folders under `/app` when imported | No file writes unless debug mode is turned on |
| Passes state between steps through pickle files | Returns a JSON result directly |
| Replaces commas in cell text with semicolons | Keeps text exactly as recognized |
| Drops pages whose header it cannot understand | Returns every page and candidate, each with a status |
| Bounding boxes in pixels only | Boxes in both pixels and PDF points |
| Calls a local LLM for headers and product rows | No LLM |

Two of these are worth explaining. First, the POC picked the winning layout hypothesis using schema inference, meaning it chose the layout whose header looked most like a BOM. Since schema work now belongs to the anchor module, our module returns every viable hypothesis ranked by a layout score alone, marks the top one as primary, and lets the downstream module make the final choice. Second, we added bounding boxes in PDF points. Pixel coordinates only make sense at one render resolution, while points are fixed to the page itself, so later modules can highlight a value on the original drawing no matter how it was rendered.

## What we deliberately left behind

We did not copy the POC's unused legacy functions, its broken `main()` entry point, its header cache (which made output depend on earlier runs), or any secrets from its environment files. One small piece of schema code did come along: the hybrid route needs to know whether a row "looks like a header," so a short keyword list lives in `header_hints.py`, used only for that decision.

## Swappable OCR engine

The engine is an interface: anything with a `recognize(image)` method returning text and scores can be plugged in. PaddleOCR is the default, and a `none` engine supports native-text-only use. Amazon Textract, which the sponsor suggested, could be added as one new class.

## Current status

The library, CLI, HTTP API, Lambda handler and SAM template are written, and the tests run on synthetic PDFs with a fake OCR engine. A parity test runs the POC's layout, routing and native-text functions next to ours and checks the results are identical.
