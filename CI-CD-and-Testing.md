## What we test

Continuous integration (CI) checks whether a code change preserves expected behavior. Continuous delivery (CD) prepares a tested image for release. Deployment puts that image into service and verifies that it works in its new environment.

For the optical character recognition (OCR) module, the key check is whether the right text comes back in the right cell. Semantic Anchor interprets column headings, and the original application handles tooling changeover decisions.

During the initial EC2 deployment, `/health` returned `{"status":"ok"}` while PaddleOCR still lacked permission to create its cache directory. A release check therefore needs to send a scanned PDF through the service and inspect the result.

## Checks we have run

We tested the project code, the packaged OCR service and the deployed application at different stages. Each check answers a separate question. Can the code run, can the models load, and can the service recover the right text in the right place? Automating the full sequence from pull request to deployment remains future work.

| Check | Where it ran | What it verified |
| --- | --- | --- |
| Early project CI | GitHub Actions | Python syntax, lint and synthetic unit checks passed. Coverage of the standalone OCR module in that run is unconfirmed. |
| Initial deployment check | Amazon EC2 | The API responded and the models loaded after the cache permissions were fixed. That session ended before PDF extraction was tested. |
| Automated OCR smoke test | Docker with external networking disabled | The test checked all six model files and their paths. PaddleOCR read a scanned bill of materials (BOM) and returned the correct text, row and column for all nine cells. |
| Separate extraction check | AWS | The service returned HTTP 200 for a synthetic scan and recognized 12 of 12 expected text values. |

**Automated coverage.** The OCR module has one committed container smoke test. The location of the fake-engine suite and whether it runs in CI remain unconfirmed. The full OCR unit suite and a comparison with the original proof of concept (POC) remain outstanding. The original application's tests cover BOM interpretation and validation separately.

**Interpreting the results.** The Docker check verified text and grid positions. The AWS check confirmed all twelve text values, but their positions remain unverified. Keep the two results separate. Both tests used synthetic scans, so accuracy on real TE Connectivity drawings remains unmeasured.

## Repeating the nine-cell check

Use this procedure to check a local build or an image just deployed to EC2. It is a manual way to inspect the result even when the automated test is unavailable. Start the OCR container and confirm that its API responds on port 8000. For EC2, run the request on the host through Session Manager. The address below refers to the machine where the command runs.

Use the original nine-cell test PDF if available. To make a comparable sample, create a three-column table containing the nine strings below, draw a solid border around every cell, export the page as an image, then put that image alone on a single PDF page. Save it as `nine-cell.pdf`. Verify that the PDF viewer cannot select the text. A selectable text layer could let the test bypass the recognition models. Record whether you used the original sample or a new rendering.

```bash
curl --fail --show-error --silent -F "file=@nine-cell.pdf" -F "pages=0" \
  http://127.0.0.1:8000/v1/extract -o nine-cell-result.json
```

If the request fails, stop and check the service logs before reading the file. A previous run may have left an older response in the same directory. After a successful request, save the following example as `check_cells.py` next to the response and run `python check_cells.py`. The script checks the page, extraction route and cell coordinates in the primary layout.

```python
import json
from pathlib import Path

rows = [
    ["PART NUMBER", "DESCRIPTION", "QUANTITY"],
    ["AX100", "STEEL BRACKET", "10"],
    ["BX200", "HEX BOLT", "20"],
]
expected = {(r, c): text for r, row in enumerate(rows)
            for c, text in enumerate(row)}
data = json.loads(Path("nine-cell-result.json").read_text(encoding="utf-8"))
if data["status"] not in ("ok", "partial") or len(data["pages"]) != 1:
    raise SystemExit("Expected a usable result for exactly one page.")
page = data["pages"][0]
if page["page_index"] != 0 or page["route"] != "ocr":
    raise SystemExit("Expected page zero to use image OCR.")
matches = [item for item in page["candidates"]
           if item["candidate_id"] == page["primary_candidate"]]
if len(matches) != 1 or page["primary_candidate"] is None:
    raise SystemExit("Expected one matching primary candidate.")
cells = matches[0]["cells"]
actual = {(cell["row"], cell["column"]): cell["text"] for cell in cells}
if len(cells) != len(actual):
    raise SystemExit("Duplicate cell coordinates.")
if actual != expected:
    for pos in sorted(set(actual) | set(expected)):
        if actual.get(pos) != expected.get(pos):
            print(pos, "expected", repr(expected.get(pos)),
                  "got", repr(actual.get(pos)))
    raise SystemExit("Cell mismatch.")
if data["status"] == "partial":
    raise SystemExit("Cells match. Review the partial result before release.")
print("All nine cells match in the primary layout.")
```

