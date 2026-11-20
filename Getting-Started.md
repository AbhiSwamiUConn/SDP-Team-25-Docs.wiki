<html>
<body>
<!--StartFragment--><h1><span>Getting Started</span></h1><h2><span>1. Overview</span></h2><p><span>Our project involves modularizing components from an existing proof-of-concept (POC) application. One of the components being extracted is the Optical Character Recognition (OCR) module, which processes PDF documents and returns structured information containing extracted text, table cells, and their locations within the document.</span></p><p><span>Rather than requiring the entire original application to run, the OCR module operates independently through a Python package, command-line interface, or HTTP API. This allows other applications and modules, such as Semantic Anchor, to use its results without depending on the original POC's database or user interface.</span></p><p><span>The instructions below explain how to obtain the repository, install dependencies, configure the OCR models, and run the module using Python or Docker. Docker is recommended for reproducing the containerized environment, while running Python directly is useful when modifying or testing the source code.</span></p><h2><span>2. Prerequisites</span></h2><p><span>Before setting up the module, several tools are required.</span></p>
Software | Purpose
-- | --
Git | Downloading and managing the project repository
Git LFS | Retrieving large files stored in the original project
Python 3.12 or later | Running the OCR module locally
Docker Desktop or Docker Engine | Building and running the container
Poppler | Rendering PDF documents for processing
Terminal or command-line interface | Running installation and testing commands

<p><span>The OCR module uses Python libraries such as PyMuPDF, OpenCV, PaddlePaddle, and PaddleOCR. These libraries support PDF processing, image manipulation, text detection, and recognition.</span></p><p><span>Docker simplifies the setup process by packaging these dependencies into an image. This helps reduce differences between development environments, particularly when team members use different operating systems.</span></p><p><span>The current Docker configuration targets Linux AMD64. Developers using Apple Silicon Macs should specify this platform when building the image to maintain compatibility with the intended deployment environment.</span></p><p><span>Docker Desktop must be running before executing the commands in the Docker setup section. On Windows, Docker should be configured to use Linux containers.</span></p><h2><span>3. Downloading the Repository</span></h2><p><span>The project repository is available to authorized team members at:</span></p><p><a href="https://github.com/Kaike-N/SDP-Team-25"><span>SDP-Team-25 GitHub Repository</span></a></p><p><span>To download the repository, open a terminal and run:</span></p><pre><code><span>git clone https://github.com/Kaike-N/SDP-Team-25.git
cd SDP-Team-25</span></code></pre><p><span>The repository contains both the original POC application and the modularized components developed by our team.</span></p><p><span>At the time of writing, the containerized OCR implementation is maintained on the </span><code><span>feat/ocr-module_Docker_Container</span></code><span> branch. The following commands switch to that branch:</span></p><pre><code><span>git fetch origin
git switch feat/ocr-module_Docker_Container</span></code></pre><p><span>If the branch is not available locally, it can be checked out using:</span></p><pre><code><span>git switch --track origin/feat/ocr-module_Docker_Container</span></code></pre><p><span>Because the original POC includes large files managed through Git LFS, run:</span></p><pre><code><span>git lfs install
git lfs pull</span></code></pre><p><span>Git LFS is important because large files may otherwise appear as pointer files rather than their actual contents.</span></p><p><span>Next, navigate to the OCR module directory:</span></p><pre><code><span>cd ocr_module</span></code></pre><p><span>This directory contains the source code, Dockerfile, configuration files, and documentation required to run the module.</span></p><p><span>The main implementation is located in </span><code><span>src/ocr_extract/</span></code><span>, while </span><code><span>pyproject.toml</span></code><span> defines the Python package and dependencies. The </span><code><span>docker/</span></code><span> directory contains configuration and model-checksum information.</span></p><h2><span>4. Setting Up the Python Environment</span></h2><p><span>Developers who want to modify the extraction code can run the OCR module directly using Python.</span></p><p><span>First, create a virtual environment from the </span><code><span>ocr_module</span></code><span> directory:</span></p><pre><code><span>python3.12 -m venv .venv</span></code></pre><p><span>On macOS or Linux, activate the environment using:</span></p><pre><code><span>source .venv/bin/activate</span></code></pre><p><span>A virtual environment isolates the project's Python dependencies from other installed packages, helping prevent conflicts between projects.</span></p><p><span>Next, install the module and its API and development dependencies:</span></p><pre><code><span>python -m pip install -e ".[dev,api]"</span></code></pre><p><span>The editable installation allows changes made to the source code to be used without reinstalling the package after each modification.</span></p><p><span>To enable PaddleOCR recognition, install the CPU-based PaddlePaddle runtime and the OCR dependencies:</span></p><pre><code><span>python -m pip install paddlepaddle==3.3.0 \
  -i https://www.paddlepaddle.org.cn/packages/stable/cpu/

