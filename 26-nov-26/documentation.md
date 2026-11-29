# OCR Improvement: Text Correction Removal and PaddleOCR Migration

## 1. Removal of Text Correction

**Change:** Removed the text correction functionality from the OCR preprocessing workflow.

**Reason:**
- Text correction could modify genuine message content based on assumptions about OCR mistakes.
- This could unintentionally change URLs, spelling, punctuation, and other message details.
- For smishing detection, preserving the original extracted content is important because even small changes to URLs and suspicious keywords can affect detection.

**Commit:** [Removed Text Correction](https://github.com/pisigma-dev/Smishing-Detector/commit/fb073bfee3882f4bdc63b55a859f588a81fdd382#diff-d1f849c1dee76701a30ecf5d180c0cddd4139eaa50659174b09a499f6d78b6bc)

## 2. OCR Extraction Issue Before Model Migration

The existing OCR output had recognition and formatting issues, particularly with URLs and special characters.

### Actual text in the screenshot

```text
https://seliconsced/not/an
URGENT ACTION REQUIRD!
Your acount is COMPROMISED!
Click this link NOW to VERIFY your deatils tresails, and funds! htp:///bit.ly/totally-not-a-scam
Your faimly is counting on you!
We also have a FREE GIFT for you!
Act NOW or lose EVERYTHING!
```

### Previous OCR output

```text
22.01
https [Iseliconsced/notlan
URGENT ACTION REQUIRD! Your acount is COMPROMISED! Click this link NOW to VERIFY your deatils tresails, and funds! htp Ilbit lyltotally-not-a-scam
Your faimly is counting on youl We also have a FREE GIFT for youl Act NOW or lose EVERYTHING!
```

### Identified issues

- URL characters such as `:`, `/`, and `.` were not consistently recognized.
- URL formatting was distorted, affecting subsequent URL extraction.
- Text from multiple lines was sometimes combined.
- Special characters and punctuation were incorrectly recognized or omitted.

These issues motivated the evaluation and selection of an alternative OCR engine.

## 3. Selection of Alternative OCR Model

**Selected model:** PaddleOCR PP-OCRv5 Mobile (English)

PaddleOCR was integrated as an alternative to EasyOCR to improve screenshot text extraction while retaining the existing OCR service interface.

### Model configuration

| Component | Configuration |
|---|---|
| OCR framework | PaddleOCR 3.7.0 |
| Deep learning runtime | PaddlePaddle 3.2.0 (CPU) |
| Model version | PP-OCRv5 |
| Text detection model | `PP-OCRv5_mobile_det` |
| Text recognition model | `en_PP-OCRv5_mobile_rec` |
| Execution device | CPU (`device="cpu"`) |
| Deployment | Docker container (`smishing-docling`) |
| Port | 8001 |
| Extraction API | `POST /extract-text` |
| Health check | `GET /health` |

### Disabled components

The following optional components were disabled:

- Document orientation classification
- Document unwarping
- Text-line orientation classification

These components were not required for the initial screenshot-based English OCR workflow. Disabling them reduces unnecessary processing.

## 4. Docker Integration and Architecture

PaddleOCR was integrated inside the existing OCR Docker service instead of moving OCR processing into the main FastAPI backend.

### Processing workflow

```text
Screenshot Upload
       |
       v
Existing FastAPI Backend
       |
       v
Dockerized PaddleOCR Service
       |
       |-- PP-OCRv5 Mobile Detection
       |       |
       |       v
       |   Text Region Detection
       |
       |-- English Mobile Recognition
       |       |
       |       v
       |   Text Recognition
       |
       v
Extracted Text
       |
       v
Existing FastAPI Smishing Detection Pipeline
       |
       v
URL Extraction and Smishing Analysis
```

### API compatibility

The existing OCR service interface was retained:

- Service name: `docling`
- Container name: `smishing-docling`
- Port: `8001`
- Endpoint: `POST /extract-text`
- Response format:

```json
{
  "success": true,
  "text": "Extracted text from the screenshot"
}
```

This allows the backend to communicate with the new OCR engine without changing the existing service integration contract.

## 5. Extraction Results After PaddleOCR Integration

The same screenshot was tested using the new PaddleOCR implementation.

### Actual text in the screenshot

```text
https://seliconsced/not/an
URGENT ACTION REQUIRD!
Your acount is COMPROMISED!
Click this link NOW to VERIFY your deatils tresails, and funds! htp:///bit.ly/totally-not-a-scam
Your faimly is counting on you!
We also have a FREE GIFT for you!
Act NOW or lose EVERYTHING!
```

### PaddleOCR output

```text
https://seliconsced/not/an
URGENT ACTION REQUIRD!
Your acount is COMPROMISED!
Click this link NOW to VERIFY your deatils tresails, and funds! htp:///bit.ly/totally-not-a-scam
Your faimly is counting on you!
We also have a FREE GIFT for you!
Act NOW or lose EVERYTHING!
```

### Observations

- The extracted text preserves the line-by-line structure of the screenshot.
- The URL punctuation and special characters are retained in this test.
- The extracted output matches the supplied screenshot text.
- The text correction stage is no longer used to modify the OCR output.

**Note:** This is a successful result for the tested screenshot. Further testing with different screenshot resolutions, fonts, backgrounds, and URL formats is required before concluding that recognition accuracy has improved across all inputs.

## 6. Code Changes

**PaddleOCR integration commit:**

[Replace OCR engine with PaddleOCR PP-OCRv5 Mobile](https://github.com/pisigma-dev/Smishing-Detector/commit/dc1390196929c82c47f2dac6b009a85e67f6842d#diff-47b90d1992266e7fa33f5d3c6e9593d417671628e9abf9bd5d5c48cf1a2b407c)

The changes cover the OCR Docker image and the OCR service implementation.

## 7. Conclusion

The OCR preprocessing workflow was updated by removing text correction, which could unintentionally alter genuine message content. EasyOCR was replaced with Dockerized PaddleOCR PP-OCRv5 Mobile using CPU-based English text detection and recognition.

The existing OCR API contract and backend integration were retained. In the tested screenshot, PaddleOCR successfully extracted the text while preserving line breaks and URL punctuation.

## Next Steps
1. Improve the Smishing Analysis Pipeline
- Review the complete detection workflow, from OCR text extraction to final smishing classification.
- Verify URL extraction, URL analysis, text preprocessing, and model prediction.
- Fix issues affecting detection accuracy and ensure the original message content is preserved.
2. Model Evaluation
- Evaluate the model using a test dataset containing both smishing and legitimate messages.
- Measure accuracy, precision, recall, and F1-score.
- Analyze false positives and false negatives.
- Identify areas for model improvement.