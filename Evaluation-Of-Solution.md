## Overview

Our project focuses on extending TE Connectivity's Smart Tooling Changeover Assistant (STCA) and making its existing functions reusable in other applications.

The existing proof of concept (POC) extracts bill of materials (BOM) information from PDF drawings and helps technicians compare production configurations.

Our evaluation focused on PDF extraction, production part number recognition, quantity mapping, component comparison and data validation. We also evaluated the standalone OCR and semantic anchoring modules, their containerized environments and the deployment of the OCR module on AWS.

## 1. Evaluation Method

We used a separate copy of the existing STCA application for development and testing while preserving the original reference application.

The test application was run using Docker from the `psai_app_TEST` directory.

We uploaded PDF drawings and compared the extracted results with the original documents. We checked whether production configurations, component numbers and quantities were correctly identified and associated with their corresponding columns.

When a document required additional support, we investigated the extraction behavior, introduced enhancements and tested the document again.

We also repeated tests using other PDFs to evaluate whether existing functionality continued to operate as expected.

## 2. Evaluating Production Configuration Extraction

Engineering drawings may contain multiple production configurations with different quantities for the same component.

We evaluated whether the application could recognize production part numbers across different drawing layouts, numbering formats and annotations.

The extracted identifiers and their associated quantity columns were compared with the original drawings.

We also evaluated focused OCR recovery for production labels that required additional recognition. Higher-resolution processing was used for difficult labels while uncertain information remained available for manual review.

These tests demonstrated the benefits of extending the existing recognition logic to support additional drawing variations.

## 3. Evaluating Obsolete Configuration Detection

Some engineering drawings identify inactive production configurations through obsolete labels or connecting annotations.

We evaluated whether the application could distinguish these configurations from active products using `21-954395.pdf`.

| Evaluation item | Result |
| --- | --- |
| Physical quantity columns | 18 |
| Active configurations | 15 |
| Obsolete configurations | 3 |

The updated extraction process recovered the expected component rows from both pages while preserving their associated quantities.

The document also contained component records without descriptions. These records were preserved with blank description fields.

The results demonstrated how production status tracking can support the identification of active configurations for changeover comparisons.

## 4. Evaluating Quantity Column Mapping

We evaluated whether the application could identify physical quantity columns independently of their recognized production headers.

This is useful when production labels are partially visible or difficult to recognize.

The document `21-954018.pdf` demonstrated this behavior.

| Evaluation item | Result |
| --- | --- |
| Physical quantity columns | 5 |
| Named production configurations | 4 |
| Unnamed quantity columns | 1 |

The application preserved the unnamed column rather than assigning its quantities to another production configuration.

This demonstrated the benefits of maintaining physical column alignment while allowing unresolved production labels to remain available for review.

## 5. Evaluating Data Validation and Component Comparison

We evaluated how the application handled optional descriptions, quantity formats, duplicate components and conflicting information.

Quantity validation included whole numbers, decimal representations of whole numbers and simple numerical expressions.

| Quantity input | Expected behavior |
| --- | --- |
| `2` | Accepted as 2 |
| `2.0` | Accepted as 2 |
| `24+6` | Accepted as 30 |
| `1.9` | Rejected |

We also checked that missing descriptions did not prevent otherwise complete component records from being used.

Component matching was evaluated using complete part numbers, including their prefixes. This supports the identification of shared components even when their item numbers differ between configurations.

Consistent validation across PDF extraction, spreadsheet imports and the review interface helps maintain the quality of changeover comparison data.

## 6. Evaluating the Review Interface

We evaluated how the review interface displayed production configurations, repeated records, excluded configurations and unresolved information.

For multi-page documents, we checked whether extracted information could be reviewed separately for each page.

For example, `1048774 Assy Dwgs.pdf` displayed two production configurations under their respective page tabs.

We also evaluated the Locate feature, which uses complete identifiers and page-specific positions to highlight information in the original drawing.

These enhancements support the existing manual review process by helping users verify extracted values before confirming BOM information.

## 7. Regression Testing

Regression testing was used to evaluate whether existing functionality continued to operate after development changes.

The recorded validation for the modified POC included:

- 30 passing Python tests
- JavaScript regression checks
- Python and JavaScript syntax checks
- A three-PDF regression run

