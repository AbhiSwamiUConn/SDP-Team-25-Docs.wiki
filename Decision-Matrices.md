## How to read the matrices

The sponsor's team at TE Connectivity built the original Smart Tooling Changeover Assistant. Team 25 is porting its functions into reusable modules so other applications across the company can use them. For example, a developer can call the optical character recognition (OCR) module to read a bill of materials (BOM) without installing the full assistant.

Team 25 is responsible for choosing the technologies that support company-wide reuse. **The weights and ratings are proposed estimates.** They give the most influence to the requirements that matter most for each decision, such as preserving cell positions or running the same image on different hosts.

The comparisons cover the design of the two modules, the tools that run them and the proposed path for remote uploads. The headings distinguish deployed components from proposals. The scores express design priorities. Performance, accuracy and operating costs require separate measurements.

- **Weight** tells you how much a criterion matters. Divide 100 points among the criteria in increments of five. The main project need gets 40 or 45 points, the next priority gets 30 or 35, and the remaining consideration gets 20 or 25.
- **Rating** tells you how well an option meets that criterion. A **5** means it meets the need directly, **4** means minor limitations, **3** means a workable trade-off, **2** means substantial extra work and **1** means the option misses the need as described. Higher ratings always mean a better fit.
- **Total** is the sum of each weight multiplied by its rating. The highest possible total is **500**. Compare options within the same table, since each decision has different priorities.

### Find a decision

