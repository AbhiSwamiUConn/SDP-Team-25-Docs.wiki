## Future Work: OCR Module

Several pieces of the OCR module are still open for the end of the semester and in the spring.

- **Run PaddleOCR end to end.** The engine wrapper follows PaddleOCR 3.x's API, but the full test suite currently uses a fake engine. The next step is to run the real engine on scanned TE drawings inside the Docker image.
- **Golden-file regression tests.** Capture cell-level output from the POC on real BOMs and compare the module against it: exact matches on native pages and a similarity tolerance on OCR pages. These files must stay out of the repository because they contain TE data.
- **Pin dependency versions** to the ones in the POC's bundled image, so builds are repeatable.
- **API Gateway endpoints.** Add a route that returns a job id and a pre-signed S3 upload link, and one that returns the result. The Lambda handler must also learn to accept API Gateway requests.
- **Performance.** By default every layout hypothesis is recognized, so an OCR page can be read up to three times. Measuring the accuracy cost of recognizing only the top candidate could cut processing time significantly. Figuring out a definite strategy for this is something we will look into.
- **Evaluate Textract** behind the existing engine interface and compare its accuracy and cost with PaddleOCR.