python -m pip install -e ".[paddle]"</span></code></pre><p><span>PDF rendering also requires Poppler. On macOS, it can be installed using </span><code><span>brew install poppler</span></code><span>. On Ubuntu, use </span><code><span>sudo apt-get install poppler-utils</span></code><span>.</span></p><p><span>Once installation is complete, verify that the module can be imported:</span></p><pre><code><span>python -c "import ocr_extract; print('Import successful')"</span></code></pre><p><span>A successful import indicates that the Python package is available, although it does not verify that the OCR models are working.</span></p><h2><span>5. Preparing and Building the Docker Image</span></h2><p><span>Docker provides an alternative to manually installing the module's Python dependencies. The Dockerfile defines the environment, installs the required libraries, copies the application files, and configures the OCR service.</span></p><p><span>The container requires two OCR models: </span><code><span>PP-OCRv5_server_det</span></code><span> for text detection and </span><code><span>en_PP-OCRv5_mobile_rec</span></code><span> for English text recognition.</span></p><p><span>Each model requires three runtime files: </span><code><span>inference.json</span></code><span>, </span><code><span>inference.pdiparams</span></code><span>, and </span><code><span>inference.yml</span></code><span>.</span></p><p><span>These model files must be obtained from the approved project assets. They may not be included in a fresh clone because the local model directory is excluded from Git tracking.</span></p><p><span>For the Dockerfile version currently committed to the containerization branch, place the model files under:</span></p><pre><code><span>ocr_module/models/
  PP-OCRv5_server_det/
  en_PP-OCRv5_mobile_rec/</span></code></pre><p><span>Each directory must contain its three required runtime files.</span></p><p><span>From the </span><code><span>ocr_module</span></code><span> directory, build the image:</span></p><pre><code><span>docker build --platform linux/amd64 \
  -t ocr-module:local .</span></code></pre><p><span>Some development versions instead reference </span><code><span>COPY --from=ocr-models</span></code><span> in the Dockerfile. These require a named build context pointing to the directory containing the models:</span></p><pre><code><span>docker build --platform linux/amd64 \
  --build-context ocr-models=/path/to/ocr-models \
  -t ocr-module:local .</span></code></pre><p><span>Only use the command corresponding to the checked-out Dockerfile. The provided model files are checked against stored SHA-256 hashes during the build to help ensure their integrity.</span></p><p><span>Once the build completes successfully, verify that the image exists:</span></p><pre><code><span>docker images ocr-module</span></code></pre><h2><span>6. Running and Verifying the OCR Module</span></h2><p><span>After building the Docker image, launch the OCR service:</span></p><pre><code><span>docker run -d \
  --name ocr-module-local \
  --platform linux/amd64 \
  -p 127.0.0.1:8000:8000 \
  ocr-module:local</span></code></pre><p><span>This command starts the container and makes its API accessible on port 8000 of the local computer. The connection is bound to </span><code><span>127.0.0.1</span></code><span> to avoid exposing the service to other computers on the network.</span></p><p><span>Verify that the container is running:</span></p><pre><code><span>docker ps</span></code></pre><p><span>The Docker container starts a FastAPI application using Uvicorn. To inspect the startup logs, run:</span></p><pre><code><span>docker logs ocr-module-local</span></code></pre><p><span>The module provides a health endpoint that can be used to confirm that the application is responding:</span></p><pre><code><span>curl http://127.0.0.1:8000/health</span></code></pre><p><span>A successful response should return:</span></p><pre><code><span>{"status":"ok"}</span></code></pre><p><span>This confirms that the API is functioning, but it does not necessarily mean that document extraction is accurate or that the OCR models have initialized.</span></p><p><span>To test extraction, send a synthetic or otherwise approved sample PDF to the API:</span></p><pre><code><span>curl -F "file=@sample.pdf" \
  -F "pages=0" \
  http://127.0.0.1:8000/v1/extract \
  -o result.json</span></code></pre><p><span>The response is saved as </span><code><span>result.json</span></code><span>. The </span><code><span>pages=0</span></code><span> parameter selects the first page because the API uses zero-based page numbering.</span></p><p><span>The output contains document information, processing status, detected table candidates, extracted cell text, and bounding-box coordinates. These results should be checked against the original document rather than assuming that a successful response guarantees accurate extraction.</span></p><h2><span>7. Troubleshooting and Next Steps</span></h2><p><span>Several issues encountered during development may also affect future installations.</span></p><p><span>A common problem is missing OCR model files. If Docker reports that model files cannot be found, verify their locations and confirm that the files are complete rather than Git LFS pointers.</span></p><p><span>Another issue occurs when the Dockerfile references a named model build context without supplying it in the build command. In that case, Docker may incorrectly attempt to download an image named </span><code><span>ocr-models</span></code><span>. Using the appropriate </span><code><span>--build-context</span></code><span> argument resolves this configuration issue.</span></p><p><span>We also encountered a PaddleOCR permission error involving </span><code><span>/home/ocr/.cache/paddle</span></code><span>. This occurred because the container's non-root user lacked permission to create a required cache directory. The Dockerfile should create the directory and assign it to the OCR user before the </span><code><span>USER ocr</span></code><span> instruction.</span></p><p><span>If the API responds but recognition fails, check the Docker logs and confirm that the OCR model files and configuration are correct. A health check verifies application availability, not extraction accuracy.</span></p><p><span>To stop the container, run:</span></p><pre><code><span>docker stop ocr-module-local</span></code></pre><p><span>It can be restarted later using </span><code><span>docker start ocr-module-local</span></code><span>.</span></p><p><span>Once the module is running successfully, developers can begin testing document extraction, modifying configuration parameters, or integrating its JSON output with downstream modules. The separate project documentation covers system design, evaluation methods, and AWS deployment.</span></p><p><span>For more detailed technical information, refer to </span><code><span>ocr_module/README.md</span></code><span> and </span><code><span>ocr_module/docs/DOCKER.md</span></code><span> in the project repository.</span></p><!--EndFragment-->
