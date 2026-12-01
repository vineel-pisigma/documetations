
# Work Summary
## Smishing Detection Project

**Name:** K. Vineel

---

# 1. Smishing Dataset Research and Master Dataset Creation

### Work Completed

- Researched and collected smishing and legitimate message datasets from multiple sources.
- Combined the collected datasets into a master dataset.
- Reviewed inconsistencies and resolved label conflicts to improve dataset quality.

**Repository:**  
https://github.com/vineel-pisigma/SmishingDatasets

---

# 2. Smizzer Application Analysis

### Work Completed

- Downloaded and configured the Smizzer application locally.
- Explored the project structure and system architecture.
- Analysed the existing application workflow.
- Studied how different components interact within the application.

---

# 3. AI Integration Research and Implementation

### Work Completed

- Researched different approaches for integrating AI capabilities into the application.
- Explored suitable models and integration methods.
- Implemented and documented the research findings.

**Repository:**  
https://github.com/vineel-pisigma/ai-integration-workspace

**Documentation:**  
https://github.com/vineel-pisigma/documetations/blob/main/documentation.md

---

# 4. Package and Dependency Updates

### Work Completed

- Updated project packages and dependencies to improve compatibility with the latest development environment.
- Reviewed dependency-related issues.
- Applied the required changes.

**Commit:**  
https://github.com/pisigma-dev/Smishing-Detector/commit/86f082e46f156d7cbc054733fdcd9d0f49e9db5b

---

# 5. Parsing Feature Analysis

### Work Completed

- Analysed the existing parsing workflow and text extraction process.
- Reviewed the OCR preprocessing pipeline.
- Identified reliability issues in the existing implementation.
- Documented the findings and potential improvements.

**Documentation:**  
https://github.com/vineel-pisigma/documetations/blob/main/25-nov-26/documentation.md

---

# 6. OCR Improvement and Text Correction Changes

### Work Completed

- Investigated issues in the OCR text preprocessing workflow.
- Identified problematic text correction logic that could modify genuine message content.
- Removed the unreliable correction logic to preserve the original extracted text.
- Worked on migrating the OCR implementation to PaddleOCR.

**Documentation:**  
https://github.com/vineel-pisigma/documetations/blob/main/26-nov-26/documentation.md

---

# 7. Model Evaluation and Label Conflict Resolution

Work Completed

Evaluated the detection model using previously created datasets.

Tested the model with sample datasets to verify its classification behaviour.

Identified inconsistent label assignments in the evaluation code and corrected them.

Standardized the binary classification mapping used for evaluation:

Phishing: 1

Legitimate: 0

Spam: 0 (mapped to the legitimate class because the dataset did not provide a separate spam label).

Evaluation Repository:
https://github.com/vineel-pisigma/model_evalution

# 8. Cache Investigation and Database Cleanup

Issue Identified

After correcting the label conflicts in the code, the evaluation results remained unchanged.

Further investigation revealed that previously generated results were being returned from cache instead of reflecting the updated implementation.

Work Completed

Identified stale cached results as the reason for the unchanged output.

Cleaned the relevant database records and cache data.

Re-ran the evaluation to verify the updated results.

Confirmed that the corrected results were being reflected after the cleanup.

Commit:
https://github.com/pisigma-dev/Smishing-Detector/commit/d3efe2284ea88b9f1c7783e1851a3dc77dfc72aa




