
# NER Framework for Scientific Literature Analysis

## Overview

This repository contains the implementation of a Named Entity Recognition (NER) framework specifically designed for extracting hardware specifications, cloud platforms, and software tools from scientific literature (ArXiv papers). The framework combines BERT-based classification, SciBERT NER models, and Large Language Models (LLMs) to achieve high-accuracy entity extraction.

## Key Features

- **PDF Processing**: Automated extraction and preprocessing of text from scientific PDFs  
- **Multi-stage Pipeline**:
  - Binary classification using fine-tuned BERT
  - Embedding similarity matching for relevant sentences
  - SciBERT-based NER for entity recognition
  - LLM-based extraction for low-confidence predictions
- **Affiliation Extraction**: Specialized module for extracting and normalizing author affiliations  
- **Entity Categories**:
  - Hardware devices (GPUs, CPUs)
  - Device memory specifications
  - Device count information
  - Cloud platforms
  - Software libraries and frameworks

## Architecture

```

Input PDF → Text Extraction → Preprocessing → Binary Classification →
Embedding Similarity → NER Model → LLM Enhancement → JSON Output

````

## Model Details

### Binary Classifier (BERT)

* Base model: `bert-base-uncased`
* Fine-tuned on scientific text for relevance classification
* Identifies sentences containing hardware/software mentions

### NER Model (SciBERT)

* Base model: `allenai/scibert_scivocab_uncased`
* Fine-tuned for scientific entity recognition
* Supports BIO tagging scheme

### LLM Enhancement

* Model: DeepSeek Chat v3
* Used for extracting entities from low-confidence predictions
* Temperature: 0.1 for consistent outputs