</body>
</html># Getting Started

## 1. Overview

Our project involves modularizing components from an existing proof-of-concept (POC) application. One of the components being extracted is the Optical Character Recognition (OCR) module, which processes PDF documents and returns structured information containing extracted text, table cells, and their locations within the document.

Rather than requiring the entire original application to run, the OCR module operates independently through a Python package, command-line interface, or HTTP API. This allows other applications and modules, such as Semantic Anchor, to use its results without depending on the original POC's database or user interface.

The instructions below explain how to obtain the repository, install dependencies, configure the OCR models, and run the module using Python or Docker. Docker is recommended for reproducing the containerized environment, while running Python directly is useful when modifying or testing the source code.

## 2. Prerequisites

Before setting up the module, several tools are required.

| Software                           | Purpose                                               |
| ---------------------------------- | ----------------------------------------------------- |
| Git                                | Downloading and managing the project repository       |
| Git LFS                            | Retrieving large files stored in the original project |
| Python 3.12 or later               | Running the OCR module locally                        |
| Docker Desktop or Docker Engine    | Building and running the container                    |
| Poppler                            | Rendering PDF documents for processing                |
| Terminal or command-line interface | Running installation and testing commands             |

The OCR module uses Python libraries such as PyMuPDF, OpenCV, PaddlePaddle, and PaddleOCR. These libraries support PDF processing, image manipulation, text detection, and recognition.

Docker simplifies the setup process by packaging these dependencies into an image. This helps reduce differences between development environments, particularly when team members use different operating systems.

The current Docker configuration targets Linux AMD64. Developers using Apple Silicon Macs should specify this platform when building the image to maintain compatibility with the intended deployment environment.

Docker Desktop must be running before executing the commands in the Docker setup section. On Windows, Docker should be configured to use Linux containers.

## 3. Downloading the Repository

The project repository is available to authorized team members at:

