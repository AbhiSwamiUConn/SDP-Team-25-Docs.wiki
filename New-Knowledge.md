# New Knowledge

Each team member describes the tools and skills they learned on this project, how they learned them, and the resources that helped. Sections are owned individually (see Documentation Ownership).

**Jump to:** [Divya](#divya) · [Someone else](#member-b) · [Someone else2](#member-c)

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

### Testing with pytest

I learned to write fixtures that generate synthetic PDFs with known tables, so tests never need confidential TE data, and to use a fake OCR engine so the suite runs in seconds without PaddleOCR installed.

- pytest documentation, "How to use fixtures": https://docs.pytest.org/en/stable/how-to/fixtures.html
