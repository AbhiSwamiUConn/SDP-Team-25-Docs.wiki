## Containerization and Smoke Tests - Anderson Da Silva
We packaged the OCR and Semantic Anchoring modules as separate Docker images so each can run as an API service during AWS deployment. Each image installs its module’s dependencies, runs the API as a non-root user, and includes a /health check to confirm the service has started.
OCR image
The OCR image includes the libraries needed to render scanned PDFs and run PaddleOCR. It also contains two models: a detection model that locates text and a recognition model that reads it. Each model requires three runtime files. During the build, Docker copies all six files into /opt/ocr-models and checks them against a SHA-256 manifest. The build fails if a file is missing or differs from its expected hash.

The OCR smoke test starts the built image with external networking disabled. It verifies the six model files inside the container and checks that the API configuration points to their directories. It then submits a synthetic BOM PDF whose page is an image, forcing the module to read scanned pixels. The test checks that OCR loads its models and returns all nine expected cells with the correct text, row, and column.
Semantic Anchoring image
The Semantic Anchoring image runs its own API and health check. Its smoke test submits sample BOM rows to /v1/anchor and verifies that the module finds the header row. It checks these mappings: FIND NO to ITEM_NO, P/N to PART_NO, NOMENCLATURE to DESCRIPTION, and QUANTITY to QTY.

A second test supplies a simulated OCR result with two possible table candidates. One contains only a title; the other contains the BOM headers and part rows. The module selects the BOM candidate, showing that it uses the table’s content when choosing which result to anchor.

These tests confirm that each built container starts and handles a representative request. We will test the services together after deployment and expand coverage when we receive more complex synthetic BOMs.

## AWS Infrastructure Setup — Anderson Da Silva

We tested the OCR deployment in a personal AWS account. Amazon Elastic Compute Cloud (EC2) ran the container, Amazon Elastic Container Registry (ECR) stored the Docker image, and AWS Identity and Access Management (IAM) controlled access. Following sponsor feedback, the team plans to recreate this setup in a UConn-managed AWS account.

### EC2 Instance Configuration

| Setting | Initial configuration |
| --- | --- |
| Instance name | `team25-ocr-test` |
| Region | `us-east-2` (Ohio) |
| Operating system | Amazon Linux 2023 |
| Architecture | x86-64, matching the `linux/amd64` Docker image |
| Instance type | `m7i-flex.large` with 8 GiB of memory |
| Storage | 40 GiB gp3 EBS volume |
| Remote access | AWS Systems Manager Session Manager |

We selected the memory and storage with PaddleOCR and its model files in mind. Before choosing the final instance size for UConn, the team should measure peak memory use, disk use, and processing time during a representative BOM extraction.

### IAM Permissions

We attached the IAM role `team25-ocr-ec2-role` to the instance through an instance profile. The role used two AWS-managed policies:

| Policy | Purpose |
| --- | --- |
| `AmazonSSMManagedInstanceCore` | Lets the instance communicate with Systems Manager for remote access. |
| `AmazonEC2ContainerRegistryPullOnly` | Lets the instance authenticate to ECR and pull container images. |

The instance used this role to retrieve images without storing AWS access keys on the server. A separate authorized identity handled publishing images to ECR.

### Networking and API Access

The instance used a default subnet in the account’s default Virtual Private Cloud (VPC). A public IPv4 address and outbound internet connectivity allowed it to reach AWS services and download dependencies. Its security group, `team25-ocr-sg`, had no inbound rules. We used Session Manager for remote access, so SSH port `22` stayed closed.

Docker published the OCR API on `127.0.0.1`, which allowed testing from the EC2 host. Before integrating modules running on other hosts, the team should establish a private connection or internal endpoint for those callers.

### Connecting and Installing Docker

1. Open the **EC2** console in `us-east-2` and select **Instances**.
2. Select `team25-ocr-test`, then choose **Connect** → **Session Manager** → **Connect**.
3. In the instance terminal, install Docker, start it, and enable it on boot:

   ```bash
   sudo dnf install -y docker
   sudo systemctl enable --now docker
   ```

4. Verify that Docker is installed and its service responds:

   ```bash
   sudo docker --version
   sudo docker ps
   ```

   An empty container list is expected before the first container starts.

### Infrastructure Verification and Handoff

Before deploying OCR, we used the instance role to authenticate to ECR, pulled an Nginx image from the private repository, started the container, and confirmed an HTTP response from the EC2 host. This verified the image pull and Docker runtime independently of PaddleOCR.

