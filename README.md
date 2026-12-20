<img src="./assets/banner.svg" alt="Daniel Felipe Sacristán Ávila — Helicopter Pilot to Data Scientist · 1500+ flight hours" width="100%">

<div align="center">

### 🌐 [**View the live portfolio »**](https://polux89.github.io/Daniel-Sacristan-DataScience-portfolio/)

</div>

---

## 👨‍✈️ About Me

Colombian Air Force captain (UH-60 Black Hawk copilot / UH-1 pilot) transitioning into **data science**. I discovered data while recovering from a stroke — building dashboards to track my own rehabilitation — and turned it into a career path. I bring cockpit discipline to data work: reproducible pipelines, statistical rigor, and clear communication.

---

## 📂 Projects

*The live apps run on free hosting and sleep when idle. If you see a wake-up button, press it and allow about a minute.*

### 1️⃣ Rehab Strength Dashboard (Streamlit) ✅
**Repo:** [POLUX89/rehab-strength](https://github.com/POLUX89/rehab-strength)  
**Live app:** [rehab-strength.streamlit.app](https://rehab-strength.streamlit.app)  

> 🧪 **Nothing to upload.** The app ships a fully synthetic dataset: one click loads every tab, model and SHAP plot with **zero real health data**. A personal-data dashboard that a stranger can still explore end to end.

Streamlit app that joins **three separate sources** (workouts, sleep, recovery) into one weekly view, with estimated 1RM (Epley), stationarity tests (ADF/KPSS), hypothesis testing, and regression and classification models explained with **SHAP**. CI, tests and a live deployment.

> **Finding:** the sleep classifiers are tuned for **F2**, because missing a bad night costs more than a false alarm, and validated **in time order** so the future never leaks into the past. Late data is shown as late, never filled in: in rehabilitation, that is the difference between a real trend and an artifact.

---

### 2️⃣ NLP – Fake News Colombia ✅
**Repo:** [POLUX89/NLP-Fake-News-Colombia](https://github.com/POLUX89/NLP-Fake-News-Colombia)  
**Live demo:** [beto-colombiacheck.streamlit.app](https://beto-colombiacheck.streamlit.app/)  
**Model:** 🤗 [polux89/beto-colombiacheck](https://huggingface.co/polux89/beto-colombiacheck) *(published on the Hugging Face Hub)*  
**BETO** fine-tuned on **2,935 fact-checks** harvested from ColombiaCheck's **ClaimReview markup** (schema.org JSON-LD), published on the **Hugging Face Hub** with model card, datasheet and data statement. The model input is the *neutral claim* (~10 words), not the headline — the headline states the verdict and would leak the label. Split 70/15/15 frozen by seed; test evaluated once.

> **Finding:** macro-F1 **0.405** vs **0.386** for the TF-IDF baseline (95% bootstrap CI 0.371–0.440), and it recognizes **none of the 14 true claims** in the test set. The signal is not in the wording of a claim, so this is **not a truth detector**, and the model card says so.

**What came next:** [evidence-retrieval-co](https://github.com/POLUX89/evidence-retrieval-co) *(early development)* looks for **sourced, dated evidence** instead of predicting a verdict. It starts with a permissions audit of 74 domains, and its collector refuses any source that has not been cleared.

---

### 3️⃣ Energy Price Forecasting – Colombia 🚧
**Repo:** [POLUX89/Forecast-Energy-StockChange-Colombia](https://github.com/POLUX89/Forecast-Energy-StockChange-Colombia)  
**Status:** data layer done, forecasting models next  
A GitHub Actions pipeline that refreshes Colombia's **hourly wholesale electricity spot price** (*precio de bolsa*) every morning from public **SIMEM/XM** data: **1.1 million raw records** turned into **more than 100,000 consecutive hours** since 2015, with no gaps. The final table is built twice, in pandas and in [DuckDB SQL](https://github.com/POLUX89/Forecast-Energy-StockChange-Colombia/tree/main/sql), and CI tests that the two agree. Documented with a [datasheet](https://github.com/POLUX89/Forecast-Energy-StockChange-Colombia/blob/main/DATASHEET.md).

> **Finding:** the market operator's price revisions **don't mature in the order their names suggest**: `TX3` and later adjustments are published *after* the `TXF` invoice. Sorting by name would leave about **47% of hours** with a stale price.

---

### 4️⃣ ASRS Rotorcraft NLP – MSc Thesis 🎓
**Status:** in progress — *repository private until defense*  
My thesis asks how well the taxonomies in **NASA's Aviation Safety Reporting System (ASRS)** cover **helicopter operations**, starting from what reporters write in their own words.

> **Limit:** reporting to ASRS is **voluntary**, so these narratives can describe what happened but not how often it happens.

---

## 🛠 Tech & Tools

- **Python** — pandas, scikit-learn, ETL, statistical testing
- **NLP** — Hugging Face Transformers, BETO, web scraping
- **Time series** — stationarity analysis, self-updating ingestion pipelines
- **Streamlit** — interactive dashboards, deployed apps
- **Git & GitHub Actions** — version control, CI, automated pipelines
- **SQL** — DuckDB over parquet: window functions, CTEs, tested against pandas
- **Power BI / Excel** — dashboards, KPIs, modeling

---

## 🔗 Links

- 🌐 Portfolio: [polux89.github.io/Daniel-Sacristan-DataScience-portfolio](https://polux89.github.io/Daniel-Sacristan-DataScience-portfolio/)
- 💼 LinkedIn: [daniel-felipe-sacristán-ávila](https://www.linkedin.com/in/daniel-felipe-sacristán-ávila-b82aa61ab)
- 📧 Email: [sacristandanielfelipe@gmail.com](mailto:sacristandanielfelipe@gmail.com)