These tests covered quantity mapping, component identity, duplicate handling, validation and review behavior.

Automated testing allowed us to evaluate individual features, while document-based testing helped us observe how these features worked together.

The results provide evidence that the tested behaviors operated as expected. Additional documents would help evaluate performance across a wider range of drawing formats.

## 8. Evaluating the Standalone OCR Module

Our team developed a standalone OCR module to support the project's goal of making individual functions reusable.

The module provides a Python interface, command-line interface and FastAPI service. It returns structured information about extracted text, table cells and their positions.

The Docker image includes the PaddleOCR text detection and recognition models, allowing OCR processing without downloading models during execution.

We evaluated the module using a synthetic scanned BOM with known expected values.

| Evaluation item | Result |
| --- | --- |
| Expected table cells | 9 |
| Correctly extracted table cells | 9 |
| Cell matches for the selected sample | 9/9 |

The module also successfully processed a scanned BOM with external networking disabled.

These results demonstrated that the standalone OCR module could perform its intended extraction function independently of the existing application for the selected test cases.

## 9. Evaluating the Semantic Anchoring Module

The semantic anchoring module focuses on identifying the meaning and role of information extracted from a document.

It uses recognized text and positional information to identify table headers and column roles. This helps organize component identifiers, descriptions and quantities into structured BOM information.

The module was packaged into an independent Docker image.

During smoke testing, it successfully identified the expected header and column roles in the selected test input.

This demonstrated that the module could execute independently and perform its intended identification task.

Further testing with additional drawing layouts and integration with the OCR module will help evaluate its performance within the complete extraction workflow.

## 10. Evaluating Containerization and Deployment Readiness

Both modules were packaged into separate Docker images and evaluated through smoke testing.

| Evaluation item | Result |
| --- | --- |
| OCR container startup | Passed |
| Semantic anchoring container startup | Passed |
| API health checks | Passed |
| OCR processing with external networking disabled | Passed |
| Semantic anchoring header and column identification | Passed |

These results demonstrated that both modules were prepared for deployment.

Independent containers support the project's modular architecture by allowing each function to be developed, tested and reused without requiring the complete STCA application.

## 11. Evaluating OCR Deployment on AWS

The standalone OCR Docker image was uploaded to Amazon Elastic Container Registry (ECR) and deployed on an Amazon EC2 instance.

AWS Systems Manager Session Manager was used to access the service without requiring an inbound API port.

During deployment, a directory permission requirement associated with the PaddleOCR model cache was identified and resolved.

After confirming service availability through a health check, we submitted a synthetic scanned PDF to evaluate OCR functionality.

| Deployment check | Result |
| --- | --- |
| Docker container health | Healthy |
| PaddleOCR model initialization | Passed |
| Synthetic scanned PDF request | HTTP 200 |
| Expected text values recognized | 12/12 |

The successful extraction request demonstrated that the OCR module could process a document within the AWS environment.

The deployed service was also demonstrated through its FastAPI interface during the final presentation.

The semantic anchoring container has been prepared for deployment. Its cloud execution and integration with OCR require separate validation.

## 12. Limitations and Future Evaluation

The current evaluation provides evidence of the functionality demonstrated during this semester.

The modified POC was evaluated using selected engineering drawings, while the standalone OCR module was tested using synthetic documents with known expected values.

Further evaluation using a larger collection of representative BOM drawings would provide a more comprehensive assessment.

Potential evaluation metrics include:

- Part number recognition accuracy
- Quantity mapping accuracy
- Component row completeness
- Semantic column identification accuracy
- Document processing time
- Number of values requiring manual review

Using the same documents to evaluate the existing POC and the modularized system would provide a consistent basis for comparison.

Further integration and cloud deployment testing will also help evaluate the complete workflow from PDF submission to structured BOM extraction.

## Conclusion

Our evaluation demonstrated the benefits of extending the existing STCA proof of concept to support additional drawing formats, extraction requirements and data validation methods.

The standalone OCR and semantic anchoring modules were successfully containerized, and both passed their smoke tests.

The OCR module also successfully processed a synthetic scanned PDF on AWS and recognized all 12 expected text values.

These results provide evidence of the feasibility of the proposed modular architecture.

Further integration, deployment and accuracy testing will help evaluate the complete workflow and support the sponsor's long-term goals.
