# 🎓 MasterElm — AI Study & Policy Assistant

> **Built as part of the Large Language Model Application Engineering program at [SDAIA Academy](https://sdaia.gov.sa/) (Saudi Data & Artificial Intelligence Authority).**  
> A bilingual (Arabic & English) academic assistant demonstrating reliable information retrieval, strict citation & abstention guardrails, and schema-validated tool execution.

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-Open_Gradio_App-F97316?style=for-the-badge)](https://86160062ae5cfcc312.gradio.live/)
![Program](https://img.shields.io/badge/SDAIA_Academy-LLM_Application_Engineering-006C35?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pydantic](https://img.shields.io/badge/Validation-Pydantic_v2-E92063?style=for-the-badge&logo=pydantic&logoColor=white)

### 🔗 Live Interactive Demo
👉 **[Launch MasterElm Live Demo](https://86160062ae5cfcc312.gradio.live/)** *(Hosted via Gradio — active while the Colab runtime is running, up to 7 days)*

---

## 📌 Overview

Developed during the **LLM Application Engineering** training at **SDAIA Academy**, **MasterElm** addresses two core reliability challenges in educational AI assistants:
1. **Hallucinated or outdated academic policies:** Instead of guessing or citing superseded rules, MasterElm filters out outdated documents (`status: "outdated"`), retrieves only active (`"in force"`) policy passages via **BM25**, and automatically **abstains** (`المعلومة غير متوفرة`) when a query falls below the relevance threshold.
2. **Malformed tool inputs (especially across Arabic & English):** Before querying the quiz bank, a **Pydantic** validation pipeline normalizes Eastern Arabic digits (`١٠١` → `101`), strips diacritics/whitespace, and enforces strict regex patterns.

---

## 🏗️ System Architecture

```text
User Input (English / Arabic)
       │
       ├──► [Tab 1: Policy Q&A]
       │       ├─ 1. Bilingual Text Normalization & Stopword Filtering
       │       ├─ 2. Active-Policy Filter (excludes "outdated" rules like L31.2)
       │       ├─ 3. BM25 Lexical Ranking (k1=1.5, b=0.75)
       │       ├─ 4. Abstention Guardrail (score < 1.5 → "المعلومة غير متوفرة")
       │       └─ 5. In-Force Citation Verification ([L03.1] – [L03.4])
       │
       └──► [Tab 2: Quiz Tool]
               ├─ 1. Arabic Numeral & Character Normalization ("MATH١٠١" → "MATH101")
               ├─ 2. Pydantic Field Validation (^(MATH|PHYS|CHEM|CS)[0-9]{3}$ + ISO Date)
               └─ 3. Structured JSON Quiz Payload Execution
