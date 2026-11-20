
# Description of Design

## What we are building

TE Connectivity's proof of concept, the Smart Tooling Changeover Assistant (STCA), reads a bill of materials (BOM) from a mold drawing and helps a technician prepare for a tooling changeover. It works, but it was built as one large application: a Flask web server, a SQLite database, a local language model, and extraction code that all depend on each other. If one step fails, the whole run stops.

Our sponsor asked us to break the most important parts into standalone modules. Each module is an API-callable function with defined inputs, outputs and configuration, independent of other modules and of any single app. Over time these become a library of "community functions" that future TE applications plug into. If a better OCR engine appears, TE replaces one module instead of rebuilding the tool.

## The service map

The sponsor described the target system as four services in a row:

**Ingest → Extract → Classify → Compare**

This semester we focused on **Extract**, which takes a PDF and returns every table cell it can find, with its text, position and confidence. We also started the next step, which we call the **semantic anchor** module. It takes the Extract output and works out what the table means: which column holds the part number, which holds the quantity, and which rows are real components.

The two modules never import each other. The only thing they share is a versioned JSON format: the Extract module writes JSON with a `schema_version` field, and the anchor module reads it. This is the most important design decision in the project. Because the contract is a data format rather than shared code, either module can be rewritten, moved or replaced, and the other keeps working as long as the JSON stays the same.

## Layers inside each module

Each module is built in three layers:

1. **Core library.** Plain Python with no web framework. For the Extract module, this is the `Extractor` class: it takes a PDF and optional page list and returns a dictionary. All the real logic, and all the tests, live here.
2. **Thin wrappers.** An AWS Lambda handler, which is the production entry point, and a command-line interface (`python -m ocr_extract file.pdf`) for local runs. A small FastAPI server is also included, but only for local testing without AWS. Each wrapper is under about 110 lines and only translates between its input format and the library call.
3. **Deployment.** A Docker image and an AWS SAM template that create an S3 bucket and a Lambda function. When a PDF is uploaded to the `incoming/` folder of the bucket, the Lambda runs the extraction and writes the JSON result to `results/`. We plan to put Amazon API Gateway in front of this as the public API. OCR on a scanned document can take longer than API Gateway will wait, so the API will be asynchronous: one request returns a job id and an upload link, and a second fetches the result when ready.

The sponsor has not yet decided how modules will be hosted, so keeping the logic in a library lets that choice change without touching the extraction code. Moving to ECS containers instead of Lambda would only need a new wrapper.

## Configuration instead of hard-coded values

The POC had dozens of numbers written into the code, such as OCR thresholds, render resolutions and OpenCV parameters. We moved all of them into a typed configuration object, `ExtractionConfig`, with the POC's values as defaults. Settings can be overridden per call or through an environment variable, and unknown fields or wrong types are rejected, so a typo cannot silently change behavior.

## Failing safely

Each page and layout candidate is processed inside its own error boundary. A failure is recorded as a structured error and processing continues with the next page. The result has a `status` of `ok`, `partial` or `failed`, and cells that could not be read confidently are flagged `low_confidence: true` rather than silently accepted, because the sponsor needs output they can trust.

## What stays out of the Extract module

The POC mixed reading text with interpreting it: the function that recognized a cell also classified its row, sometimes calling a local LLM. We removed all of that. The Extract module does not import the LLM, the database or the schema code. Interpretation lives in the semantic anchor module, separating "what does the page say" from "what does it mean."

