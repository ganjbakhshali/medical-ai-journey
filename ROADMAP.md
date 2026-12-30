# Medical AI Roadmap

[Home](README.md) · [Progress log](PROGRESS.md)

Based on *Medical AI Roadmap v1.0*. The six months below are planning estimates. I’ll adjust the pace after the first course chapters and prioritize a well-documented experiment over starting another topic.

**Core track:** medical computer vision in PyTorch. The courses guide the sequence; deployment, paper reading and model reviews support the projects.

## Month 1 — Deep learning foundations and PyTorch

**Course:** `courses/01-deep-learning/` · TensorFlow and Keras

- Review NumPy, vectorized KNN, linear and logistic regression, activations, backpropagation, optimizers, CNNs and regularization.
- Practice tensor shapes, broadcasting and autograd. Compare a manual gradient with PyTorch’s result.
- Build a training loop with `nn.Module`, `Dataset` and `DataLoader`. Track memory use, random seeds and checkpoints.
- Compare X-ray, CT, MRI and ultrasound; distinguish classification, detection and segmentation. Explore DICOM basics.

**Deliverable:** A small medical image classifier, potentially using MedMNIST. Document the split and metrics, save a checkpoint and run inference from a fresh process.

## Month 2 — Medical computer vision and segmentation

**Course:** Continue `courses/01-deep-learning/`

- Study deep CNN families, transfer learning, fine-tuning, localization, autoencoders, augmentation and U-Net. Implement selected models rather than every architecture.
- Explore DICOM and NIfTI, CT Hounsfield units, windowing and modality-specific normalization.
- Check for leakage across patients where identifiers are available. Document any limits on verification.
- Relate Dice and IoU to mask quality; revisit sensitivity, specificity, ROC-AUC and PR-AUC for classification.

**Deliverable:** Train a 2D U-Net on one task, such as retinal vessel or lung segmentation. Inspect poor predictions alongside good ones. If time permits, serve the model through FastAPI and verify that its masks match local inference.

## Month 3 — From attention to vision transformers

**Course:** `courses/02-llm/`

- Study tokenization, embeddings, self-attention, multi-head attention, positional encoding, encoders and decoders.
- Connect tokens to image patches in ViT. Explore Swin, DINOv2, SAM, MedSAM and MONAI selectively.
- Where useful, compare PyTorch and ONNX Runtime outputs, latency and memory use before exploring quantization.

**Deliverable:** Compare a CNN and a ViT on the same medical imaging task using the same splits and metrics. Record pretraining and compute differences. An alternative is to evaluate a pretrained MedSAM model without fine-tuning.

## Month 4 — Multimodal embeddings and retrieval

**Courses:** Selected topics from `courses/02-llm/`, then `courses/03-vlm/`

- Review PEFT, LoRA, QLoRA, quantization, distillation and retrieval-augmented generation as needed.
- Study CLIP and SigLIP, contrastive objectives, image and text encoders, and zero-shot classification. Review medical variants such as BiomedCLIP.

**Deliverable:** Build a text-to-image or image-to-image retrieval prototype. Define relevance, inspect top-ranked errors and report Recall@K if relevance labels support it. Optionally containerize an existing FastAPI service.

## Month 5 — Medical vision-language models

**Course:** Continue `courses/03-vlm/`

- Explore captioning, visual question answering, multimodal retrieval, fine-tuning and evaluation.
- Select models such as MedGemma, LLaVA-Med or CheXagent for review or inference based on licensing and hardware.
- Examine unsupported claims, bias, uncertainty and performance under distribution shift.

**Deliverable:** Write a focused model evaluation or paper critique. Choose a capstone question and specify the dataset, baseline, evaluation protocol and compute budget.

## Month 6 — Capstone and optional agentic AI

**Priority:** Complete the capstone. Use `courses/04-agentic-ai/` only if a workflow genuinely benefits from tool calling or structured outputs.

- Run a baseline and a controlled comparison. Investigate failure cases and document limitations.
- Add only the engineering needed to reproduce or demonstrate the work: configuration, model versioning, tests, logging, FastAPI or Docker.
- If relevant, evaluate a research assistant workflow separately from the underlying vision model.

**Deliverable:** A project README with the research question, data access instructions, reproducible commands, results, failure examples and limitations.

## Working rhythm

After each chapter, explain the key idea from memory, implement a focused exercise, check the result, review the code and record what changed in the [progress log](PROGRESS.md). Add a medical example when it clarifies the concept.

On busy days, aim for 30 minutes. A model review is optional. Paper reading can start with the abstract and architecture figure, then deepen into methods, evidence and reproduction when a project calls for it.
