# 🤖 Fine-Tuned Text-to-SQL Language Model

> Fine-tuning TinyLlama-1.1B for Natural Language to SQL Query Generation using LoRA and PEFT.

This project focuses on adapting a Large Language Model (LLM) to translate natural language questions into executable SQL queries. The model was fine-tuned using parameter-efficient techniques, enabling effective Text-to-SQL generation while minimizing computational requirements.

---

## 🚀 Overview

Text-to-SQL is a Natural Language Processing (NLP) task that converts user questions into structured SQL queries that can be executed against a database.

Example:

**Input**

```text
Show the names of all employees earning more than 50000.
```

**Generated SQL**

```sql
SELECT name
FROM employees
WHERE salary > 50000;
```

The project fine-tunes TinyLlama-1.1B using LoRA adapters and PEFT to improve SQL generation capabilities on a domain-specific dataset.

---

## 🏗️ Model Architecture

### Base Model

* TinyLlama-1.1B

### Fine-Tuning Technique

* LoRA (Low-Rank Adaptation)
* PEFT (Parameter Efficient Fine-Tuning)

### Frameworks

* HuggingFace Transformers
* PyTorch
* PEFT

---

## 📊 Dataset

### SQL-Create-Context Dataset

The dataset consists of:

* Natural language questions
* Database schema/context
* Ground-truth SQL queries

Example:

```json
{
  "question": "List all customers from California",
  "context": "customers(id, name, state)",
  "answer": "SELECT * FROM customers WHERE state='California';"
}
```

The model learns to map:

```text
Question + Schema Context
```

to

```text
SQL Query
```

---

## ⚙️ Training Pipeline

### Data Preparation

* Loaded dataset samples
* Formatted prompts for instruction tuning
* Tokenized inputs using HuggingFace Tokenizer

### Fine-Tuning

* Loaded TinyLlama-1.1B
* Applied LoRA adapters
* Configured PEFT training
* Trained using GPU acceleration in Google Colab

### Evaluation

* Generated SQL queries for unseen prompts
* Compared generated outputs with ground-truth SQL
* Measured query generation quality

---

## 🛠️ Tech Stack

### Languages

* Python

### Deep Learning

* PyTorch

### LLM Tools

* HuggingFace Transformers
* PEFT
* LoRA

### Platform

* Google Colab

---

## 📂 Project Structure

```bash
.
├── notebook.ipynb
├── dataset/
├── adapters/
├── outputs/
├── requirements.txt
└── README.md
```

---

## 🔥 Key Features

* Fine-tuned TinyLlama-1.1B for Text-to-SQL tasks
* Implemented LoRA-based parameter-efficient training
* Reduced computational overhead using PEFT adapters
* Leveraged GPU-accelerated workflows
* Generated SQL queries directly from natural language prompts

---

## 📈 Results

The fine-tuned model demonstrated improved SQL query generation capabilities compared to the base model on the SQL-Create-Context dataset.

### Improvements

* Better schema understanding
* Improved SQL syntax generation
* More accurate query construction
* Reduced training costs through PEFT

---

## ▶️ Usage

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Load Fine-Tuned Model

```python
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained(
    "./adapters"
)
```

### Generate SQL

```python
prompt = """
Question:
Show all employees earning more than 50000.

SQL:
"""

response = model.generate(...)
```

---

## 🎯 Future Improvements

* Train on larger Text-to-SQL datasets
* Support multiple database schemas
* Add execution-based evaluation
* Integrate with LangChain agents
* Build a Text-to-SQL web application
* Experiment with larger LLMs (Llama 3, Qwen, Mistral)

---

## 👨‍💻 Author

Arpit Kumar

B.Tech CSE (Data Science)

Interests:

* Generative AI
* Large Language Models
* AI Agents
* Machine Learning
* NLP

---

## ⭐ Star this repository if you found it useful.
