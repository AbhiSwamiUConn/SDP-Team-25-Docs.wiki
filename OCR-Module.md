**OCR Module (What We Took From the POC)**

The OCR module, packaged as `ocr_extract`, is our rebuild of the STCA POC's extraction code. The POC was built around real TE drawings, so starting from scratch would have risked losing accuracy. Instead, we copied the parts that worked, rewrote the parts that caused problems, and dropped the parts that belonged to other modules. The POC itself stays in the repository as a reference.

### The pipeline we kept

For each page, the module runs the same five steps the POC did:

```mermaid
flowchart LR
    S1["1. Route the page"] --> S2["2. Render to an image"]
    S2 --> S3["3. Find table layouts"]
    S3 --> S4["4. Build a cell graph"]
    S4 --> S5["5. Recognize text"]
    S5 --> J["JSON result"]
```

1. **Route the page.** The module checks how much selectable text the page contains and whether it includes images. Pages with enough real text take the native route and read text straight from the PDF. Pages with little or no real text, such as scans, take the OCR route. Pages that have images and only a small amount of text take the hybrid route, which tries native text first and switches to OCR if the result looks weak.
2. **Render the page** to an image at a resolution that depends on the route: 200 DPI for native, 300 for hybrid and 400 for OCR.
3. **Find table layouts.** Drawings are inconsistent, so the module tries three strategies and keeps the results as competing "hypotheses": bordered contours (finding drawn rectangles with OpenCV), line morphology (finding horizontal and vertical lines), and borderless whitespace (grouping characters by spacing).
4. **Build a cell graph.** Each hypothesis becomes a grid of cells with stable ids like `p0-r3-c2` (page, row, column).
5. **Recognize text.** Native pages assign PDF text spans to cells by their center point. OCR pages crop each cell, rotate tall crops, and run PaddleOCR, retrying on a cleaned-up crop when confidence is below 0.82. If neither attempt finds usable text, a geometric check tries to recognize a lone dash or the digit 1, which are common in quantity columns and hard for OCR.

**Where the numbers came from.** The DPI values, the 0.82 confidence limit and the other thresholds were copied from the POC. We have not tuned or tested them separately. We kept them so that our module could be compared with the POC, and each one can be changed in the configuration.

### Example

Our smoke test uses a small scanned BOM made for testing. The page is an image with no selectable text:

| PART NUMBER | DESCRIPTION | QUANTITY |
|---|---|---|
| AX100 | STEEL BRACKET | 10 |
| BX200 | HEX BOLT | 20 |

The module took the OCR route and returned all nine cells with the correct text and position, with an average confidence of 0.99. This is the result for the "STEEL BRACKET" cell, with some fields left out:

```json
{
  "cell_id": "p0-r1-c1",
  "row": 1,
  "column": 1,
  "text": "STEEL BRACKET",
  "confidence": 0.9878,
  "method": "paddle_raw",
  "low_confidence": false,
  "bbox_px": [832, 498, 833, 278],
  "bbox_pt": [149.76, 89.59, 299.7, 139.6]
}
```

The same run also showed the error handling at work. One of the three layout strategies failed on this page. The module recorded the error and still returned a correct result from the other two.

### What we changed

| POC | OCR module |
|---|---|
| Every OCR call in the process waits on one shared lock | A configurable pool of OCR predictors, so separate requests can run OCR at the same time |
| Thresholds hard-coded in the source | All settings in `ExtractionConfig` |
| Writes image files under `/app` while it runs | No file writes unless debug mode is turned on |
| Passes state between steps through pickle files | Returns a JSON result directly |
| Replaces commas in cell text with semicolons | Keeps commas as recognized |
| Drops pages whose header it cannot understand | Returns every page and candidate, each with a status |
| Bounding boxes in pixels only | Boxes in both pixels and PDF points |
| Calls a local LLM for headers and product rows | No LLM |

Two of these are worth explaining. First, the POC picked the winning layout hypothesis using schema inference, meaning it chose the layout whose header looked most like a BOM. That work now belongs to the semantic anchor module. The OCR module returns every hypothesis ranked by a layout score alone, marks the top usable one as primary, and leaves the final choice to the next module. Second, we added bounding boxes in PDF points. Pixel coordinates only make sense at one render resolution, while points are fixed to the page itself, so later modules can highlight a value on the original drawing no matter how it was rendered.

### What we deliberately left behind

We did not copy the POC's unused legacy functions, its `main()` entry point, its header cache (which made output depend on earlier runs), or any secrets from its environment files. One small piece of schema code did come along: the hybrid route needs to know whether a row "looks like a header," so a short keyword list lives in `header_hints.py`, used only for that decision.

### Swappable OCR engine

The engine is an interface: anything with a `recognize(image)` method returning text and scores can be plugged in. PaddleOCR is the default, and a `none` engine supports native-text-only use. Amazon Textract, which the sponsor suggested, could be added as one new class and a small change to the engine selector.

### Current status

The library, command-line interface, HTTP API and Docker image are written, and the module is deployed on Amazon EC2.

**Testing on AWS.** We checked the deployed module with a synthetic scanned PDF:

| Deployment check | Result |
|---|---|
| Docker container health | Healthy |
| PaddleOCR model initialization | Passed |
| Synthetic scanned PDF request | HTTP 200 |
| Expected text values recognized | 12 of 12 |

**Testing in the repository.** The repository contains one automated smoke test. It starts the Docker container without network access, sends it the nine-cell scanned BOM shown above, and checks that every cell comes back correctly. This is a separate test from the AWS check. A full unit test suite and a parity test against the POC have not been committed yet.

Both tests used synthetic documents. Accuracy on real TE drawings has not been measured, which is the most important next step. The next deployment step is to put Amazon API Gateway in front of the module and make extraction asynchronous.