Use the reported row and column to locate each mismatch. If the mismatches show that the two quantities traded places, inspect the row coordinates and cell crops before changing recognition settings. If a crop clearly shows the correct quantity but the text differs, investigate recognition. If all cells match, still inspect any candidate errors and low-confidence flags. A single good layout can hide a defect in another strategy. Use this diagnostic only with the synthetic sample because it prints mismatched values.

## API contract tests to add

A contract test checks what a caller can rely on receiving from each FastAPI route. Run these checks against a known build with fixed test inputs.

| Route | Purpose | What the test should verify |
| --- | --- | --- |
| `GET /health` | Check that the API process can answer a request. | Send a request without a file. Expect HTTP 200 and a JSON body with `status` equal to `ok`. Check model loading separately with a scanned extraction. |
| `GET /v1/info` | Let a client identify the service version before submitting a PDF. | Request the metadata without a file. Expect HTTP 200, check the required fields and their types, and compare the advertised version with the expected version of the build under test. Fail if the version is missing or different. |
| `POST /v1/extract` | Read a PDF using the requested pages and allowed configuration settings. | Upload a known two-page PDF with `pages=0`. Expect HTTP 200 and exactly one page with `page_index: 0`. Repeat with `pages=1` and verify the second page's distinct text. |

**Extraction results.** Compare `schema_version` and the page route with the expected values. Check that `primary_candidate` matches a returned `candidate_id`. For each expected cell, verify text, row, column, bounding boxes and confidence fields. Repeat with a permitted configuration override and verify its effect on the output.

**Invalid requests.** Try a non-PDF file, an oversized upload, malformed configuration JSON, an invalid page selection and a prohibited engine override, one at a time. For each case, check the client error status specified by the API and a message identifying the invalid input. Fail the test if the server crashes or reports a successful extraction.

**Failures during extraction.** Force all layout candidates on one page of a two-page test PDF to fail. Expect a `partial` result, a structured error identifying the failed page and intact cells for the other page. If every page fails, expect `failed`. Check the JSON status even when the HTTP request succeeds.

## Synthetic integration tests

Reuse the nine-cell BOM for each comparison. Its first data row contains `AX100`, `STEEL BRACKET` and `10`. A test that only searches the response for those strings would miss a quantity assigned to the wrong part. Compare the text and position of every cell in the selected layout.

### What happens when grid lines fade or disappear?

The extractor looks for rectangles, horizontal and vertical lines, and gaps between characters. These strategies produce competing table layouts. When borders disappear, the module can still try to group aligned text into columns using whitespace. The module ranks layouts and marks the best usable one as primary. During the nine-cell smoke test, one strategy failed. The module recorded the error and recovered the table with the other two strategies.

For the proposed test, make three copies of the same table with solid, faint and absent borders. Keep the text and spacing fixed. Check all nine cells in each copy, including `STEEL BRACKET` at zero-based row 1, column 1. A missing or misplaced cell fails the check. If no layout survives, record the page status and any structured errors. Recovery rates and exact error messages for faint or missing borders remain unverified.

| Additional case | Expected result |
| --- | --- |
| Multiple pages | A full request preserves page indices and each page's unique text. A page selection returns only the requested content. |
| Selectable text and an embedded image | On a hybrid page, check that the module tries native text first. With a deliberately weak text layer, verify that it switches to OCR and recovers the expected cells. |
| Valid blank page | The extractor returns no text for the blank page. Inspect the page status and any errors separately from the cell count. |
| Corrupt PDF | The caller gets an error identifying the failure. The service remains available for the next valid request. |

