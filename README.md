# 🎓 MasterElm — AI Study & Policy Assistant

> **A bilingual (Arabic & English) academic assistant demonstrating reliable information retrieval, strict citation & abstention guardrails, and schema-validated tool execution.**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Gradio](https://img.shields.io/badge/UI-Gradio-F97316?logo=gradio&logoColor=white)
![Pydantic](https://img.shields.io/badge/Validation-Pydantic_v2-E92063?logo=pydantic&logoColor=white)
![Retrieval](https://img.shields.io/badge/Search-BM25_Lexical-228BE6)

---

## 📌 Overview

**MasterElm** solves two common failure modes in educational AI assistants:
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
