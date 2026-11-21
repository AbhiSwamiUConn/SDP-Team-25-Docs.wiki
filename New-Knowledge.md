Each team member describes the tools and skills they learned on this project, how they learned them, and the resources that helped. Sections are owned individually (see Documentation Ownership).

**Jump to:** [Divya](#divya) · [Kaike](#kaike) · [Anderson](#anderson)  · [Abhinav](#abhinav)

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

Throughout this semester, we learned more about how the original Smart Tooling Changeover Assistant (STCA) works and how to improve its extraction process. Our main focus was understanding the existing code, identifying problems with different PDF drawings, and making changes to improve the results. We also gained experience with testing, debugging, and working with different document formats.

### Understanding and Debugging Existing Code

One of the biggest things we learned was how to understand and modify an existing codebase. Unlike projects where we write everything from scratch, the STCA application already had several Python files responsible for extracting text, detecting tables, recognizing part numbers, and comparing components.

We learned how these files worked together by following the extraction process and checking what each function returned. When something went wrong, we had to figure out which part of the code caused the problem. For example, if a quantity appeared under the wrong production part number, we needed to check whether the issue came from reading the PDF, recognizing the header, or mapping the quantity column.

This taught us that debugging is not just about fixing an error. It is also about understanding why the error happened and making sure the solution does not affect other parts of the application.

### PDF Text Extraction

We learned that PDF files can store information in different ways. Some PDFs contain text that can be selected and copied, while others contain scanned images. This affects how the application reads information from the document.

We explored how PyMuPDF can extract text along with its position on the page. This was useful because some BOM drawings had incomplete or unclear table borders. Instead of relying only on detecting the table lines, we learned how the positions of the text could help identify which values belonged in the same row or column.

We also learned that the order in which text is stored in a PDF may be different from how it appears on the page. This helped us understand why extracting text alone is not always enough to correctly reconstruct a table.

Helpful resource: [[PyMuPDF Documentation](https://pymupdf.readthedocs.io/)](https://pymupdf.readthedocs.io/)

### Image Processing with OpenCV

Another area we learned about was image processing. The original application uses OpenCV to identify table borders and other features in PDF drawings. While testing different documents, we noticed that light borders, unclear text, and low image quality could affect extraction.

We learned about techniques such as image thresholding, contrast adjustment, and detecting lines. For example, thresholding converts an image into black and white, which can make certain features easier to identify. However, if a table border is too light, it might disappear during this process.

We explored how different image processing methods could help preserve these details. We also learned why increasing the image resolution can sometimes help OCR recognize smaller part numbers.

This gave us a better understanding of how image quality affects the information extracted from a document.

Helpful resources: [[OpenCV Image Thresholding](https://docs.opencv.org/4.x/d7/d4d/tutorial_py_thresholding.html)](https://docs.opencv.org/4.x/d7/d4d/tutorial_py_thresholding.html) and [[OpenCV Morphological Transformations](https://docs.opencv.org/4.x/d9/d61/tutorial_py_morphological_ops.html)](https://docs.opencv.org/4.x/d9/d61/tutorial_py_morphological_ops.html)

### Schema Inference and Quantity Mapping

We also learned about schema inference, which is the process of identifying what different parts of a table represent. For example, when the application extracts a number from a PDF, it needs to determine whether that number represents an item number, part number, or quantity.

We learned how the application uses column headers, text positions, and patterns to identify these fields. One problem we encountered was that quantities could be assigned to the wrong production configuration when a header was missing or not recognized correctly.

By working on this issue, we learned why the physical positions of columns are important and why missing information should not always be guessed. Sometimes it is better to preserve an unknown column and allow the user to review it.

This also helped us better understand the purpose of our semantic anchoring module, which is responsible for interpreting extracted information rather than simply reading text from the PDF.

### Data Validation and Component Comparison

We gained a better understanding of why data validation is important when working with extracted information. Even when the application successfully reads a value, that does not always mean the value is correct or ready to be used.

For example, we learned why quantities should be checked before converting them into integers. We also found that some BOM drawings do not include component descriptions, which means the application should not automatically assume that those rows are incomplete.

Another important concept we learned was how components are matched across different production configurations. We found that item numbers are not always reliable identifiers because the same component can appear under different item numbers in different tables.

This helped us understand why complete component part numbers are more useful for matching and comparing components.

### Regression Testing

We learned how regression testing helps make sure that changes to the code do not create new problems. Since the application contains several connected functions, fixing one issue could accidentally affect something that was already working.

For example, changing the rules for recognizing part numbers might help the application identify more valid formats, but it could also cause unrelated numbers to be recognized incorrectly.

We learned how to write and run tests using pytest and how to repeat extraction tests using PDFs that we had already checked. This allowed us to compare results before and after making changes.

We also learned that passing automated tests does not necessarily mean the entire application is error free. Testing with different PDF layouts is still important because documents can contain unexpected formats.

Helpful resource: [[pytest Documentation](https://docs.pytest.org/en/stable/)](https://docs.pytest.org/en/stable/)

### Docker for Local Testing

We also gained experience using Docker to run and test the application. We worked with a separate test version of the original STCA application so we could make changes without affecting the original code.

Through this process, we learned how Docker Compose can be used to start and stop an application, how different ports allow separate versions to run, and how to rebuild a container after making changes.

We also became more familiar with using terminal commands to manage the application and troubleshoot problems.

This helped us understand why having a separate testing environment is useful when modifying an existing project.

Helpful resource: [[Docker Compose Documentation](https://docs.docker.com/compose/)](https://docs.docker.com/compose/)

### Understanding the Importance of Manual Review

One important lesson we learned was that automated document extraction cannot always produce a completely accurate result.

Some drawings contain unclear labels, missing headers, or annotations that are difficult to interpret. Even if the application successfully extracts the text, it might not correctly understand what the information means.

We learned why it is important to show uncertain results to the user instead of automatically making assumptions. We also saw how useful it is to let users locate extracted values in the original PDF so they can verify them.

This helped us understand that improving the application is not only about extracting more information. It is also about making sure the information is reliable and giving users a way to check the results before using them.