## Other coverage to add

**Unit tests.** Use generated geometry and a fake recognizer with fixed outputs. Test configuration validation, zero-based page selection, routing (`native`, `hybrid`, `ocr`), layout ranking, pixel-to-point conversion, confidence flags and error handling. These checks can run without private drawings or model files.

**Handoff to Semantic Anchor.** Send the nine-cell BOM's OCR result to `POST /v1/anchor` on Semantic Anchor. Verify that it selects a candidate from the correct page, identifies header row 0 and maps `PART_NO`, `DESCRIPTION` and `QTY` to columns 0, 1 and 2. This exercises the shared versioned JSON format across both services.

**Real drawings and POC comparison.** In an approved environment, run both extractors on the same labeled BOMs, including skewed scans, faint print and merged cells. Measure table detection recall, correct cell boundaries, exact text matches, character error rate, false blanks and time per page. Separate native-text and scanned results. Agree on acceptance thresholds with the sponsor before using these measurements to approve releases. Keep drawings and expected outputs containing TE data outside the repository.

## Comparing two releases

Before changing the extractor, save a baseline for each permitted test document. Run the candidate image on the same inputs, with the same model files, hardware and settings except for the change under review. Time the first request separately from later ones so the time needed to load the models does not obscure a difference in page processing. Report the number of pages in each group alongside the timings.

For each expected table, match cells by page, row and column. Count an exact match only when the expected string appears at the correct position. Divide that count by the number of expected cells, including cells the extractor missed. Record extra cells and duplicate positions separately. For example, swapping the quantities in the synthetic table would leave all nine strings present but only seven in the correct positions. The exact cell score in that hypothetical case would be seven out of nine.

Repeat the comparison when a change affects rendering, layout detection, model files or the JSON contract. If a previously correct part number moves, disappears or changes, hold the proposed release until we can explain the difference. Keep the failing synthetic case as a regression test. For a restricted drawing, retain its approved reference in the controlled environment and use a fabricated example in the repository.

## Next steps for automatic CI/CD

1. **Connect the OCR tests to pull requests.** Locate any existing fake-engine tests, document their branch and path, and commit the missing unit, API and synthetic cases. Configure GitHub Actions to run the model-free cases on Python 3.12 with syntax and lint checks on each pull request. Require a nonzero test count and verify that an intentionally wrong expected cell fails the check before making it mandatory.
2. **Run the container smoke test in a protected job.** Build the Linux AMD64 image using approved models, verify their SHA-256 hashes and run the nine-cell scan with external networking disabled. Rebuild from scratch to check the cache permissions fix. Pin dependencies for repeatable builds. Measure startup time and peak memory, repeat requests and check for errors during shutdown after the models have run. Keep model access and AWS credentials out of untrusted pull requests.
3. **Release the tested image.** After review and a passing integration run, publish the same image to an approved private Amazon ECR repository. Record the image digest and keep the previous working digest. Deploy by digest, check `/health` and repeat the scanned extraction. If either check fails, stop the rollout and restore the previous image.

Before exposing the API beyond the test environment, confirm account ownership, IAM permissions, network access, authentication, TLS, upload limits and logging rules with the sponsor.

For each run, record the date, commit, test count, outcomes, hardware, configuration, model versions and image digest when applicable. Link each regression to its expected result, observed result and fix. Keep credentials, private documents and extracted sponsor text out of CI logs and artifacts.

## Running local checks

Once the module dependencies and pytest are installed, run these commands from `ocr_module`.

```bash
python -m compileall -q src
python -m pytest -q
```

The first command checks Python syntax. The second runs the tests pytest discovers in that checkout. Check the test names and count before reporting coverage. Treat zero collected tests as a failed check. Run the Docker smoke test separately with the built image and authorized model files.
