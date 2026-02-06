# GST Multi‑Agent RAG Assistant

A **document‑grounded, multi‑agent GST assistant** built using **LangGraph**, **RAG (FAISS)**, **SQLite**, and **Gemini 2.5 Flash Lite**.
The system can intelligently answer **invoice analytics questions** (via NLP → SQL) and **GST law / HSN / rate questions** (via RAG over official GST documents).

This project is designed to be **assignment‑ready**, **viva‑friendly**, and **reproducible**.

---

## Features

### Invoice Intelligence (NLP → SQL)

* Converts natural language questions into **safe SQLite SELECT queries**
* Runs queries on invoice data stored in SQLite
* Supports aggregation, grouping, ordering, and limits

**Example queries:**

```text
Show total invoice amount by city
Top 5 cities by total invoice value
```

---

### GST Law & Rate Assistant (RAG)

* Uses **Retrieval‑Augmented Generation (RAG)** over official GST PDFs
* Answers are **strictly grounded** in provided documents
* No hallucination or outside assumptions

**Supported GST queries:**

```text
GST rate for wooden jewellery box
GST rate for HSN 8471
Who is liable to pay GST?
Difference between IGST and CGST
```

---

### LangGraph‑Based Agent Routing

* A **router agent** decides whether the question is:

  * Invoice‑related → NLP → SQL agent
  * GST‑related → GST RAG agent
* Clean separation of concerns
* No unnecessary LLM calls

---

## Architecture Overview

```
User Question
     ↓
LangGraph Router
     ↓
 ┌──────────────────────┐
 │ NLP → SQL Agent      │  → SQLite (Invoices)
 └──────────────────────┘
          OR
 ┌──────────────────────┐
 │ GST RAG Agent        │  → FAISS + GST PDFs
 └──────────────────────┘
     ↓
Final Answer
```

---

## Project Structure

```
.
├── gst_agent.ipynb              # Main notebook
├── data/
│   ├── invoices.csv             # Invoice dataset
│   └── pdfs/                    # GST reference documents
│       ├── CGST-Act-Updated-30092020.pdf
│       ├── IGST-bill-e.pdf
│       ├── hscodewiselistwithgstrates.pdf
│       └── new-faq-on-gst-second-edition.pdf
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Data & Documents Used

* **Central Goods and Services Tax Act, 2017 (as amended)**
* **Integrated Goods and Services Tax Act, 2017**
* **HSN‑wise GST Rate Schedule**
* **CBIC GST FAQs (2nd Edition)**

These documents are used **only for retrieval**, not for training any model.

---

## Tech Stack

* **Python 3.10+**
* **LangGraph** – agent orchestration
* **LangChain (Community)** – document loading & retrievers
* **FAISS** – vector database
* **SentenceTransformers (MiniLM)** – embeddings
* **SQLite + SQLAlchemy** – invoice storage
* **Gemini 2.5 Flash Lite** – LLM (via `google.genai`)
* **Jupyter Notebook** – experimentation & demo

---

## Setup Instructions

### Clone the repository

```bash
git clone https://github.com/<your-username>/gst-multi-agent-rag.git
cd gst-multi-agent-rag
```

### Create virtual environment

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Configure environment variables

Create a `.env` file:

```env
GOOGLE_API_KEY=your_gemini_api_key
```

### Run the notebook

Open `gst_agent.ipynb` and execute cells in order.

---

## Sample Outputs

### Invoice Query

```python
ask_gst_agent("Top 5 cities by total invoice value")
```

```json
[
  {"city": "Lake James", "total_invoice_value": 778.43},
  {"city": "North Jason", "total_invoice_value": 535.47},
  {"city": "South Jennifer", "total_invoice_value": 485.80},
  {"city": "Smithmouth", "total_invoice_value": 469.65},
  {"city": "North Michael", "total_invoice_value": 467.32}
]
```

### GST Query

```python
ask_gst_agent("GST rate for wooden jewellery box")
```

```text
The GST rate for wooden jewellery boxes is 5% under HSN code 4420.
```

---

## ⚠️ Notes

* `.env`, SQLite DB files, and FAISS indexes are intentionally **not committed**
* All derived artifacts are reproducible from raw CSV and PDFs
* This project is for **educational and demonstration purposes only**

---
