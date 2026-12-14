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

## 5. Deployment Verification

After starting the OCR container, we needed to confirm that the application was accessible and functioning.

We first tested the health endpoint:

```bash
curl http://127.0.0.1:8000/health
```

The endpoint returned:

```json
{"status":"ok"}
```

Docker also reported that the container was healthy. These results confirmed that the API could start successfully and respond to HTTP requests within the AWS environment.

However, this test only verified the application server. It did not confirm that the PaddleOCR detection and recognition models were able to initialize.

To check the OCR runtime separately, we executed a Python command inside the container that created the OCR engine and initialized its models.

The first attempt failed with a permission error involving `/home/ocr/.cache/paddle`. The container runs as a non-root user, and PaddlePaddle attempted to create a cache directory that the user did not have permission to access.

We resolved the immediate issue by creating the required directory and assigning ownership to the OCR user:

```bash
sudo docker exec -u 0 team25-ocr sh -c \
  'mkdir -p /home/ocr/.cache/paddle && \
   chown -R 10001:10001 /home/ocr/.cache'
```

After applying this correction, the PaddleOCR models initialized successfully.

This demonstrated that the module's OCR dependencies and model files could load within our AWS deployment. However, actual PDF extraction was not tested on EC2 during this deployment session, so the results should not be interpreted as proof of extraction accuracy.

## 6. Lessons Learned and Future Deployment Work

This deployment helped us understand the difference between running an application locally and preparing it for a cloud environment.

One important lesson was that successful container startup does not necessarily mean every application component is functional. Although the OCR API initially passed its health check, the model initialization test revealed an additional file-permissions problem.

We also learned the importance of separating infrastructure testing from application testing. Using a basic Nginx container first helped confirm that our ECR and EC2 configuration was correct before introducing the additional complexity of the OCR runtime.

The cache-permissions issue also demonstrated why changes made manually inside a running container should be incorporated into the Dockerfile. Otherwise, the same problem can return when the container is recreated. We updated the local Dockerfile to address this issue, but rebuilding and deploying the corrected image remained a follow-up task.

Moving forward, our deployment work should be reproduced in the UConn-managed AWS environment preferred by our sponsor. Additional steps include validating PDF extraction using approved test documents, confirming that all required model files are included in the deployment, and improving the process for rebuilding and releasing updated images.

The initial deployment established that the standalone OCR module could be stored in ECR, run on EC2, and initialize its OCR models. Future testing will determine whether the deployed module produces accurate extraction results and can reliably support integration with Semantic Anchor.