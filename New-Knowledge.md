Each team member describes the tools and skills they learned on this project, how they learned them, and the resources that helped. Sections are owned individually (see Documentation Ownership).

**Jump to:** [Divya](#divya) · [Kaike](#kaike) · [Anderson](#anderson) · [Abhinav](#abhinav) · [Meghana](#meghana)

---

## Divya

Most of this project used tools I had not worked with before. Below is what I learned, how, and the resources that helped most.

### Reading and porting someone else's codebase

The biggest new skill was understanding a large codebase written by another team. The POC's extraction logic was spread across five files, and one named `test_extraction_ocr.py` turned out to be the main OCR engine, not a test. I learned to trace a PDF through the code by following the call chain from `process_extraction` and noting what each function read and returned. I also learned to trust the code over the documentation, which described an older pipeline. Parity tests running the old and new code side by side were the most reliable proof that the port was correct.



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

I had previous experience with using and deploying to AWS, but I learned many specific cases, such as how a Lambda function is triggered by an S3 upload, why results larger than 6 MB must be written to S3 instead of returned, and why the Lambda filesystem is read-only except for `/tmp`. I learned to describe the infrastructure as code with an AWS SAM template.

- AWS Lambda Developer Guide, "Using Lambda with Amazon S3": https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html
- AWS SAM Developer Guide: https://docs.aws.amazon.com/serverless-application-model/

---

## Kaike

Throughout this semester, I gained experience with several technologies and development practices while working on the modularization of TE Connectivity's existing proof-of-concept application. My responsibilities included researching stateless services, contributing to module planning and documentation, working with Docker, and deploying and testing the OCR module on AWS. Much of this knowledge came from hands-on development, troubleshooting errors, researching technical documentation, and communicating with teammates and our sponsor.

### Docker and Containerization

One of the most important skills I developed was working with Docker containers in a more complex application environment. Although I had some familiarity with Docker, this project provided practical experience working with containerized services that depend on machine-learning libraries and OCR models.

I gained a better understanding of how Dockerfiles define runtime environments, how images differ from running containers, and why processor architecture matters when deploying applications across different systems. I also learned how OCR model files are packaged into images and how file permissions can affect applications running under non-root users.

While working with the team's OCR container, I became more familiar with Docker commands for inspecting images, managing running containers, and examining application logs. These tools were particularly useful when troubleshooting errors and verifying that the module could operate independently of the original application.

**Helpful resource:** [Docker Documentation — Building Images](https://docs.docker.com/get-started/docker-concepts/building-images/)

### AWS Cloud Deployment

Another major area of learning was deploying applications using Amazon Web Services. Before this project, I had experience working with AWS services, but I had not independently deployed a containerized OCR application through ECR and EC2.

I learned how Amazon Elastic Container Registry stores Docker images and how EC2 instances can retrieve and run those images. I also gained experience configuring AWS CLI profiles, authenticating with ECR, and using IAM roles to provide instances with the necessary permissions.

A particularly useful part of this process was learning to distinguish infrastructure problems from application problems. We first tested the AWS environment with a basic Nginx container before deploying the more complex OCR application. This helped confirm that image storage, authentication, and deployment were functioning before introducing additional dependencies.

I also learned how to use AWS Systems Manager Session Manager to access an EC2 instance without opening SSH ports. Later, I used Session Manager port forwarding to securely access the deployed OCR module's FastAPI Swagger interface from my local computer. This allowed me to interact with the application through a browser while keeping the API inaccessible to the public internet.

**Helpful resources:** [Amazon ECR — Pushing Docker Images](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html) and [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)

### Troubleshooting and Deployment Validation

This project also helped me develop a better understanding of software troubleshooting and validation. During our AWS deployment, the OCR container successfully started and returned a healthy API response, but PaddleOCR model initialization initially failed because of a directory permission issue.

Resolving this problem taught me why simply starting an application is not enough to confirm that all its functionality works. Different components need to be verified individually, especially when an application depends on machine-learning models and external libraries.

After resolving the initialization issue, I performed an end-to-end extraction test using a synthetic scanned PDF. Through the Swagger interface, I submitted the document to our AWS-hosted OCR API and received a successful response.

The module recognized all twelve expected text values and generated three possible table layouts. However, the highest-ranked candidate organized the table incorrectly, even though two alternative candidates preserved the correct structure.

This experience taught me an important lesson about evaluating OCR systems: recognizing text accurately does not necessarily mean that the document has been interpreted correctly. For our project, preserving the relationship between part numbers, descriptions, and quantities is just as important as recognizing the individual values.

I also learned to investigate performance alongside functionality. Our test required approximately 67 seconds to complete, demonstrating that processing time will be another important consideration as we expand testing.

Overall, these experiences reinforced the importance of validating applications at multiple levels, documenting errors and their solutions, and using actual test results to identify improvements rather than relying only on successful startup or API responses.

### Modular Service Design and Integration Planning

Another area where I developed my technical understanding was researching how to separate functionality from a larger application into independently deployable services.

When our project shifted toward modularizing the original POC, I researched stateless services and helped consider how modules should communicate through clearly defined inputs, outputs, and configuration settings.

This helped me better understand why consistent API contracts and structured JSON responses matter when different components are developed independently. For example, the OCR module produces extraction results that the Semantic Anchoring module can later use to identify the meaning of different table columns.

Although we have not yet completed their AWS integration, researching and planning this workflow helped me understand how modular architecture can make applications easier to test, deploy, update, and maintain.

**Helpful resources:** [FastAPI Documentation](https://fastapi.tiangolo.com/) and [AWS — What Are Microservices?](https://aws.amazon.com/microservices/)

## Anderson

## Containerizing the OCR Module for AWS

My main contribution was taking the OCR module from TE Connectivity’s proof of concept and packaging it so it could run on AWS. One of the first things I learned was how much an application can depend on the computer where it was originally developed. On the original machine, the Python packages, tools for processing PDFs, and OCR model files were already available. When I started building the container, I had to figure out which of those pieces the module actually needed and how to include them so someone else could run it.

I learned this by writing the Dockerfile, building the image, and running the OCR service locally. I started with a Python 3.12 image and added the packages the module needed, including Poppler for converting PDF pages into images that the OCR engine could read. I also built the image for linux/amd64 to match our AWS deployment environment. Testing it locally gave me a starting point for troubleshooting. If the same image worked on my computer but failed on AWS, I could look at what had changed between the two environments.

## Finding and Including the PaddleOCR Models

One part I had to figure out was where the original proof of concept got its OCR models. Installing PaddleOCR gave the container the software to run OCR, but the model files it needed were a separate dependency. I found the models that the original application had been using in its local cache. One was a text detection model that located text on the page, and the other was an English text recognition model that read the characters in those locations. On a BOM, the first model might locate a part number on a row, while the second reads the letters and digits that make up that number.

Once I found those files, I added them to the container image so the module could start with the models it needed. This mattered for AWS because a newly deployed container would have no access to the cache on the original developer’s computer. Including the models also meant the first OCR request would not have to wait for a model download. What I took away from this was that, when I package a machine-learning application, I need to account for the files the code loads at runtime along with the code itself.

## Learning How AWS Deployment Works

Deploying the module helped me understand how Docker, Amazon Elastic Container Registry (ECR), and Amazon Elastic Compute Cloud (EC2) fit together. I learned the deployment process by following the image from my local build to the running service. ECR gave us a place to store the image I built. The EC2 instance could then pull that image and run the OCR container. Working through those steps made it easier for me to figure out where to look when something went wrong. If the instance could not retrieve the image, I would check its access to ECR. If it pulled the image and the service started, I could move on to checking the application itself.

One experience that stuck with me was seeing the API return a healthy response while PaddleOCR still had trouble initializing its models because of a directory permission issue. The health check told us the service could answer a request. It took an actual OCR request to discover whether the process inside the container could access the files it needed. That changed how I think about testing a deployment. For this module, the test that matters is sending in a sample BOM and checking whether the deployed service can return the part numbers on the page.

Resources for repeating these steps
- [Docker documentation — Building images](https://docs.docker.com/get-started/docker-concepts/building-images/)
- [PaddleOCR documentation](https://paddlepaddle.github.io/PaddleOCR/)
- [Amazon ECR documentation — Pushing a Docker image](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html)

## Abhinav

Refactoring the OCR module required learning tools for documentation, file handling, containerization, and Windows automation. 

## GitHub Wikis

I learned to organize technical documentation in **GitHub Wikis** using Markdown, page links, headings, and tables. Separating design decisions, testing, and learning notes makes information easier to find and update. I developed this skill while creating and revising these pages. GitHub's Wiki documentation is a useful reference for editing and navigation.

## MOVEit file delivery

I learned to use **MOVEit** for sponsor-managed file transfers. This also emphasized checking recipients, following approved storage procedures, and recognizing that permission to receive a file is not necessarily permission to publish it. The Wiki documents the project without including restricted files or model assets.

## Docker

Looking at the orignal application taught me how **Dockerfiles, images, containers, and build contexts** work together. The OCR image packages the Python service, system dependencies, and authorized local model files separately from the original application. I learned the roles of `docker build`, `docker run`, `docker logs`, and container health checks when preparing and inspecting a service. A successful startup or `/health` response confirms availability, not recognition accuracy. The OCR image targets Linux AMD64 and runs under a non-root account.

## PowerShell scripts

I learned how **PowerShell scripts** automate tasks on the original application's Windows host. The existing `.ps1` files show parameter validation, path handling, error handling, and commands for dependency installation, startup, shutdown, and status checks. `Install-PSAiDependencies.ps1`, `Start-PSAiServer.ps1`, and `Get-PSAiServerStatus.ps1` are examples of those responsibilities. Understanding their roles helped distinguish host-level administration from the independently containerized OCR service. 

## Meghana

### Understanding and Debugging Existing Code

I learned how to understand and modify an existing codebase instead of building an application from scratch. Since the STCA application already had several Python files, I had to understand how the extraction, validation, and comparison functions worked together before making changes.

I also learned how to trace errors through different files and identify what was causing incorrect results. This helped me become more comfortable debugging larger applications.

### PDF Extraction and Image Processing

I learned more about how PDF extraction works using PyMuPDF and OpenCV. I explored how text positions can help identify table rows and columns, especially when table borders are missing or unclear.

I also learned how image processing techniques such as thresholding and contrast adjustment can improve the detection of text and table lines. This helped me understand why different PDF layouts may require different extraction methods.

Resources: [[PyMuPDF Documentation](https://pymupdf.readthedocs.io/)](https://pymupdf.readthedocs.io/) and [[OpenCV Tutorials](https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html)](https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html)

### Schema Inference and Data Validation

I learned how the application identifies part numbers, quantities, and other information from extracted tables. I also understood why column positions are important when matching quantities to production configurations.

Another important lesson was that missing information should not always be guessed. I learned how validation rules help prevent incorrect quantities, missing identifiers, and duplicate components from affecting the final comparison.

### Testing and Debugging

I gained experience writing and running regression tests using pytest. I learned why testing is important after making code changes, especially when different functions depend on each other.

I also learned how to use Docker to run a separate test version of the application. This allowed me to make changes and test them without affecting the original application.

Resources: [[pytest Documentation](https://docs.pytest.org/en/stable/)](https://docs.pytest.org/en/stable/) and [[Docker Compose Documentation](https://docs.docker.com/compose/)](https://docs.docker.com/compose/)

### Lessons Learned

One of the biggest things I learned was that extracting text correctly does not always mean the application understands the information correctly. Some PDF drawings contain missing headers, unclear annotations, or unusual table layouts.

This taught me why manual review is important and why uncertain information should be shown to users instead of automatically making assumptions.