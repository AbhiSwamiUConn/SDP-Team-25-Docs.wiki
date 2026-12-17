## Overview

Our project focuses on extending TE Connectivity's Smart Tooling Changeover Assistant (STCA) and making its existing functions reusable in other applications.

The existing proof of concept (POC) reads bills of materials (BOMs) from PDF drawings and helps technicians compare different production configurations.

Our evaluation focused on understanding the existing application and identifying opportunities to support additional drawing formats. This also helped guide the development of independent modules.

We evaluated PDF extraction, production part number recognition, quantity mapping, component comparison and data validation. We also evaluated the standalone OCR and semantic anchoring modules, their containerized environments and the deployment of the OCR module on AWS.

## 1. Evaluation Method

We used a separate copy of the existing STCA application for testing. This allowed us to introduce enhancements and compare results while preserving the original reference application.

We ran the test application using Docker from the `psai_app_TEST` directory.

Our evaluation followed a repeated process. We first uploaded a PDF into the application and reviewed the extracted production configurations, component numbers, quantities and other available information.

We then compared the extracted results with the original PDF. This allowed us to evaluate the accuracy of the extracted information rather than relying only on successful application execution.

We checked whether all expected component rows were present, whether quantities belonged to the correct production configurations and whether the application preserved the original part numbers.

When a document required additional support, we investigated the relevant extraction behavior, introduced an enhancement and tested the document again.

We also repeated tests using other PDFs to evaluate whether existing functionality continued to operate as expected.

This approach helped us evaluate individual enhancements while maintaining the functionality established in the existing application.

## 2. Evaluating Production Configuration Extraction

One important requirement of the STCA application is correctly identifying production configurations from BOM drawings.

A drawing may contain several production part numbers. Each production configuration can have a different quantity for the same component.

We evaluated whether the application could recognize these configurations and maintain their associated quantities.

During testing, we explored different drawing layouts containing missing headers, additional part number formats and annotations.

We checked the recognized identifiers against the original drawings and reviewed the quantity columns associated with them.

We also evaluated the focused OCR recovery process for production labels that required additional recognition. Higher-resolution processing was used for difficult labels while uncertain information remained available for review.

This approach allowed additional processing to focus on specific areas of the drawing rather than processing the entire document again.

Our testing demonstrated the benefits of extending the existing extraction logic to support additional drawing variations.

## 3. Evaluating Obsolete Configuration Detection

Some BOM drawings contain production configurations that are no longer active. These may be identified through an obsolete label or an annotation elsewhere on the drawing.

We evaluated whether the application could identify these configurations and distinguish them from active products.

One of our test documents was `21-954395.pdf`.

The updated application identified the following:

| Evaluation item | Result |
| --- | --- |
| Physical quantity columns | 18 |
| Active configurations | 15 |
| Obsolete configurations | 3 |

We compared the extracted rows with the tables in the PDF and checked that the component part numbers and quantities were preserved.

This document also provided an opportunity to evaluate component records without descriptions. The application needed to preserve the available component information while leaving unavailable descriptions blank.

The updated extraction process recovered the expected component rows from both pages while maintaining the information provided in the original document.

These results demonstrated how production status tracking can support the identification of active configurations for changeover comparisons.

## 4. Evaluating Quantity Column Mapping

Quantity column mapping is important because the same component may have different quantities across production configurations.

We evaluated whether physical quantity columns could be identified independently of their recognized production headers.

This included documents where some production labels were difficult to recognize or unavailable.

The enhanced mapping process preserves the positions of detected quantity columns. This allows the application to maintain column alignment even when a production header remains unresolved.

The document `21-954018.pdf` was used to demonstrate this behavior.

The application preserved four named production configurations and an additional unnamed quantity column for review.

| Evaluation item | Result |
| --- | --- |
| Physical quantity columns | 5 |
| Named production configurations | 4 |
| Unnamed quantity columns | 1 |

Preserving the unnamed column allows users to inspect its information without assigning its quantities to another production configuration.

This is particularly useful when working with drawings containing several production configurations. Maintaining the physical column positions helps preserve the relationship between the extracted quantities and their intended configurations.

The results demonstrate the benefits of using positional information alongside recognized production headers.

## 5. Evaluating Data Validation and Component Comparison

Recognizing text is one part of the extraction process. The application also needs to organize and validate the extracted information.

We evaluated how the application handled optional descriptions, quantity formats, duplicate components and uncertain information.

For quantities, we checked that valid whole-number values were accepted and nonzero fractional values were rejected.

We also evaluated different representations of quantities. These included decimal representations of whole numbers and simple numerical expressions.

