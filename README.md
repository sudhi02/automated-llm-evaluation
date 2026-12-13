# Automated LLM Evaluation Pipeline

**Portfolio project 08/10 — AI with Sudhi**

A repeatable evaluation harness for comparing language-model prompts and configurations using curated datasets, deterministic checks, model-graded rubrics, and regression reports.

> This repository is an actively developed portfolio project. The capabilities below are implementation goals, not claims of completion.

## Technology direction
Python, pytest, pandas, evaluation provider adapters, optional FastAPI reporting API.

## Planned capabilities
- Versioned evaluation datasets and test cases
- Exact-match, semantic, and task-specific metrics
- Rubric-based model judge behind a provider interface
- Prompt and model configuration comparison
- Regression thresholds and CI-friendly JSON reports
- Traceable runs with cost, latency, and token metadata

## Planned layout
```text
src/eval_pipeline/ (datasets, runners, metrics, judges, reports)
tests/
evaluation_sets/
reports/ (generated locally)
docs/
```

## Evaluation principles
Keep datasets versioned, separate deterministic metrics from model-judge scores, record model and prompt versions, and never treat a judge score as ground truth. Avoid storing sensitive prompts or outputs in public artifacts.

## Status
Initial project definition. Implementation will be delivered incrementally with tests and reproducible sample evaluations.
