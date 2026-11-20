## Scope and scoring

Team 25 is refactoring TE Connectivity's Smart Tooling Changeover Assistant so that its document-processing functions can be used beyond the computer on which the original application ran. The immediate focus is an independent OCR module; enterprise hosting and a complete automated release pipeline are future milestones. The original application still handles broader bill-of-materials (BOM) interpretation and tooling-changeover work.

A **decision matrix** compares options against criteria important to a project. Each criterion below has a weight, and each option receives a judgment rating from **1 (weak fit) to 5 (strong fit)**. Multiply each rating by its weight and add the results; **500 is the maximum score**. These ratings document design trade-offs, not measured speed, recognition accuracy, cost, or a formal sponsor vote. Each matrix identifies the implementation status of the technology so a documented design decision is not mistaken for an already deployed feature.

## 1. OCR as an independent package — implemented

| Criterion (weight) | Separate package | Keep inside application | Wrap entire application |
| --- | ---: | ---: | ---: |
| Reuse across applications (45) | 5 | 2 | 3 |
| Independence from original application (35) | 5 | 1 | 2 |
| Ease of maintaining existing behavior (20) | 4 | 5 | 3 |
| **Total / 500** | **480** | **225** | **265** |

The extracted `ocr_extract` Python package provides a distinct boundary for PDF parsing, page routing, table detection, and cell recognition. A consuming application can request extraction without also importing the original user interface, local database, or changeover logic. Keeping the module separate requires a stable output contract: page numbers, recognized text, cell positions, confidence values, and errors must remain understandable to downstream software. Some BOM-specific header heuristics remain in the hybrid extraction route, so document-domain independence is not yet complete. The existing application has not been replaced in full.

## 2. FastAPI for the service interface — implemented

| Criterion (weight) | FastAPI HTTP | Python-only library | Command-line only |
| --- | ---: | ---: | ---: |
| Remote interoperability (40) | 5 | 2 | 2 |
| Testable interface contract (35) | 5 | 4 | 2 |
| Initial simplicity (25) | 3 | 5 | 4 |
| **Total / 500** | **450** | **345** | **250** |

The module supports three ways to run extraction: a Python interface, a command-line interface, and an HTTP service. FastAPI is the primary option for future company-wide integration because callers do not have to share the same Python process. Implemented routes are `GET /health`, `GET /v1/info`, and `POST /v1/extract`. The upload route accepts PDFs, page selections, and permitted configuration overrides. Invalid input should produce controlled errors, not partial results disguised as success. Authentication, secure network exposure, and rate limits remain deployment concerns; an HTTP endpoint alone does not make a production service.

## 3. Standalone Docker container — implemented

| Criterion (weight) | OCR-only image | Local virtual environment | Complete application image |
| --- | ---: | ---: | ---: |
| Portability (40) | 5 | 2 | 3 |
| Repeatable dependencies (35) | 4 | 2 | 3 |
| Separation from unrelated components (25) | 5 | 2 | 2 |
| **Total / 500** | **465** | **200** | **275** |

The original application already used Docker; this decision concerns **containerizing OCR independently**. The new image targets Linux AMD64 and runs a Python 3.12 service on port 8000 under a non-root account. Its dependencies include Poppler and libraries needed by OpenCV and PaddleOCR. Model-file checksums provide an integrity check during image creation. This makes the service easier to reproduce across machines, but the model bundle must be supplied through an authorized channel because it is not included in the source checkout. A local container build and a responsive health endpoint do not establish scanned-document accuracy or cloud readiness.

## 4. Retain the existing OCR tools — implemented

| Criterion (weight) | PaddleOCR stack | Tesseract replacement | Hosted OCR service |
| --- | ---: | ---: | ---: |
| Compatibility (45) | 5 | 2 | 2 |
| Avoiding major rewrite (30) | 5 | 2 | 1 |
| Control of processing/assets (25) | 4 | 4 | 1 |
| **Total / 500** | **475** | **250** | **145** |

The extraction pipeline combines **PyMuPDF** for native PDF text and geometry, **pdf2image/Poppler** for rendering, **OpenCV** for table geometry, and **PaddleOCR** for text in rendered cells. Preserving those components reduces simultaneous changes while the architecture is being refactored. Pages can follow native-text, hybrid, or OCR processing paths. The scores reflect continuity and control, **not an accuracy comparison** with Tesseract or a hosted service. Such a comparison would require the same approved documents, labeled expected outputs, and consistent evaluation rules. Faint borders, merged cells, and unusual layouts still require testing.

## 5. AWS hosting direction — sponsor-recommended, not deployed

| Criterion (weight) | AWS | Private on-premises host | Developer laptop |
| --- | ---: | ---: | ---: |
| Sponsor direction (40) | 5 | 3 | 1 |
| Shared remote access (35) | 5 | 4 | 1 |
| Potential for governed access (25) | 3 | 4 | 1 |
| **Total / 500** | **450** | **360** | **100** |

AWS is the sponsor-recommended direction for hosting the completed service. The deployment architecture separates **Amazon ECR**, which stores container images, from compute, which runs the OCR service. ECR is not itself a running application. Sponsor approval is still needed for account ownership, identity permissions, network access, region, document handling, and operating cost. The OCR module is not documented as deployed in a sponsor-controlled AWS environment. EC2 remains a possible compute option rather than a finalized infrastructure decision.

## 6. GitHub Actions for CI/CD — workflow design, not implemented

| Criterion (weight) | GitHub Actions | Manual checks | Jenkins |
| --- | ---: | ---: | ---: |
| GitHub integration (40) | 5 | 1 | 3 |
| Review and release gates (35) | 5 | 1 | 5 |
| Low administration burden (25) | 4 | 5 | 2 |
| **Total / 500** | **475** | **200** | **345** |

The CI/CD design uses GitHub Actions for repeatable pull-request checks and a separate, protected release path for approved container images. This describes the project's automation design, **not an active workflow**: the OCR module does not yet contain a committed test suite or module-specific GitHub Actions workflow. Automated checks depend on first establishing tests with defined expected results. Private model assets, deployment credentials, and real BOMs must remain inaccessible to untrusted pull-request jobs. The test and release procedures are detailed in [CI/CD and Testing](CI-CD-and-Testing).

## 7. GitHub Wiki — documentation format used for these pages

| Criterion (weight) | GitHub Wiki | Repository Markdown only | Separate platform |
| --- | ---: | ---: | ---: |
| Navigation (40) | 5 | 3 | 4 |
| Versioned collaboration (35) | 5 | 5 | 3 |
| Ease of handoff (25) | 4 | 4 | 3 |
| **Total / 500** | **475** | **395** | **340** |

These pages form the GitHub Wiki documentation for the project. They separate architectural decisions, evaluation procedures, and lessons learned so future teams can maintain them as the system changes. Sponsor approval of the publication location is still pending confirmation; writing Wiki-formatted pages does not establish that approval. Repository visibility and permission to use AI-assisted tools also require confirmation. The documentation describes controlled assets and processes without publishing proprietary documents, credentials, or model bundles.
