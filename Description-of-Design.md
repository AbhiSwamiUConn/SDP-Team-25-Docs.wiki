### What we are building

TE Connectivity's proof of concept (POC), the Smart Tooling Changeover Assistant (STCA), reads a bill of materials (BOM) from a mold drawing and helps a technician prepare for a tooling changeover. It works, but it was built as one large application: a Flask web server, a SQLite database, a local language model and extraction code that all depend on each other. This makes it hard to change, test or reuse one part without affecting the rest.

Our sponsor asked us to break the most important parts into standalone modules. Each module is an API-callable function with defined inputs, outputs and configuration, independent of other modules and of any single app. Over time these become a library of "community functions" that future TE applications plug into. If a better OCR engine appears, TE replaces one module instead of rebuilding the tool.

### The service map

The sponsor described the target system as four services in a row. This semester we built the OCR module, which covers Extract, and the semantic anchor module, which begins Classify.

```mermaid
flowchart LR
    PDF["PDF drawing"] --> I["Ingest (future)"]
    I --> E["Extract: OCR module (built)"]
    E -->|"versioned JSON"| C["Classify: semantic anchor module (started)"]
    C --> P["Compare (future)"]
```

- **OCR module (`ocr_extract`).** Takes a PDF and returns every table cell it can find, with its text, position and confidence. See the OCR Module page.
- **Semantic anchor module (`semantic_anchor`).** Takes the OCR module's output, finds the header row, and works out what each column means, such as which one holds the part number and which holds the quantity. It also chooses the best table layout for each page. See the Semantic Anchor Module page.

Ingest, Compare and the rest of Classify, such as deciding which rows are real components, are future work.

### How the modules connect

The two modules never import each other. The only thing they share is a JSON format: the OCR module writes it and the semantic anchor module reads it. This is the most important design decision in the project. Because the contract is a data format rather than shared code, either module can be rewritten, moved or replaced, and the other keeps working as long as the JSON stays the same. Both outputs carry a `schema_version` field so that a change in format can be identified.

This is a shortened example of what the OCR module writes, showing one cell:

```json
{
  "module": "ocr_extract",
  "schema_version": "1.0",
  "status": "ok",
  "pages": [{
    "page_index": 0,
    "route": "ocr",
    "primary_candidate": "p0-k0",
    "candidates": [{
      "candidate_id": "p0-k0",
      "layout_score": 0.7637,
      "cells": [{
        "cell_id": "p0-r0-c0",
        "row": 0,
        "column": 0,
        "text": "PART NUMBER",
        "confidence": 0.9611,
        "low_confidence": false,
        "bbox_pt": [29.88, 39.76, 149.76, 89.59]
      }]
    }]
  }]
}
```

From the full version of that file, the semantic anchor module reports which column holds each role. This is also shortened:

```json
{
  "module": "semantic_anchor",
  "schema_version": "1.0",
  "status": "ok",
  "pages": [{
    "page_index": 0,
    "selected_candidate": "p0-k0",
    "candidates": [{
      "candidate_id": "p0-k0",
      "anchor": {
        "header_row": 0,
        "roles": {
          "PART_NO": {"title": "PART NUMBER", "column": 0},
          "DESCRIPTION": {"title": "DESCRIPTION", "column": 1},
          "QTY": {"title": "QUANTITY", "column": 2}
        },
        "unmapped_titles": []
      }
    }]
  }]
}
```

### Layers inside each module

Both modules separate the logic from the way it is called:

```mermaid
flowchart TB
    subgraph D["3. Deployment"]
        K["Docker container on Amazon EC2"]
    end
    subgraph W["2. Thin wrappers"]
        A["FastAPI server"]
        L["Command line"]
    end
    subgraph R["1. Core library"]
        X["Extractor or Anchorer class"]
    end
    K --> A
    A --> X
    L --> X
```

1. **Core library.** Plain Python with no web framework. The OCR module provides an `Extractor` class and the semantic anchor module provides an `Anchorer` class. Each takes its input and returns a dictionary. All the real logic lives here.
2. **Thin wrappers.** Each module has a command-line interface for local runs and a FastAPI server for HTTP requests. The wrappers only translate between their input format and the library call.
3. **Deployment.** Each module has its own Docker image that runs its FastAPI server, and both are deployed on Amazon EC2. The OCR image also includes the PaddleOCR models, so it does not need to download them when it runs.

### Where the modules run

**Both modules are deployed on Amazon EC2, each running its FastAPI server in a Docker container.** The OCR module was deployed in these steps:

```mermaid
flowchart LR
    D["Docker image"] --> R["Amazon ECR (private repository)"]
    R --> E["Amazon EC2 (FastAPI OCR service)"]
    S["Session Manager"] -->|"secure access"| E
```

1. **Docker image.** Built for Linux AMD64 with the PaddleOCR models included.
2. **Amazon ECR.** The image is stored in a private repository.
3. **Amazon EC2.** An Amazon Linux 2023 server runs the image as a FastAPI service.
4. **Session Manager.** We connect to the server through AWS Session Manager, so no inbound API ports are open to the internet.

The sponsor has not made a final hosting decision, so this may change. AWS Lambda is an alternative that we have not built. Because the logic lives in a library, moving to Lambda would need a new wrapper but no change to the extraction or anchoring code.

The OCR service is not publicly reachable yet. The next step is to put Amazon API Gateway in front of the modules as the public API. By default, API Gateway waits only about 30 seconds, and in our smoke test a single scanned page took about 45 seconds. The extraction API would therefore be asynchronous: one request returns a job id and an upload link, and a second fetches the result when it is ready.

### Configuration instead of hard-coded values

The POC had dozens of values written into the code, such as OCR thresholds, render resolutions, OpenCV parameters and lists of known column titles. We moved them into typed configuration objects, `ExtractionConfig` and `AnchorConfig`, with the POC's values as defaults. Settings can be overridden in code, per request, or through a configuration file. Unknown fields and wrong types are rejected, so a typo cannot silently change behavior.

### Failing safely

The sponsor needs output they can trust, so both modules report problems instead of hiding them:

- **OCR module.** Each page and layout candidate is processed inside its own error boundary. A failure is recorded as a structured error and processing continues. The result has a status of `ok`, `partial` or `failed`, and cells that could not be read confidently are flagged `low_confidence: true`.
- **Semantic anchor module.** The result has a status of `ok`, `partial` or `unresolved`. Column titles it does not recognize are returned in an `unmapped_titles` list so a person can review them.

### Separating reading from interpreting

The POC mixed reading text with interpreting it: the function that recognized a cell also classified its row, sometimes calling a local LLM. We split these jobs. The OCR module does not use an LLM, a database or the POC's schema code, and only answers "what does the page say?" The semantic anchor module answers "what does it mean?" It uses fixed rules by default, with a local LLM available only as an optional fallback that is turned off unless requested.