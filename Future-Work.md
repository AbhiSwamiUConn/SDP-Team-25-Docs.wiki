## OCR Module

Several pieces of the OCR module are still open for the end of the semester and in the spring.

- **Run PaddleOCR end to end.** The engine wrapper follows PaddleOCR 3.x's API, but the full test suite currently uses a fake engine. The next step is to run the real engine on scanned TE drawings inside the Docker image.
- **Golden-file regression tests.** Capture cell-level output from the POC on real BOMs and compare the module against it: exact matches on native pages and a similarity tolerance on OCR pages. These files must stay out of the repository because they contain TE data.
- **Pin dependency versions** to the ones in the POC's bundled image, so builds are repeatable.
- **API Gateway endpoints.** Add a route that returns a job id and a pre-signed S3 upload link, and one that returns the result. The Lambda handler must also learn to accept API Gateway requests.
- **Performance.** By default every layout hypothesis is recognized, so an OCR page can be read up to three times. Measuring the accuracy cost of recognizing only the top candidate could cut processing time significantly. Figuring out a definite strategy for this is something we will look into.
- **Evaluate Textract** behind the existing engine interface and compare its accuracy and cost with PaddleOCR.

## Cloud Deployment and Future Improvements — Kaike Neves

One of our next steps is moving the OCR module deployment to a UConn-managed AWS environment, as preferred by our sponsor. Although we successfully deployed the OCR container to EC2 using a personal AWS account, future development should take place in an approved environment where the team can continue testing and managing the infrastructure.

Another important improvement is making the deployment process more reproducible. During our initial deployment, we encountered issues involving AWS authentication, Docker build contexts, and file permissions required by PaddleOCR. These problems showed us the importance of having consistent configuration files and documenting the steps needed to build and deploy the application.

Moving forward, we plan to improve the Docker configuration, automate parts of the deployment process through CI/CD, and validate OCR extraction using approved test documents in AWS. We also need to verify that the deployed module can communicate with Semantic Anchor once integration is completed.

These improvements will help make the modules easier to deploy, test, and maintain as the project continues into next semester.