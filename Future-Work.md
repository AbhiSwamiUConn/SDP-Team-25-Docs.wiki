## OCR Module

Several pieces of the OCR module are still open for the end of the semester and in the spring.

- **Run PaddleOCR end to end.** The engine wrapper follows PaddleOCR 3.x's API, but the full test suite currently uses a fake engine. The next step is to run the real engine on scanned TE drawings inside the Docker image.
- **Golden-file regression tests.** Capture cell-level output from the POC on real BOMs and compare the module against it: exact matches on native pages and a similarity tolerance on OCR pages. These files must stay out of the repository because they contain TE data.
- **Pin dependency versions** to the ones in the POC's bundled image, so builds are repeatable.
- **API Gateway endpoints.** Add a route that returns a job id and a pre-signed S3 upload link, and one that returns the result. The Lambda handler must also learn to accept API Gateway requests.
- **Performance.** By default every layout hypothesis is recognized, so an OCR page can be read up to three times. Measuring the accuracy cost of recognizing only the top candidate could cut processing time significantly. Figuring out a definite strategy for this is something we will look into.
- **Evaluate Textract** behind the existing engine interface and compare its accuracy and cost with PaddleOCR.

### Cloud Deployment and Module Integration — Kaike Neves

During the second semester, I plan to continue developing our AWS deployment environment and supporting the integration of the OCR and Semantic Anchoring modules.

My first priority will be rebuilding and deploying the OCR container with the latest improvements developed by the team. After deployment, I plan to repeat our existing synthetic tests and compare the results with the original version, particularly regarding extraction accuracy, table orientation, and processing performance.

Another major priority will be deploying the completed Semantic Anchoring module to AWS. The module has already been containerized and exposes a separate REST API, allowing it to operate independently from OCR. Once deployed, we plan to verify its API endpoints and test its ability to interpret structured OCR output.

The next step will be connecting the two services into a single workflow. OCR will extract table content from incoming documents, and Semantic Anchoring will identify the meaning of each column, such as part numbers, descriptions, and quantities. This will allow us to evaluate not only whether text is extracted correctly, but also whether the resulting data can be interpreted consistently.

We also plan to improve deployment repeatability and expand testing with additional BOM formats. These improvements should make it easier to identify problems, compare module versions, and prepare the system for integration into TE Connectivity's larger application.