| Quantity input | Expected behavior |
| --- | --- |
| `2` | Accepted as 2 |
| `2.0` | Accepted as 2 |
| `24+6` | Accepted as 30 |
| `1.9` | Rejected |

We also checked that missing descriptions did not prevent otherwise complete component records from being used.

For component matching, we reviewed whether the application could identify the same component across different configurations using its complete part number.

The evaluation also considered repeated component records and conflicting information. This is important because the same physical component may appear under different item numbers in separate production configurations.

Using complete part numbers helps maintain the identity of each component throughout the comparison process.

We also considered consistency across PDF extraction, spreadsheet imports and the review interface. Applying consistent validation rules across these stages helps maintain the quality of the information used in changeover comparisons.

## 6. Evaluating the Review Interface

The application includes a review interface where users can inspect extracted information before continuing.

We evaluated whether the interface displayed production configurations consistently and allowed users to locate information in the original PDF.

We checked repeated production numbers, excluded configurations, page-specific results and source highlighting.

For multi-page documents, we verified that users could inspect the extracted information from each page separately.

For example, `1048774 Assy Dwgs.pdf` displayed the two production configurations under their respective page tabs.

The page-by-page display supports verification of extracted information. A combined view is also useful when comparing quantities across production configurations.

We evaluated the Locate feature to check whether it highlighted the intended source information using complete identifiers and page-specific positions.

This feature provides a direct connection between the extracted information and its location in the original engineering drawing.

We also reviewed the handling of edits and unresolved values before users confirmed the extracted BOM information.

These enhancements support the existing manual review process. They allow users to inspect uncertain information and make informed decisions before proceeding with the changeover comparison.

## 7. Regression Testing

We used regression testing to evaluate whether existing functionality continued to operate after additional development changes.

This was particularly important because the extraction process contains several connected stages. Changes to part number recognition can influence column mapping, while validation changes can influence which component records are accepted.

The recorded validation for the modified POC included:

- 30 passing Python tests
- JavaScript regression checks
- Python and JavaScript syntax checks
- A three-PDF regression run

These tests covered specific behaviors such as quantity mapping, component identity, duplicate handling and data validation.

Automated tests provided a consistent way to evaluate individual features. Document-based testing allowed us to observe how these features worked together when processing engineering drawings.

Using both approaches helped us evaluate the enhancements while checking that previously supported functionality continued to operate.

Passing these tests provides evidence that the tested behaviors worked as expected. However, the results apply to the specific test cases and documents included in the evaluation.

Further testing with a larger collection of engineering drawings would help evaluate the application's behavior across additional document formats.

## 8. Evaluating the Standalone OCR Module

Our team developed a standalone OCR module as part of the larger goal of separating the existing application into reusable functions.

We evaluated whether the module could operate independently of the existing POC and provide results through a defined interface.

The module supports a Python interface, command-line interface and FastAPI service. It returns structured information about extracted text, table cells, their positions and processing status.

The OCR Docker image includes both the text detection and text recognition models required by PaddleOCR.

The text detection model identifies the locations of text within a document. The recognition model identifies the characters within those locations.

Including these models within the image allows the container to perform OCR without downloading the models during execution.

We evaluated the standalone module using a synthetic scanned BOM with known expected values.

The extraction results were compared against the original sample document.

| Evaluation item | Result |
| --- | --- |
| Expected table cells | 9 |
| Correctly extracted table cells | 9 |
| Cell matches for the selected sample | 9/9 |

The module also successfully processed a scanned BOM during testing with external networking disabled.

This provided evidence that the required OCR models and dependencies were available within the container.

These results demonstrate that the standalone OCR module can perform its intended extraction function independently of the existing application for the selected test cases.

Additional testing with representative engineering drawings will help evaluate extraction consistency across a wider range of layouts.

## 9. Evaluating the Semantic Anchoring Module

The semantic anchoring module represents the next stage of the modularized extraction process.

While the OCR module identifies text and its position within a document, semantic anchoring focuses on identifying the role of that information.

The module uses extracted text and positional information to identify table headers and column roles. These roles help organize component identifiers, descriptions and quantities into structured BOM information.

The module was packaged into an independent Docker image.

During smoke testing, the semantic anchoring module successfully identified the expected header and column roles in the selected test input.

This demonstrated that the module could execute independently within its container and perform its intended identification task for the tested input.

Evaluating semantic anchoring separately from OCR is useful because the two modules perform different tasks. OCR focuses on recognizing information, while semantic anchoring focuses on interpreting and organizing that information.

A document may contain correctly recognized text but still require additional processing to determine how individual values relate to each other.

Further evaluation should include additional drawing layouts, missing headers, rotated tables and variations in production configurations.

Testing the complete workflow with the OCR module will also help evaluate how consistently extracted information can be converted into structured BOM data.

