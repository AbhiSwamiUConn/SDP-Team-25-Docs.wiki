## Purpose and implementation status

Continuous integration (CI) checks whether a code change preserves expected behavior. Continuous delivery and deployment (CD) control how a tested version becomes an available service. They should not be conflated. **A healthy container is not proof of correct OCR**: it may answer `/health` while missing tables, merging cells, or returning incorrect text.

The refactored OCR module accepts a PDF and optional page/configuration choices, then returns page-level text, candidate tables, cell geometry, confidence information, timing, and structured errors. It deliberately does not perform the original application's complete BOM interpretation or tooling-changeover calculations. Tests must focus on the module's contract, then check compatibility with any consuming application.

The module currently provides library, CLI, and FastAPI interfaces plus a standalone Docker image. It does **not yet have a committed module test directory or GitHub Actions workflow**. Existing descriptions of planned or separately developed tests should not be confused with a passing test suite for this module. Local infrastructure checks have covered image startup, the health route, model integrity, and model initialization, but **not a measured scanned-PDF recognition benchmark**. A small synthetic native-text PDF and basic HTTP responses have also been checked locally; these establish only narrow functionality.

## Test coverage requirements

**Unit tests**, once implemented, run without private documents or large OCR model files. Use fabricated geometry, generated PDFs, and a fake recognition engine to exercise configuration validation, zero-based page indexing, page routing (`native`, `hybrid`, or `ocr`), candidate ranking, coordinate conversion, confidence handling, and structured errors. Assertions should cover both expected outputs and invalid input. Deterministic fixtures allow a reviewer to identify which behavior changed without relying on the same hardware or stochastic OCR results.

**API contract tests** cover `GET /health`, `GET /v1/info`, and `POST /v1/extract`. Confirm the advertised version, response shape, page metadata, candidate and cell fields, and handling of failed pages. Negative requests must include a non-PDF upload, oversized file, malformed configuration JSON, invalid page selection, and a prohibited OCR-engine override. Check the returned HTTP status and useful error text. Zero-based page numbering is important because a valid-looking response for the wrong page could go undetected.

**Synthetic integration tests** cover a bordered table, weak or absent grid lines, a multi-page document, pages with native text and images, and an empty or malformed document. Expected results should describe table/cell counts and text, not merely whether the service returns HTTP 200. Compare common extraction behavior against the original application where appropriate. Differences caused by the intentional removal of downstream BOM interpretation are not automatically regressions.

**Real OCR evaluation** requires sponsor-authorized documents and labeled expected outputs. Include scanned pages, skew, faint print, merged cells, multi-page layouts, and representative BOM formats. Measure table-detection recall, correct cell boundaries, exact text matches, character error rate, false blanks, and latency. Report native-text results separately from image OCR. Record the configuration, model version, hardware, and known failures. The team and sponsor should agree acceptance thresholds before treating these measurements as deployment gates. No unverified OCR accuracy percentage should appear in release notes.

**Container tests** verify a clean build with approved model assets, checksum validation, dependency imports, startup, health reporting, and a complete synthetic extraction request. Measure memory usage, cold-start time, repeated requests, and shutdown behavior. Dependency versions are not fully locked, and the OCR image is relatively large; both affect reproducibility and operations. A known shutdown diagnostic after warmed model processes also needs attention before managed hosting.

## CI/CD workflow specification

1. **Pull-request validation:** Check out the submitted commit, select the supported Python version, run syntax and formatting checks, and execute isolated unit and API tests. This gate requires a nonzero collected-test count; an empty test suite is not a passing verification. Results are linked to the commit for review.
2. **Restricted integration:** Build the Linux AMD64 image in an approved environment, supply the authorized model bundle, validate hashes, and send a generated PDF through the service. Restricted fixtures, extracted document text, and secrets stay out of public logs and artifacts. Untrusted contributions receive no model-store or AWS credentials.
3. **Protected release:** Require review and a passing integration run before generating an immutable image digest. Publish only to a sponsor-approved private registry. Retain the relationship among the commit, test results, configuration, model versions, and image digest.

This sequence defines the CI/CD process for the OCR module; it is **not yet running automatically**. GitHub Actions workflow files, required checks, and module tests still need implementation. Unit/API checks and model-dependent integration checks are separate jobs with different permissions in the workflow specification. This keeps routine pull requests from receiving deployment secrets and establishes a reviewable release boundary.

## Deployment procedure and safeguards

The documented AWS release sequence is **build, verify, approve, publish, deploy, and check**. ECR holds the approved image and approved compute runs it when hosting is implemented. Account ownership, IAM roles, processing location, and operational responsibility must be settled before publication. The current API is not ready for direct public internet exposure without approved authentication, TLS, networking, upload limits, and logging controls. **No sponsor production deployment is claimed here.**

The release procedure retains the previous known-good image for rollback. After starting a replacement, it checks both `/health` and a permitted extraction request. Failure of the extraction check blocks promotion even if the container reports healthy. Deployment logs identify the image and failure category without retaining private BOM contents. Model bundles and documents received through controlled file delivery remain governed by sponsor instructions and are not copied into public repositories or CI artifacts.

## Test records and outstanding implementation work

Each test run is recorded with **commit, test category, test count, pass/fail results, model/configuration version, environment, and known limitations**. Distinguish what was actually executed from what is merely planned. Outstanding work consists of committing module unit tests, establishing API and synthetic-document regression cases, agreeing on a controlled labeled dataset, comparing relevant outputs with the original application, and enforcing deployment-quality gates only after those tests exist. This produces useful engineering evidence rather than an impressive but unexplained test count.

Each regression record contains the smallest permitted reproduction, expected and actual results, and the correcting change. The regression suite retains that example. For restricted cases, describe the failure without copying proprietary content into the Wiki. Review unresolved failures before each release.

The local Python validation commands, run from `ocr_module` after installing dependencies, are:

```bash
python -m compileall -q src
python -m pytest -q
```

The compile command checks syntax; pytest will execute tests once committed and currently must not be represented as a passing module test suite. These commands do not replace integration or OCR-quality testing. Building the complete inference container additionally requires separately authorized model assets.