# 🏥 MediCare AI Follow-Up Agent

An AI-powered healthcare follow-up assistant built using **Python**, **Jupyter Notebook**, and **LLMs** to analyze patient records, assess clinical risk, and generate prioritized follow-up recommendations. The project demonstrates an **Agentic AI workflow** that automates patient follow-up analysis using structured healthcare data.

---

## 📌 Project Overview

The MediCare AI Follow-Up Agent helps healthcare providers identify patients requiring timely intervention by analyzing patient information, laboratory results, vital signs, appointment history, and clinical notes.

The system uses a Large Language Model (LLM) to perform clinical reasoning and generate personalized follow-up recommendations, making patient management more efficient and proactive.

---

## 🚀 Features

* 📊 Patient data exploration and analysis
* 👤 Retrieve patient information using Patient ID
* 🩺 Generate structured patient summaries
* ⚠️ AI-based clinical risk assessment
* 📅 Identify patients who missed appointments
* 🤖 Agentic AI workflow for intelligent follow-up recommendations
* 📋 Prioritized patient action plans

---

## 🛠️ Tech Stack

* Python
* Jupyter Notebook
* Pandas
* NumPy
* OpenAI Python SDK
* Groq API
* dotenv

---

## 📂 Project Structure

```text
MediCare-AI-Follow-Up-Agent/
│── notebook.ipynb
│── patient_data.csv
│── requirements.txt
│── .env.example
│── .gitignore
│── README.md
```

---

## ⚙️ Setup

### 1. Clone the repository

```bash
git clone https://github.com/Pulkit092001/Medicare-AI-Follow-up-Agent-.git
cd Medicare-AI-Follow-up-Agent-
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows**

```bash
.venv\Scripts\activate
```

**Linux / macOS**

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
```

---

## ▶️ Run the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
notebook.ipynb
```

Run all cells from top to bottom.

---

## 🤖 Agent Workflow

1. Load patient dataset
2. Perform exploratory data analysis
3. Retrieve patient records
4. Generate patient summaries
5. Analyze clinical data using an LLM
6. Determine patient risk level
7. Generate follow-up recommendations
8. Prioritize patients requiring immediate attention

---

## 📁 Dataset

The project uses **patient_data.csv**, containing:

* Patient ID
* Name
* Age
* Gender
* Diagnosis
* Current Medication
* Laboratory Test Results
* Vital Signs
* Appointment History
* Clinical Notes

---

## 🔒 Environment Variables

The project requires:

```env
GROQ_API_KEY=your_api_key
```

> **Note:** Never commit your actual `.env` file to GitHub. Use `.env.example` instead.

---

## 📈 Future Improvements

* Multi-patient batch analysis
* Dashboard for patient monitoring
* Integration with Electronic Health Records (EHR)
* Automated email/SMS follow-up reminders
* Interactive web application using Streamlit

---

## 📜 License

This project is intended for educational and demonstration purposes.
