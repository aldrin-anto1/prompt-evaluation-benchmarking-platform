# Prompt Evaluation and LLM Benchmarking Platform

This project benchmarks multiple open-source language models on a custom prompt dataset.

## Features
- Runs multiple Hugging Face models
- Measures semantic similarity against reference answers
- Estimates hallucination risk
- Tracks latency and token usage
- Produces model comparison reports

## Models Used
- google/flan-t5-base

## Metrics
- Semantic Similarity
- Hallucination Score
- Latency
- Token Estimate
- Response Length

## How to Run
1. Open the notebook in Google Colab.
2. Install dependencies.
3. Execute all cells.
4. Review `benchmark_results.csv` and `model_summary.csv`.

## Business Use Case
This platform helps teams evaluate prompt quality and select the best LLM for enterprise applications.