| Question | Matrices |
| --- | --- |
| What can a calling application reuse? | [Packaging and Python](#1-separate-ocr-package--implemented), [HTTP interface](#2-fastapi-service-interface--implemented-locally-and-on-ec2), [Docker](#3-standalone-docker-image--implemented) |
| How do the modules read and interpret a drawing? | [Recognition, PDF processing and header mapping](#4-ocr-tools--existing-stack-retained), [JSON contract](#8-versioned-json--implemented) |
| How do we run and maintain the service? | [Hosting, registry and access](#5-aws-hosting--proof-of-concept-deployed), [automated checks](#6-github-actions--basic-ci-tested-ocr-releases-planned), [documentation](#7-github-wiki--in-use) |
| What would change for longer cloud jobs? | [Compute](#9-amazon-ec2-and-aws-lambda--ec2-used-for-the-proof-of-concept), [uploads](#10-amazon-s3-for-pdf-uploads--proposed), [job requests](#11-amazon-api-gateway--proposed-asynchronous-api), [serverless templates](#12-aws-sam--option-for-a-lambda-deployment) |

## 1. Separate OCR package · Implemented

| Criterion (estimated weight) | Separate package | Keep inside application | Wrap entire application |
| --- | ---: | ---: | ---: |
| Reuse across applications (45) | 5 | 2 | 3 |
| Runs without the original app (35) | 5 | 1 | 1 |
| Ease of preserving existing behavior (20) | 3 | 5 | 4 |
| **Estimated total / 500** | **460** | **225** | **250** |

**Worked example.** Reuse gets 45 points because the sponsor wants several applications to call OCR. Independence gets 35 because those callers should be able to run it without the original user interface or database. Ease of preserving behavior gets 20 because regression tests can check for changes after the port.

The separate `ocr_extract` package scores **45 × 5 + 35 × 5 + 20 × 3 = 460**. It earns a 5 for both reuse and independence. Preserving behavior earns a 3 because extraction code has to move and its outputs need to be checked. Lowering that 3 to a 2 would cost 20 points, leaving the package in first place at 440.

Keeping OCR in place requires the fewest changes to existing behavior. A wrapper gives other callers access while still requiring the whole application to run.

### 1a. Python 3.12 for the OCR service · In use

| Criterion (estimated weight) | Python | Java | Node.js |
| --- | ---: | ---: | ---: |
| Reuse of the original Python functions (45) | 5 | 2 | 2 |
| Running the OCR libraries in the same process (35) | 5 | 2 | 2 |
| Serving HTTP requests (20) | 5 | 5 | 5 |
| **Estimated total / 500** | **500** | **260** | **260** |

The existing extraction functions and model interfaces are written in Python. A Java or Node.js service could expose the same HTTP routes, but it would need a bridge to the current code or a second implementation. Keeping Python lets the team change how the extractor is called while comparing the same underlying operations. The Docker image uses Python 3.12, which gives developers a specific version to reproduce locally.

## 2. FastAPI service interface · Implemented locally and on EC2

| Criterion (estimated weight) | FastAPI HTTP | Python-only library | Command-line only |
| --- | ---: | ---: | ---: |
| Remote interoperability (40) | 5 | 2 | 2 |
| Testable interface contract (35) | 5 | 4 | 2 |
| Initial simplicity (25) | 3 | 5 | 4 |
| **Estimated total / 500** | **450** | **345** | **250** |

Remote access and a predictable response matter more than setup time for applications written in different languages. A direct Python call is simplest to set up. Both local options need an extra layer to serve remote callers, and testing the command line also requires running a process and checking its output.

The FastAPI application runs under Uvicorn. FastAPI defines the routes and checks incoming parameters, while Uvicorn accepts the HTTP connections. The service handles `GET /health`, `GET /v1/info` and `POST /v1/extract` locally and in Docker on Amazon EC2. During the initial deployment, only the EC2 host could reach the API. Matrix 11 covers the proposed external entry point.

## 3. Standalone Docker image · Implemented

| Criterion (estimated weight) | OCR-only image | OCR virtual environment | Full application image |
| --- | ---: | ---: | ---: |
| Portability across hosts (40) | 5 | 2 | 3 |
| Repeatable dependencies (35) | 4 | 2 | 4 |
| Isolation from unrelated application code (25) | 5 | 5 | 1 |
| **Estimated total / 500** | **465** | **275** | **285** |

The original application already used Docker. The decision here is how to move OCR from a developer's machine to EC2. An OCR-only virtual environment keeps the application code separate, but each host still needs system libraries such as Poppler. Both images can package those libraries, although some dependency versions still need pinning. Only the OCR image does so without carrying the whole application.

The OCR image targets Linux AMD64. The Python 3.12 service runs under a non-root account and listens on port 8000. The build checks all six authorized model files against their expected hashes. Git LFS retrieves the original project's large files. The OCR build also needs an authorized model bundle. Before building the image, check that the build context includes the actual model files.

## 4. OCR tools · Existing stack retained

| Criterion (estimated weight) | PaddleOCR | Tesseract | Hosted OCR API |
| --- | ---: | ---: | ---: |
| Reuse of existing recognition code and models (45) | 5 | 2 | 2 |
| Ease of packaging and maintaining models (30) | 3 | 4 | 5 |
| Control over where drawings are processed (25) | 5 | 5 | 2 |
| **Estimated total / 500** | **440** | **335** | **290** |

Keeping the recognition engine stable makes it easier to isolate changes caused by the port. PyMuPDF reads native text, pdf2image and Poppler render pages, and OpenCV locates cells. PaddleOCR uses the PaddlePaddle runtime to read the cropped images with the existing model bundle.

Tesseract would require a new adapter and language data. A hosted service such as Amazon Textract would manage the models but would require a separate review of where drawings are sent. Recognition accuracy needs a comparison on the same labeled drawings, so it has no rating here.

### 4a. PyMuPDF for native text · In use

| Criterion (estimated weight) | PyMuPDF | pdfplumber | OCR every page |
| --- | ---: | ---: | ---: |
| Preserves text positions (40) | 5 | 5 | 3 |
| Fits existing span handling (35) | 5 | 3 | 2 |
| Avoids recognition on text pages (25) | 5 | 5 | 1 |
| **Estimated total / 500** | **500** | **430** | **215** |

A part number can appear in both the title block and the table. The extractor needs its position to decide which occurrence belongs in a cell. PyMuPDF supplies the positioned text spans the existing code expects. Another parser could provide coordinates but would require checking its character grouping and coordinate conventions. Reading every page as an image also creates a chance to misread a part number that the PDF already stores as text.

### 4b. Rendering with pdf2image and Poppler · In use

| Criterion (estimated weight) | pdf2image and Poppler | PyMuPDF rendering | Fixed-resolution previews |
| --- | ---: | ---: | ---: |
| Matches the original render path (40) | 5 | 3 | 1 |
| Resolution control per page (35) | 5 | 5 | 1 |
| Few installation steps (25) | 3 | 5 | 4 |
| **Estimated total / 500** | **450** | **420** | **175** |

The service uses pdf2image to ask Poppler for a page image at the resolution chosen by the extractor. A different renderer can shift an edge by a few pixels, enough to change a narrow cell crop. Using PyMuPDF for both tasks would simplify installation. Before removing Poppler, compare the same rectangle in PDF points across both renderers and inspect any cells whose text changes.

### 4c. OpenCV for table geometry · In use

| Criterion (estimated weight) | OpenCV with spacing cues | PDF drawing paths only | Fixed grid template |
| --- | ---: | ---: | ---: |
| Works on scanned pages (40) | 5 | 1 | 4 |
| Adapts to layout changes (35) | 4 | 3 | 1 |
| Ease of configuration (25) | 3 | 4 | 5 |
| **Estimated total / 500** | **415** | **245** | **320** |

A scan turns the original drawing into pixels. A method that reads only vector lines loses the grid on that input. A fixed template works when each scan puts the table in the same place, but a new title block can move the entire table. OpenCV can detect line segments and contours at their actual positions. Spacing provides another candidate when the grid is faint. To test this choice, vary the border strength while holding the table contents and spacing constant.

### 4d. Semantic Anchor and optional Ollama fallback · Rules enabled by default

| Criterion (estimated weight) | Vocabulary rules first | Fixed column positions | Local model first |
| --- | ---: | ---: | ---: |
| Traceable column assignments (40) | 5 | 5 | 2 |
| Handles reordered headers (35) | 5 | 1 | 4 |
| Runs without a model service (25) | 5 | 5 | 1 |
| **Estimated total / 500** | **500** | **360** | **245** |

A drawing revision can move a quantity column without changing its title. Matching the title makes that move visible and lets a reviewer trace the decision back to a specific cell. A fixed column number can silently select a different field. The Semantic Anchor module can ask a local model through Ollama about unfamiliar titles. Leaving that step off by default keeps ordinary requests reproducible without an additional service.

## 5. AWS hosting · Proof of concept deployed

| Criterion (estimated weight) | Managed AWS account | On-premises server | Developer laptop |
| --- | ---: | ---: | ---: |
| Shared administrative control (40) | 5 | 4 | 1 |
| Availability when a developer goes offline (35) | 5 | 5 | 1 |
| Ease of initial setup (25) | 3 | 2 | 5 |
| **Estimated total / 500** | **450** | **385** | **200** |

Company-wide reuse depends on access that survives a team handoff. A laptop is quick to set up but ties availability to one person. An internal server could stay online and support shared access. Its setup rating assumes the team would need to arrange a host and permissions, while AWS can reuse the tested deployment steps.

Amazon Elastic Container Registry (ECR) stores the image and Amazon Elastic Compute Cloud (EC2) runs it. The initial deployment used a personal account. The team later redeployed OCR in a UConn-managed account at the sponsor's request.

### 5a. Private Amazon ECR and IAM roles · Used for the EC2 trial

| Criterion (estimated weight) | Private ECR | Private GitHub registry | Manual image transfer |
| --- | ---: | ---: | ---: |
| EC2 access through an instance role (40) | 5 | 2 | 1 |
| Retrieving a specific image again (35) | 5 | 5 | 3 |
| Low setup effort for the trial (25) | 4 | 3 | 5 |
| **Estimated total / 500** | **475** | **330** | **270** |

The team needs to know which image ran when a test failed. Both registries can identify that image by its digest, a fingerprint of the image contents. ECR also works with the Identity and Access Management (IAM) role attached to the EC2 instance. The instance can retrieve an image while a separate identity controls publication. A copied archive would need a separate record of its origin and hash.

### 5b. AWS Systems Manager Session Manager · Used for the EC2 trial

| Criterion (estimated weight) | Session Manager | SSH through a bastion | SSH over a private VPN |
| --- | ---: | ---: | ---: |
| No inbound rule on the OCR host (40) | 5 | 1 | 1 |
| Access through existing AWS identities (35) | 5 | 3 | 3 |
| Few additional services to maintain (25) | 4 | 2 | 3 |
| **Estimated total / 500** | **475** | **195** | **220** |

The test host had no inbound security group rules. Session Manager gives an authorized developer a way to run a check on that host while keeping the OCR endpoint bound to the local interface. Both SSH designs would need a network path to the instance. Operator access answers a different question from how another application will submit a PDF.

## 6. GitHub Actions · Basic CI tested, OCR releases planned

| Criterion (estimated weight) | GitHub Actions | Manual checks | Jenkins |
| --- | ---: | ---: | ---: |
| GitHub pull request integration (40) | 5 | 1 | 3 |
| Automatic enforcement of release checks (35) | 5 | 1 | 5 |
| Low setup and administration effort (25) | 4 | 5 | 2 |
| **Estimated total / 500** | **475** | **200** | **345** |

Reviewers need results tied to the exact commit they are approving. Manual checks require little setup but rely on someone remembering each step. Jenkins can enforce checks with additional integration and server maintenance. GitHub Actions can report directly on the pull request and restrict who can publish an image.

The initial GitHub Actions workflow checked Python syntax, ran the linter and executed synthetic unit tests. The OCR module also has a separate container smoke test. The proposed release workflow would require that test to pass before publishing an image.

### 6a. pytest for repeatable checks · Proposed for OCR regression tests

| Criterion (estimated weight) | pytest | Python unittest | Manual requests |
| --- | ---: | ---: | ---: |
| Reusing fixtures across test cases (45) | 5 | 3 | 2 |
| Named cases for each layout (35) | 5 | 4 | 2 |
| Low initial setup effort (20) | 4 | 5 | 5 |
| **Estimated total / 500** | **480** | **375** | **260** |

A useful failure report identifies the input variation, the expected cell and the value returned. Python's built-in unittest supports automated checks without an extra dependency. The proposed pytest checks can give each border variation its own name and reuse the same assertions. A manual request remains useful for diagnosis, but a developer would have to compare the output again after every change.

## 7. GitHub Wiki · In use

| Criterion (estimated weight) | GitHub Wiki | Repository Markdown only | Separate documentation site |
| --- | ---: | ---: | ---: |
| Navigation between guides (40) | 5 | 3 | 4 |
| Versioned collaboration (35) | 5 | 5 | 3 |
| Ease of handoff (25) | 4 | 4 | 3 |
| **Estimated total / 500** | **475** | **395** | **340** |

New developers need to find setup, design and test instructions quickly. The wiki sidebar connects these pages and Git retains their history. Repository Markdown also provides Git history but needs a maintained index for comparable navigation. The separate-site estimate assumes a site with page history and its own accounts, which adds a permissions step at handoff. Keep the wiki permissions aligned with the sponsor's rules for sharing project material.

## 8. Versioned JSON · Implemented

| Criterion (estimated weight) | Versioned JSON | Flat CSV | Shared Python objects |
| --- | ---: | ---: | ---: |
| Preserves nested layouts (40) | 5 | 2 | 5 |
| Independence from Python code (35) | 5 | 5 | 1 |
| Ease of identifying format changes (25) | 4 | 2 | 3 |
| **Estimated total / 500** | **475** | **305** | **310** |

One page can contain several candidate tables, each with its own cells, coordinates and confidence values. JSON preserves that structure. A flat CSV would need repeated identifiers to reconstruct it, while shared Python classes would tie both modules to the same code. The `schema_version` field identifies the format. Semantic Anchor returns the selected layout's `candidate_id` so a caller can find the corresponding cells in the OCR result.

## 9. Amazon EC2 and AWS Lambda · EC2 used for the proof of concept

| Criterion (estimated weight) | EC2 | Lambda | ECS on Fargate |
| --- | ---: | ---: | ---: |
| Reuse of the tested deployment (40) | 5 | 2 | 4 |
| Runtime access for debugging (35) | 5 | 2 | 3 |
| Low server maintenance (25) | 2 | 5 | 5 |
| **Estimated total / 500** | **425** | **275** | **390** |

EC2 runs the existing FastAPI image and gave the team direct access to diagnose PaddleOCR's cache permissions. That access matters during the port, though the team must maintain the server. Amazon ECS on Fargate could run the container with less host maintenance and fewer options for inspecting the underlying system. Lambda could process an upload as an event, but that path would require validating the handler, model startup, temporary storage and execution time with representative scans.

**When to reconsider.** EC2 leads Fargate by only 35 points. If the next team can diagnose failures from logs alone, move ten points of weight from debugging access to server maintenance. With weights of 40, 25 and 35, EC2 earns 395 and Fargate earns 410. That change would reverse the recommendation. A useful trial would ask a developer to identify a missing model or unwritable cache from the logs of a test container without opening a shell.

## 10. Amazon S3 for PDF uploads · Proposed

| Criterion (estimated weight) | Amazon S3 | EC2 local disk | Shared file system |
| --- | ---: | ---: | ---: |
| Access across workers (40) | 5 | 1 | 5 |
| Direct, time-limited client uploads (35) | 5 | 1 | 1 |
| Ease of initial setup (25) | 3 | 5 | 2 |
| **Estimated total / 500** | **450** | **200** | **285** |

Local disk is simple for one host, but a second worker needs a way to find the same file. A shared file system solves that problem and still needs an upload service. With the proposed S3 flow, a client could use a short-lived presigned link to upload a PDF directly to a private bucket. A worker could then retrieve it by object key. Access and retention rules for TE drawings need sponsor approval.

## 11. Amazon API Gateway · Proposed asynchronous API

| Criterion (estimated weight) | Gateway with jobs | Gateway with a single request | Direct FastAPI request |
| --- | ---: | ---: | ---: |
| Tolerance for long OCR jobs (45) | 5 | 1 | 3 |
| Managed API access controls (30) | 5 | 5 | 2 |
| Ease of implementation (25) | 2 | 4 | 5 |
| **Estimated total / 500** | **425** | **295** | **320** |

One scanned page took about 45 seconds to process during a smoke test. A gateway configured with a 30-second timeout would close the connection before that result was ready. The proposed API would return a job ID and an S3 upload link immediately. The client would fetch the result with that ID once processing finishes. This adds job tracking but lets the first request finish quickly. A direct FastAPI request is simpler, but the client must keep the connection open and the team must configure access controls separately.

## 12. AWS SAM · Option for a Lambda deployment

| Criterion (estimated weight) | AWS SAM | CloudFormation directly | Manual console setup |
| --- | ---: | ---: | ---: |
| Repeatable deployment (40) | 5 | 5 | 2 |
| Concise event definitions in code (35) | 5 | 3 | 1 |
| Ease of first setup (25) | 3 | 2 | 5 |
| **Estimated total / 500** | **450** | **355** | **240** |

This comparison assumes the team chooses Lambda. An AWS Serverless Application Model (SAM) template could describe the function and its event sources in version control. SAM expands those definitions into CloudFormation resources. Writing the resources directly gives fine-grained control but requires more configuration. Console setup is quick for a first trial and harder to reproduce in a second account. The current EC2 deployment uses Docker and ECR.
