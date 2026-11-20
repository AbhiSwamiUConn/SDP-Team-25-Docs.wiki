Each team member describes the tools and skills they learned on this project, how they learned them, and the resources that helped. Sections are owned individually (see Documentation Ownership).

**Jump to:** [Divya](#divya) · [Kaike](#kaike) · [Someone else2](#member-c)

---

## Divya

Most of this project used tools I had not worked with before. Below is what I learned, how, and the resources that helped most.

### Reading and porting someone else's codebase

The biggest new skill was understanding a large, undocumented codebase written by another team. The POC's extraction logic was spread across five files, and one named `test_extraction_ocr.py` turned out to be the main OCR engine, not a test. I learned to trace a PDF through the code by following the call chain from `process_extraction` and noting what each function read and returned. I also learned to trust the code over the documentation, which described an older pipeline. Parity tests running the old and new code side by side were the most reliable proof that the port was correct.

### PDF processing with PyMuPDF and pdf2image

I learned that a PDF page can contain real text, images, or both, and that this decides whether OCR is needed at all. PyMuPDF reads text spans with their positions, and pdf2image (built on Poppler) renders pages to images. I also learned about coordinate systems: PDF points are 1/72 of an inch, so converting a pixel position at a given DPI to points means multiplying by 72 and dividing by the DPI.

- PyMuPDF documentation: https://pymupdf.readthedocs.io/
- pdf2image on GitHub: https://github.com/Belval/pdf2image

### OpenCV for table detection

Table detection relies on image processing: thresholding a page to black and white, dilating lines so gaps close, finding contours, and filtering for rectangles. I learned these by running each step on a sample page and displaying the intermediate images.

- OpenCV-Python tutorials, especially "Image Thresholding," "Morphological Transformations" and "Contours": https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html

### PaddleOCR

PaddleOCR separates text detection (finding where text is) from text recognition (reading it). I learned how its PP-OCRv5 models are configured, why the POC turned off features such as orientation classification, and why a model should be loaded once and reused rather than per request.

- PaddleOCR documentation: https://paddlepaddle.github.io/PaddleOCR/

### Amazon API Gateway and API design

I learned how API Gateway passes HTTP requests to a Lambda function, and that its limits shape the design: it waits only about 30 seconds and accepts requests up to 10 MB. Long OCR jobs therefore need an asynchronous pattern, where the PDF goes straight to S3 and the client fetches the result later. I also learned about versioned API contracts, such as a `schema_version` in the output.

- API Gateway Developer Guide, "Lambda integrations": https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-integrations.html

### AWS Lambda, S3 and SAM

I had previous experience with using and deploying to AWS, but I learned many specific cases, such as how a Lambda function is triggered by an S3 upload, why results larger than 6 MB must be written to S3 instead of returned, and why the Lambda filesystem is read-only except for `/tmp`. That last point is why our Docker image downloads the OCR models at build time and copies them into `/tmp` on a cold start. I learned to describe the infrastructure as code with an AWS SAM template.

- AWS Lambda Developer Guide, "Using Lambda with Amazon S3": https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html
- AWS SAM Developer Guide: https://docs.aws.amazon.com/serverless-application-model/

---

## Kaike

Throughout this semester, I gained experience with several technologies and development practices while working on the modularization of TE Connectivity's existing proof-of-concept application. My main responsibilities involved Docker containerization, AWS deployment, and researching how to make the OCR module independently executable. Much of this knowledge came from hands-on development, troubleshooting errors, and testing different configurations.

### Docker and Containerization

One of the most important skills I developed was building and managing Docker containers. Although I had some familiarity with Docker, this project gave me more practical experience creating an image with complex dependencies and configuring it to run independently.

I learned how Dockerfiles define the runtime environment, how images differ from running containers, and how to build images for a specific processor architecture. I also gained experience managing OCR model files during builds and understanding how file permissions affect applications inside containers.

When the OCR module encountered dependency and permission issues, I learned how to investigate them using Docker logs, container inspection commands, and changes to the Dockerfile.

**Helpful resource:** [[Docker Documentation — Building Images](https://docs.docker.com/get-started/docker-concepts/building-images/)](https://docs.docker.com/get-started/docker-concepts/building-images/)

### AWS Cloud Deployment

Another major area of learning was deploying applications using Amazon Web Services. Before this project, I had experience working with AWS services, but I had not independently deployed a containerized OCR application through ECR and EC2.

I learned how Amazon Elastic Container Registry stores Docker images and how EC2 instances can retrieve and execute those images. I also gained experience configuring AWS CLI profiles, authenticating with ECR, and using IAM roles to provide instances with the necessary permissions.

A particularly useful part of this process was learning to distinguish infrastructure problems from application problems. We first tested the AWS environment with a basic Nginx container before deploying the more complex OCR application.

**Helpful resources:** [[Amazon ECR — Pushing Docker Images](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html)](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html) and [[AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)

### Troubleshooting and Deployment Validation

This project also helped me develop a better understanding of software troubleshooting and validation. During our AWS deployment, the OCR container successfully started and returned a healthy API response, but PaddleOCR model initialization initially failed because of a directory permission issue.

Resolving this problem taught me why simply starting an application is not enough to confirm that all its functionality works. Different components need to be verified individually, especially when an application depends on machine-learning models and external libraries.

I also learned the importance of documenting errors and their solutions so future developers can avoid repeating the same problems. These experiences will help me approach future development tasks more systematically, particularly when working with cloud infrastructure and containerized applications.