When recreating the environment in the UConn-managed account, repeat the Nginx test first. Then publish the OCR image, start the application container, and submit a sample BOM to verify model loading and document extraction. Use that workload to review instance sizing and operating costs.

# AWS Deployment — OCR Module

*Contributor: Kaike Neves — Application Deployment and Verification*

## 1. Overview

One of our objectives for the OCR module was to demonstrate that it could run independently of the original proof-of-concept (POC) application in a cloud environment. We selected Amazon Web Services (AWS) for our initial deployment testing because the platform provides the infrastructure needed to store container images, run applications, and manage access permissions.

Our deployment used three main AWS components: Amazon Elastic Container Registry (ECR), Amazon Elastic Compute Cloud (EC2), and Identity and Access Management (IAM). ECR stores the Docker image containing the OCR application and its dependencies. EC2 provides the virtual machine used to run the container, while IAM controls which AWS resources the instance can access.

The initial deployment was performed using a personal AWS account as a proof of concept. Following sponsor feedback, future deployment work is intended to take place in a UConn-managed AWS environment. The purpose of our initial deployment was to verify that the containerized OCR module could be transferred to AWS, started successfully, and accessed through its API.

## 2. Preparing the OCR Image for Deployment

Before deploying the module to AWS, we needed a working Docker image containing the standalone OCR application. The image was built for the `linux/amd64` architecture to support an x86-64 EC2 instance.

The container packages the OCR extraction code, Python dependencies, FastAPI server, and required PaddleOCR models. This allows the application to run without installing the individual dependencies directly onto the EC2 instance.

The image was initially built and tested locally. Once the Docker container started successfully and responded to its health endpoint, it was ready to be uploaded to AWS.

We used a private ECR repository named `team25/ocr-module` in the `us-east-2` region. Before uploading the actual OCR image, we pushed a basic Nginx container to verify that ECR authentication, image storage, and retrieval were functioning correctly.

This infrastructure test was useful because it allowed us to identify potential AWS configuration problems independently of the OCR application. After successfully pulling and running the Nginx container on EC2, we proceeded with deploying the OCR image.

## 3. Uploading the Container to Amazon ECR

The next step was transferring the locally built OCR image to the private ECR repository.

We used the AWS Command Line Interface (CLI) to authenticate with AWS and Docker to tag and push the image. During this process, we encountered an authentication error because the default AWS CLI profile contained invalid credentials.

Rather than replacing the existing credentials, we created a separate AWS profile for deployment. This allowed us to authenticate using the appropriate AWS account without modifying the original configuration.

After verifying authentication, the image could be uploaded using the following commands:

```bash
REGION=us-east-2
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGISTRY="$ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com"

aws ecr get-login-password --region "$REGION" | \
  docker login --username AWS --password-stdin "$REGISTRY"

docker tag ocr-module:local \
  "$REGISTRY/team25/ocr-module:ocr-ec2-v1"

docker push "$REGISTRY/team25/ocr-module:ocr-ec2-v1"
```

These commands authenticate Docker with ECR, assign the image a repository-specific tag, and upload it to AWS. The image tag identifies the version being deployed, which is useful when testing changes or replacing containers.

The upload completed successfully, confirming that the OCR image could be stored in the private registry.

## 4. Running the OCR Container on EC2

After uploading the image, we connected to our EC2 instance through AWS Systems Manager Session Manager. This provided terminal access without requiring a direct SSH connection.

Docker was installed on the instance and configured to start as a system service. The EC2 instance was also assigned an IAM role that allowed it to authenticate with AWS and retrieve images from the private ECR repository.

Once connected, we pulled the OCR image from ECR and started the container:

```bash
IMAGE="$REGISTRY/team25/ocr-module:ocr-ec2-v1"

sudo docker pull "$IMAGE"

sudo docker run -d \
  --name team25-ocr \
  --restart unless-stopped \
  -p 127.0.0.1:8000:8000 \
  "$IMAGE"
```

The container was configured to run the OCR API on port 8000. Binding the host port to `127.0.0.1` restricted access to the EC2 instance itself rather than exposing the application publicly.

We verified that the container was running using `docker ps` and inspected its startup logs using `docker logs`. The logs confirmed that Uvicorn had started and that the application completed its startup process.

