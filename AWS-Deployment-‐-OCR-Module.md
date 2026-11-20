# AWS Infrastructure Setup — Anderson Da Silva

## Overview

Before deploying the OCR module to Amazon Web Services (AWS), our team configured three services to support the containerized application. Amazon Elastic Compute Cloud (EC2) provides the virtual machine that runs the application. Amazon Elastic Container Registry (ECR) stores the Docker image in a private repository. AWS Identity and Access Management (IAM) controls which resources the instance can access.

We used a personal AWS account for the first deployment to demonstrate the infrastructure workflow. Following sponsor feedback, the team plans to continue development in a UConn-managed AWS account. The configuration below serves as a reference for recreating the environment in that account.

## EC2 Instance Configuration

For the initial deployment, we created an EC2 instance named `team25-ocr-test` in the `us-east-2` (Ohio) region. We selected Amazon Linux 2023 with an x86-64 architecture to match the OCR Docker image, which we built for `linux/amd64`. Docker runs on the host, while the image packages the OCR application and its dependencies.

| Setting | Configuration |
| --- | --- |
| Instance name | `team25-ocr-test` |
| Operating system | Amazon Linux 2023 |
| Architecture | x86-64 |
| Instance type | `m7i-flex.large` |
| Memory | 8 GiB |
| Storage | 40 GiB gp3 EBS volume |
| Region | `us-east-2` (Ohio) |
| Remote access | AWS Systems Manager Session Manager |

We selected the instance with the memory requirements of PaddleOCR and its supporting libraries in mind. When moving to the UConn-managed account, the team should measure peak memory use, disk use, and processing time during actual BOM extraction. Those measurements will help determine whether to keep the same instance type and storage allocation.

## IAM Roles and Permissions

We created an IAM role named `team25-ocr-ec2-role` and assigned it to the EC2 instance through an instance profile. This allowed the instance to use AWS services through its role without requiring anyone to store long-lived AWS access keys on the server or in the application's configuration files.

The role included two AWS-managed policies.

| IAM policy | Purpose |
| --- | --- |
| `AmazonSSMManagedInstanceCore` | Allows the instance to communicate with AWS Systems Manager for remote management. |
| `AmazonEC2ContainerRegistryPullOnly` | Allows the instance to authenticate to ECR and download container images. |

The EC2 instance needs to pull images to run the application. An authorized developer or deployment identity handles publishing new images to ECR. Keeping those responsibilities separate allows the instance to retrieve the OCR image without giving it permission to upload images or delete repository contents.

## Networking and Security Groups

We launched the instance in a default subnet within the account's default Virtual Private Cloud (VPC). The subnet provided outbound internet connectivity, and the instance had a public IPv4 address. This setup allowed the instance to reach AWS services and download dependencies during the initial test.

We created a dedicated security group named `team25-ocr-sg` with no inbound rules. Outbound connectivity remained available so the instance could communicate with ECR and Systems Manager. With no inbound rule for SSH, port `22` remained closed to incoming internet connections.

We also configured Docker to bind the OCR container's published port to `127.0.0.1` on the EC2 host. This allowed us to test the API from a terminal session on the instance while keeping it off the public network. If other modules need to call the API from outside the instance, the team will need to determine how those modules should reach it, such as through a private network connection or an internal service endpoint.

## Accessing EC2 Through Session Manager

We used AWS Systems Manager Session Manager to open a terminal on the instance. This allowed authorized team members to manage the server through the AWS console without distributing SSH keys or opening an inbound SSH port.

To open a session:

1. Open the **EC2** console and select the `us-east-2` region.
2. Choose **Instances** and select the running `team25-ocr-test` instance.
3. Choose **Connect**.
4. Open the **Session Manager** tab and choose **Connect** to start a terminal session.

### Installing and Verifying Docker

During the initial deployment, we installed Docker on the Amazon Linux 2023 instance and enabled it as a system service.

```bash
sudo dnf install -y docker
sudo systemctl enable --now docker
```

We then verified the installation and checked that the Docker service was responding.

```bash
sudo docker --version
sudo docker ps
```

The first command displays the installed Docker version. The second lists running containers. On a new instance, `sudo docker ps` can return an empty table because no containers have started yet. If it returns the table successfully, the Docker client has reached the running service.

## Infrastructure Verification and Future Considerations

### Verifying the Infrastructure with Nginx

Before deploying the OCR application, we tested the infrastructure with a standard Nginx image stored in the private ECR repository. From the EC2 instance, we authenticated to ECR using the assigned IAM role, pulled the image, started the container, and confirmed that it served an HTTP response.

Using Nginx gave us a way to verify the deployment one piece at a time. Once the instance could retrieve a private image and serve a response from a running container, we had a working reference for troubleshooting the OCR deployment. For example, if the OCR container started but failed while loading a model, we could investigate the model files and permissions with the ECR image pull and basic Docker setup already verified.

### Moving to the UConn-Managed AWS Account

The personal-account deployment established a reference configuration for the next stage of the project. When recreating it in the UConn-managed account, the team should review:

- **Network access.** Determine which applications need to reach the OCR API and how they will connect privately.
- **Resource use.** Measure memory consumption, disk use, and processing time with representative BOM documents.
- **Operating costs.** Use the workload measurements to evaluate the instance size, storage allocation, and how long the instance needs to run.
- **Reproducibility.** Record the configuration used in the UConn account so future team members can recreate and verify the environment.

Once the infrastructure is in place, the remaining deployment steps are to publish the OCR image to ECR, start the application container on EC2, and verify its functionality with a document extraction request. The following section covers those procedures.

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