[[SDP-Team-25 GitHub Repository](https://github.com/Kaike-N/SDP-Team-25)](https://github.com/Kaike-N/SDP-Team-25)

To download the repository, open a terminal and run:

```bash
git clone https://github.com/Kaike-N/SDP-Team-25.git
cd SDP-Team-25
```

The repository contains both the original POC application and the modularized components developed by our team.

At the time of writing, the containerized OCR implementation is maintained on the `feat/ocr-module_Docker_Container` branch. The following commands switch to that branch:

```bash
git fetch origin
git switch feat/ocr-module_Docker_Container
```

If the branch is not available locally, it can be checked out using:

```bash
git switch --track origin/feat/ocr-module_Docker_Container
```

Because the original POC includes large files managed through Git LFS, run:

```bash
git lfs install
git lfs pull
```

Git LFS is important because large files may otherwise appear as pointer files rather than their actual contents.

Next, navigate to the OCR module directory:

```bash
cd ocr_module
```

This directory contains the source code, Dockerfile, configuration files, and documentation required to run the module.

The main implementation is located in `src/ocr_extract/`, while `pyproject.toml` defines the Python package and dependencies. The `docker/` directory contains configuration and model-checksum information.

## 4. Setting Up the Python Environment

Developers who want to modify the extraction code can run the OCR module directly using Python.

First, create a virtual environment from the `ocr_module` directory:

```bash
python3.12 -m venv .venv
```

On macOS or Linux, activate the environment using:

```bash
source .venv/bin/activate
```

A virtual environment isolates the project's Python dependencies from other installed packages, helping prevent conflicts between projects.

Next, install the module and its API and development dependencies:

```bash
python -m pip install -e ".[dev,api]"
```

The editable installation allows changes made to the source code to be used without reinstalling the package after each modification.

To enable PaddleOCR recognition, install the CPU-based PaddlePaddle runtime and the OCR dependencies:

```bash
python -m pip install paddlepaddle==3.3.0 \
  -i https://www.paddlepaddle.org.cn/packages/stable/cpu/

python -m pip install -e ".[paddle]"
```

PDF rendering also requires Poppler. On macOS, it can be installed using `brew install poppler`. On Ubuntu, use `sudo apt-get install poppler-utils`.

Once installation is complete, verify that the module can be imported:

```bash
python -c "import ocr_extract; print('Import successful')"
```

A successful import indicates that the Python package is available, although it does not verify that the OCR models are working.

## 5. Preparing and Building the Docker Image

Docker provides an alternative to manually installing the module's Python dependencies. The Dockerfile defines the environment, installs the required libraries, copies the application files, and configures the OCR service.

The container requires two OCR models: `PP-OCRv5_server_det` for text detection and `en_PP-OCRv5_mobile_rec` for English text recognition.

Each model requires three runtime files: `inference.json`, `inference.pdiparams`, and `inference.yml`.

These model files must be obtained from the approved project assets. They may not be included in a fresh clone because the local model directory is excluded from Git tracking.

For the Dockerfile version currently committed to the containerization branch, place the model files under:

```text
ocr_module/models/
  PP-OCRv5_server_det/
  en_PP-OCRv5_mobile_rec/
```

Each directory must contain its three required runtime files.

From the `ocr_module` directory, build the image:

```bash
docker build --platform linux/amd64 \
  -t ocr-module:local .
```

Some development versions instead reference `COPY --from=ocr-models` in the Dockerfile. These require a named build context pointing to the directory containing the models:

```bash
docker build --platform linux/amd64 \
  --build-context ocr-models=/path/to/ocr-models \
  -t ocr-module:local .
```

Only use the command corresponding to the checked-out Dockerfile. The provided model files are checked against stored SHA-256 hashes during the build to help ensure their integrity.

Once the build completes successfully, verify that the image exists:

```bash
docker images ocr-module
```

## 6. Running and Verifying the OCR Module

After building the Docker image, launch the OCR service:

```bash
docker run -d \
  --name ocr-module-local \
  --platform linux/amd64 \
  -p 127.0.0.1:8000:8000 \
  ocr-module:local
```

This command starts the container and makes its API accessible on port 8000 of the local computer. The connection is bound to `127.0.0.1` to avoid exposing the service to other computers on the network.

Verify that the container is running:

```bash
docker ps
```

The Docker container starts a FastAPI application using Uvicorn. To inspect the startup logs, run:

```bash
docker logs ocr-module-local
```

The module provides a health endpoint that can be used to confirm that the application is responding:

```bash
curl http://127.0.0.1:8000/health
```

A successful response should return:

```json
{"status":"ok"}
```

This confirms that the API is functioning, but it does not necessarily mean that document extraction is accurate or that the OCR models have initialized.

To test extraction, send a synthetic or otherwise approved sample PDF to the API:

```bash
curl -F "file=@sample.pdf" \
  -F "pages=0" \
  http://127.0.0.1:8000/v1/extract \
  -o result.json
```

The response is saved as `result.json`. The `pages=0` parameter selects the first page because the API uses zero-based page numbering.

The output contains document information, processing status, detected table candidates, extracted cell text, and bounding-box coordinates. These results should be checked against the original document rather than assuming that a successful response guarantees accurate extraction.

## 7. Troubleshooting and Next Steps

Several issues encountered during development may also affect future installations.

A common problem is missing OCR model files. If Docker reports that model files cannot be found, verify their locations and confirm that the files are complete rather than Git LFS pointers.

Another issue occurs when the Dockerfile references a named model build context without supplying it in the build command. In that case, Docker may incorrectly attempt to download an image named `ocr-models`. Using the appropriate `--build-context` argument resolves this configuration issue.

We also encountered a PaddleOCR permission error involving `/home/ocr/.cache/paddle`. This occurred because the container's non-root user lacked permission to create a required cache directory. The Dockerfile should create the directory and assign it to the OCR user before the `USER ocr` instruction.

If the API responds but recognition fails, check the Docker logs and confirm that the OCR model files and configuration are correct. A health check verifies application availability, not extraction accuracy.

To stop the container, run:

```bash
docker stop ocr-module-local
```

It can be restarted later using `docker start ocr-module-local`.

Once the module is running successfully, developers can begin testing document extraction, modifying configuration parameters, or integrating its JSON output with downstream modules. The separate project documentation covers system design, evaluation methods, and AWS deployment.

For more detailed technical information, refer to `ocr_module/README.md` and `ocr_module/docs/DOCKER.md` in the project repository.