<h2><span>5. Deployment Verification</span></h2><p><span>After deploying the OCR container to EC2, we performed several checks to verify that the service was functioning correctly. Our initial tests focused on container health and PaddleOCR model initialization, followed by a complete document extraction test using the deployed application.</span></p><h3><span>5.1 Container Health and Model Initialization</span></h3><p><span>We first verified the application's health endpoint from the EC2 instance:</span></p><pre><code><span>curl http://127.0.0.1:8000/health</span></code></pre><p><span>The API returned </span><code><span>{"status":"ok"}</span></code><span>, and Docker reported that the container was healthy. This confirmed that the application server was running and accepting requests.</span></p><p><span>However, a successful health check does not guarantee that the OCR models can initialize. We therefore tested the PaddleOCR runtime separately inside the container. During this process, we initially encountered a file-permissions issue involving the PaddlePaddle cache directory. After correcting the directory permissions, both OCR models initialized successfully.</span></p><p><span>This was an important distinction because the application could pass its health check even when a separate component had not been fully validated.</span></p><h3><span>5.2 End-to-End PDF Extraction Test</span></h3><p><span>After confirming model initialization, we performed an end-to-end extraction test using a synthetic scanned PDF containing a small bill of materials table.</span></p><p><span>The document included three columns—Part No, Description, and Qty—and four rows, including the header. We specifically used an image-based PDF without embedded text to ensure that the module would exercise its OCR pipeline rather than relying on native text extraction.</span></p><p><span>To access the deployed API from a local computer, we used AWS Systems Manager port forwarding. This allowed us to open the application's Swagger UI without exposing its API publicly.</span></p><p><span>We submitted the PDF through the </span><code><span>POST /v1/extract</span></code><span> endpoint, selecting page zero and using the default extraction configuration.</span></p><p><span>The request completed successfully and returned HTTP 200 with an overall status of </span><code><span>ok</span></code><span>.</span></p>
Metric | Result
-- | --
Document | Synthetic scanned PDF
Pages processed | 1
Extraction route | OCR
HTTP status | 200
Recognized text values | 12 of 12
Layout candidates | 3
Total processing time | Approximately 66.8 seconds

<h3><span>5.3 Extraction Results and Limitations</span></h3><p><span>The module recognized all twelve expected text values and generated three possible interpretations of the document's table layout.</span></p><p><span>Two extraction strategies, </span><code><span>line_morphology</span></code><span> and </span><code><span>borderless_whitespace</span></code><span>, correctly reconstructed the original four-row, three-column table.</span></p><p><span>However, the highest-ranked candidate, generated using </span><code><span>bordered_contours</span></code><span>, incorrectly interpreted the table's orientation. Although the text recognition was successful, the layout selection process favored a candidate that did not preserve the original row and column organization.</span></p><p><span>This distinction is important because accurate text recognition alone does not guarantee that a bill of materials will be interpreted correctly. The relationships between part numbers, descriptions, and quantities must also remain intact.</span></p><p><span>The test demonstrated that our standalone OCR module could successfully process an image-based document and return structured extraction results from AWS. However, this was a controlled synthetic test rather than a comprehensive evaluation of real manufacturing documents. Additional testing is necessary to determine how reliably the module handles different BOM layouts, complex tables, and lower-quality scans.</span></p><h2><span>6. Lessons Learned and Future Deployment Work</span></h2><p><span>This deployment provided practical experience with moving a containerized application from local development into a cloud environment.</span></p><p><span>One of the most important lessons was the need to validate individual application components rather than relying exclusively on container health checks. Our initial PaddleOCR cache-permissions issue demonstrated that a running container does not necessarily indicate that all of its dependencies are functioning correctly.</span></p><p><span>We also learned the value of testing infrastructure separately from application functionality. Verifying ECR authentication, image retrieval, and Docker execution before testing OCR helped isolate deployment problems from application-specific problems.</span></p><p><span>The end-to-end extraction test reinforced another important consideration: evaluating OCR requires examining both text recognition and document structure. Although all expected values were recognized, the highest-ranked candidate did not preserve the correct table orientation. This provides a specific issue to investigate when improving the extraction pipeline.</span></p><p><span>Next semester, our deployment efforts will focus on releasing updated OCR versions, deploying the Semantic Anchoring module, and testing communication between the two services. We also plan to evaluate performance and reliability across more representative BOM documents.</span></p><p><span>The goal is to move from independently functioning modules toward a repeatable deployment process and a complete extraction workflow that can eventually be integrated with the larger application.</span></p>