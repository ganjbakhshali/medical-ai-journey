# Progress Log

[Home](README.md) · [Roadmap](ROADMAP.md)

I use this log to track what I can explain, implement and verify. I add an entry when I reach a milestone, resolve a problem or change an experiment based on evidence.

## Current focus

**Month 1 · Deep Learning with TensorFlow & Keras · Prerequisites**

I’m working through the first chapter. My next step is to finish the prerequisites and identify which concepts need a hands-on check in NumPy or PyTorch.

## Month 1 — Foundations

### 01 — Setting up the learning plan

**Completed**

- Wrote the six-month plan in `Medical-AI-Roadmap-v1.0.docx`.
- Created the local `medical-ai-journey` repository and directory structure.
- Started the deep learning course.

**Decision:** I’ll follow the course in TensorFlow/Keras and use PyTorch for independent exercises. This lets me check whether I understand the underlying operation without relying on the course implementation.

**Next milestone:** Finish the prerequisites chapter, explain the key ideas without notes and complete one focused exercise with a checkable result.


### Deep Learning Course — ML Fundamentals

- Reviewed KNN classification and regression.
- Practiced Iris and Persian handwritten digit classification.
- Reviewed image data types and uint8 overflow.
- Explored stratified data splitting.
- Reviewed the effect of K on model generalization.
- Studied R² score interpretation.

Key Takeaways:
- Prevent data leakage during preprocessing.
- Use validation data for hyperparameter selection.
- Apply patient-level splitting in medical imaging.

### Deep Learning Course — Introduction Completed

- Reviewed generalization, overfitting and underfitting.
- Studied linear regression and feature engineering.
- Reviewed L1 and L2 vector norms.
- Studied Ridge, Lasso and Elastic Net regularization.
- Analyzed learning curves and model complexity.
- Reviewed multiclass classification using One-vs-Rest.
- Explored linear SVM decision boundaries.

Key Takeaways:
- Regularization controls model complexity.
- L1 promotes sparsity, while L2 encourages smaller weights.
- L2 regularization commonly uses the squared L2 norm.
- Regularization strength should be tuned using validation data.
- Multiclass decision scores are not necessarily probabilities.

Status: Introduction completed.
Next: Fundamentals of Artificial Neural Networks.


<!-- Copy this template above the previous entry when a new milestone is reached.

### YYYY-MM-DD — Milestone title

**Question:** What was I trying to understand or test?

**Work:** What did I implement, read or change? Link to the relevant file.

**Evidence:** What check, result or example supports my conclusion?

**Lesson:** What surprised me, failed or remains uncertain?

**Next step:** What is the smallest useful follow-up?

-->
