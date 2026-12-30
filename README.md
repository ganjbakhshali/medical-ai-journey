# Medical AI Journey

[Six-month roadmap](ROADMAP.md) · [Progress log](PROGRESS.md)

I work in industrial computer vision. This repository documents my transition into **medical computer vision**, starting with a practical question: how can I tell whether a model generalizes to new patients rather than recognizing patterns specific to the training data?

I’m using **PyTorch** to implement and test what I learn. Later, I’ll explore transformers and vision-language models for tasks that connect medical images with text.

## First project: medical image classification

**Planned.** I’ll start with a small public dataset, potentially a MedMNIST subset, and build a baseline that another person can reproduce. Before tuning the model, I want to answer three questions:

- What does each label mean, and how were the train, validation and test sets constructed?
- Which errors would an aggregate accuracy score hide?
- Can I reload the checkpoint and reproduce the evaluation with the same preprocessing?

## Repository guide

The following directories will appear on GitHub as I add work to them.

| Directory | What belongs here |
| --- | --- |
| `courses/` | My notes and examples from deep learning, LLM, VLM and selected agentic AI topics |
| `pytorch-exercises/` | Focused implementations, numerical checks and small experiments |
| `medical-imaging/` | Image formats, preprocessing, splitting strategies and evaluation metrics |
| `projects/` | End-to-end experiments with instructions, results and error analysis |
| `paper-reviews/` | Research questions, methods, evidence and critiques |
| `model-reviews/` | Architecture, inputs, outputs, use cases and limitations |
| `deployment/` | Inference and serving examples built around project models |

## How I’ll report experiments

For each project, I’ll document the data source and access terms, split strategy, environment, training configuration, evaluation procedure and known limitations. I’ll distinguish results I reproduce from figures reported in papers.

## Scope

This is an educational repository, not a clinical diagnostic tool. I won’t publish patient-identifiable information, proprietary workplace material or restricted datasets. Where redistribution is not permitted, I’ll link to the original access instructions.

See [LICENSE](LICENSE) for licensing of my work. Third-party datasets, models and course materials retain their own terms.
