# Local Invoice Data Extractor using GenAI 

An automated data extraction pipeline built in Jupyter Notebook that converts unstructured PDF invoices into structured, clean JSON formats using local LLMs via **Ollama** and **pdfplumber**.

---

## Project Structure
- **invoices/**: Contains generated PDF invoices.
- **outputs/**: Contains extracted structured JSON data.
- **invoice_extractor.ipynb**: Core processing notebook.
- **.env**: Local settings configuration file.
- **requirements.txt**: Python system dependencies list.

---

## Tech Stack & Prerequisites
- **Python 3.12+**
- **Ollama** (Running locally with `llama3.2`)
- **pdfplumber** (For structural PDF text extraction)
- **python-dotenv** (For environment management)

---

## Getting Started

### 1. Setup the Local LLM
Ensure you have Ollama running locally, then pull the required model in your terminal:
```bash
ollama pull llama3.2