## 10. Evaluating Containerization and Deployment Readiness

Both the OCR and semantic anchoring modules were packaged into separate Docker images.

We evaluated whether each container could start independently and respond to its API health check.

Containerization provides a consistent environment for running each module. It also allows the required dependencies to be packaged alongside the application.

The following behaviors were demonstrated during smoke testing:

| Evaluation item | Result |
| --- | --- |
| OCR container startup | Passed |
| Semantic anchoring container startup | Passed |
| API health checks | Passed |
| OCR processing with external networking disabled | Passed |
| Semantic anchoring header and column identification | Passed |

These results demonstrated that both modules were prepared for AWS deployment.

The independent containers also support the project's goal of making individual functions reusable without requiring the complete STCA application.

Each module can be developed and evaluated separately. This provides greater flexibility when introducing future enhancements or integrating individual functions into other applications.

Further deployment and integration testing will help evaluate their operation within the intended cloud environment.

## 11. Evaluating OCR Deployment on AWS

Our team evaluated whether the standalone OCR module could run outside the original development environment.

The OCR Docker image was uploaded to Amazon Elastic Container Registry (ECR) and deployed on an Amazon EC2 instance.

AWS Systems Manager Session Manager was used to access the service without requiring an inbound API port.

We evaluated both service availability and OCR functionality.

During the deployment process, we identified a directory permission requirement associated with the PaddleOCR model cache. After updating the permissions, the OCR models initialized successfully.

A successful health check confirmed that the service was available. However, an additional extraction request was needed to evaluate whether the deployed module could perform its intended OCR functionality.

We then submitted a synthetic scanned PDF to the deployed OCR service.

The deployment validation results were as follows:

| Deployment check | Result |
| --- | --- |
| Docker container health | Healthy |
| PaddleOCR model initialization | Passed |
| Synthetic scanned PDF request | HTTP 200 |
| Expected text values recognized | 12/12 |

The successful extraction request demonstrated that the standalone OCR module could process a document within the AWS environment.

All twelve expected text values were recognized in the selected synthetic test document.

The final presentation also included a live demonstration of the deployed OCR service using the FastAPI interface.

These results establish the feasibility of running the standalone OCR module on AWS. They also demonstrate that the module can operate outside the original application environment.

The semantic anchoring container has also been prepared for deployment. Its cloud deployment and execution should be evaluated separately before considering the complete modularized workflow validated on AWS.

## 12. Limitations and Future Evaluation

The current evaluation provides evidence of the functionality demonstrated during this semester.

However, additional evaluation is needed before determining how consistently the solution performs across the full range of engineering drawings used by TE Connectivity.

The modified POC has been tested using selected PDF documents. These documents provided useful examples of different layouts and extraction requirements.

The standalone OCR module was also evaluated using synthetic documents with known expected values. Further testing with representative engineering drawings would provide a more comprehensive assessment.

The semantic anchoring module requires additional evaluation across different table layouts and integration with the OCR module.

Future evaluations should use a larger collection of approved BOM drawings with known expected results.

Potential evaluation metrics include:

- Part number recognition accuracy
- Quantity mapping accuracy
- Component row completeness
- Production configuration identification accuracy
- Semantic column identification accuracy
- Document processing time
- Number of values requiring manual review

These metrics would provide a more detailed understanding of the performance of each module.

Using the same documents to evaluate the existing POC and the modularized system would provide a consistent basis for comparing their behavior.

It would also help identify which document characteristics require additional processing or manual verification.

Further cloud deployment testing should evaluate the operation of both modules within the intended deployment environment.

Once the modules are integrated, the complete workflow can be evaluated from initial PDF submission to the generation of structured BOM information.

This would provide a basis for assessing how the modularized solution supports the existing changeover process and the sponsor's long-term goals.

## Conclusion

Our evaluation provided an opportunity to build upon the existing STCA proof of concept and explore its behavior across different BOM drawing formats.

Testing demonstrated the benefits of extending production configuration recognition, obsolete annotation detection, quantity mapping, component extraction and data validation.

The enhancements to the existing application also supported the manual review process by preserving uncertain information and providing additional ways to verify extracted values.

Our team demonstrated progress toward a modular architecture through the development and containerization of the standalone OCR and semantic anchoring modules.

Both containers passed their smoke tests. The standalone OCR module successfully processed a synthetic scanned PDF on AWS and recognized all twelve expected text values.

These results provide evidence of the feasibility of the proposed modular approach.

Further integration, deployment and accuracy testing will help evaluate the complete workflow and guide future development.

The work completed this semester provides a foundation for continuing the project and supporting the sponsor's long-term goals.
