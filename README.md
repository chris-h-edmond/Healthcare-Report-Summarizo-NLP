# Automated Healthcare NLP Pipeline

An end-to-end Python data pipeline that extracts structured clinical entities and generates abstractive summaries from unstructured medical reports.

## Architecture & Data Flow
1. **Ingestion & Preprocessing**: Cleans raw text using deterministic Regex constraints and chunks token arrays to prevent Transformer context window overflow.
2. **Named Entity Recognition**: Uses `d4data/biomedical-ner-all` to isolate clinical tokens with a confidence threshold $\ge 0.75$.
3. **Abstractive Summarization**: Runs optimized beam-search generation via `facebook/bart-large-cnn`.
4. **Structured Export**: Validates entity confidence distribution using Seaborn and serializes data into downstream-ready JSON.

## Setup & Execution
```bash
pip install -r requirements.txt
jupyter notebook healthcare_analysis.ipynb

## 3. The "Senior" Flex: Provide a Sample JSON Output
Commit a sample of the generated JSON output (e.g., `sample_output.json`) directly into the repository. 

Enterprise teams (especially SAP/ERP shops) care immensely about **data contracts**. Showing them exactly how your pipeline transforms messy prose into pristine, structured JSON demonstrates that you build software with integration in mind.

---

### Summary Checklist for Pushing:
* [ ] **`healthcare_analysis.ipynb`** (Your cleaned-up notebook)
* [ ] **`requirements.txt`** (Explicit dependency management)
* [ ] **`README.md`** (The architectural overview and quick-start guide)
* [ ] **`outputs/sample_output.json`** (Proof of deterministic structured output)

Turning it from a simple code dump into a structured repository bridges the gap between a student project and an enterprise-ready pipeline. You've got the core logic down—now just wrap it cleanly.