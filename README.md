<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=26&duration=4000&pause=1200&color=2F81F7&center=true&vCenter=true&width=760&lines=Henok;AI+%2F+ML+Engineer+%26+Researcher;NLP+%26+Document+AI+for+Ethiopian+languages;Production+ML+with+honest+evaluation" alt="Henok: AI / ML Engineer & Researcher"/>

<br/>

<a href="https://www.upwork.com/freelancers/~0177ed63232a289feb">
  <img src="https://img.shields.io/badge/Hire_me-Upwork-6FDA44?style=flat-square&logo=upwork&logoColor=white"/>
</a>
<a href="https://linkedin.com/in/henok-h-61b6b8403">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white"/>
</a>
<a href="https://huggingface.co/Henok444">
  <img src="https://img.shields.io/badge/%F0%9F%A4%97_HuggingFace-Henok444-FFD21E?style=flat-square"/>
</a>
<a href="https://kaggle.com/henok444">
  <img src="https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white"/>
</a>
<a href="https://zindi.africa/users/Henok444">
  <img src="https://img.shields.io/badge/Zindi-7B2FBE?style=flat-square&logoColor=white"/>
</a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=Henok444&color=2f81f7&style=flat-square&label=Profile+Views"/>

</div>

---

## Who I Am

```python
henok = {
    "role"       : "AI / ML Engineer & Researcher",
    "location"   : "Addis Ababa, Ethiopia",
    "focus"      : [
        "NLP for low-resource Ethiopian languages (Amharic, Afaan Oromo)",
        "Document AI: OCR, layout, field extraction and verification",
        "End-to-end ML systems: SQL → leakage-safe features → models → APIs",
    ],
    "education"  : [
        "MSc Computational Data Science  →  Addis Ababa University  (2025–present, thesis phase)",
        "BSc Applied Physics  →  Adama Science & Technology University  (2022–2025)",
    ],
    "experience" : [
        "AI/ML Engineer Intern  →  Lersha (agritech)",
        "ML Engineer Resident  →  gheero AI/ML Residency, ranked 3rd in both phases",
    ],
    "principles" : "Tested, reproducible pipelines · no data leakage · report the weak results too",
}
```

---

## 🔬 Research

| Project | Question | Result |
|:--|:--|:--|
| [**Ethiopic tokenization**](https://github.com/Henok444/ethiopic-tokenization) | Does splitting Ge'ez syllables into consonant + vowel streams before BPE help Amharic tokenization? | Root-aware merges raise root-token consistency. My own follow-up found the compact variant drops vowel information, and the lossless version costs more tokens than BPE, so this is an open question, documented honestly. |
| **OCR for Ethiopian documents** ([code](https://github.com/Henok444/ethiopian-document-verification-system)) | Which open OCR / vision-language models can read printed and handwritten Amharic and Afaan Oromo? | Benchmarked ~15 models. Printed Amharic: best setup **16.6% CER** at 0.16 s/line. Handwritten Afaan Oromo: **13.6% CER**. Handwritten Amharic is still open. |
| **RL for Amharic tokenization** (residency research) | Can a shaped reward teach an RL agent better word splits? | Designed and tested the environment and reward (88 tests). Showed the reward favours BPE-like splits on 17 of 24 hard words, so the reward needed redesign. |

## 🛠 Selected Engineering Work

| Project | What it does | Result |
|:--|:--|:--|
| [**Overdue-task risk prediction**](https://github.com/Henok444/overdue-task-risk-prediction) | 14-table PostgreSQL project-management DB → one-row-per-task dataset → leakage-safe point-in-time features → XGBoost → threshold & error analysis | **ROC-AUC 0.96** on a random split. A strict time split is harder, documented in the limitations. |
| [**Dynamic task distribution**](https://github.com/Henok444/dynamic-task-distribution-ml) | Completion / acceptance / review models for a crowd-work platform, turned into a batch-allocation policy (team project, I built the data and modelling layers) | Completion model **AUC 0.98** (GroupKFold). In an offline simulation the policy gave **5.1× more completions per 1,000 tasks allocated**. |
| **Customer segmentation for retail banking** (team project, technical lead) | 7 unsupervised method families on 884k customers, with a stability suite (bootstrap, multi-seed, ARI/NMI, matched Jaccard) and a selection scorecard | Reproducible pipeline: 32 tests, hashed run manifest |
| **Amharic speech assistant: retrieval** (team project) | Hybrid FAISS + BM25 search with reciprocal-rank fusion and an Ethiopic-aware sentence splitter, behind FastAPI | Retrieval layer |
| [**Ethiopian document verification**](https://github.com/Henok444/ethiopian-document-verification-system) | Reads ID cards and land certificates (Amharic, Afaan Oromo, English) and checks them against rules: cropping → OCR → field extraction → verification, with an API and UI | Configurable pipeline, 190+ tests |
| [**Crop recommendation**](https://github.com/Henok444/crop-recommendation-ensemble) · [API](https://github.com/Henok444/crop-recommendation-api) | Random Forest vs XGBoost on 22 crops with SHAP; served by a Dockerized FastAPI app with CI | **F1 0.993** · [live API](https://crop-recommendation-ensemble-1.onrender.com/docs) |
| [**Farmers data pipeline**](https://github.com/Henok444/machine-learning-system-for-farmers-data) | Turns messy Excel files into one clean dataset (phone & woreda normalisation, location mapping) with a Streamlit dashboard | One-command ETL |

## 📐 Foundations

| Project | What it shows |
|:--|:--|
| [**ML from scratch**](https://github.com/Henok444/Ml_system) | Classic algorithms implemented from the maths up, then with scikit-learn and pipelines, with experiments |
| [**Weather forecasting with RNNs**](https://github.com/Henok444/weather-prediction-rnn) | SimpleRNN vs LSTM vs GRU on 420k climate records. LSTM best: test RMSE 0.223 °C. |

---

## Tech Stack

**ML, DL & NLP**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat-square)
![SHAP](https://img.shields.io/badge/SHAP-FF6B6B?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square)

**Document AI**

![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![PaddleOCR](https://img.shields.io/badge/PaddleOCR-0062B0?style=flat-square)
![Tesseract](https://img.shields.io/badge/Tesseract-3C3C3C?style=flat-square)

**Engineering & Data**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

---

<div align="center">

**Open to freelance AI/ML work:** document AI & OCR, NLP for African languages, ML pipelines and APIs.
[Hire me on Upwork →](https://www.upwork.com/freelancers/~0177ed63232a289feb)

</div>
