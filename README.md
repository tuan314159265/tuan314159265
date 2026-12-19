<div align="center">

<h1>Tran Minh Tuan</h1>

<p><b>AI &amp; Data Engineer</b> · CS @ HCMUT <i>(B.S. coursework completed; thesis pending)</i> · Ho Chi Minh City, Vietnam</p>

<p><code>Available Full-time (Mon–Fri) from Jan. 2027 (evening &amp; Saturday M.S. bridge classes)</code></p>

<p>
  <a href="https://www.linkedin.com/in/tuantran-1aa731308"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:tw52100725@gmail.com"><img src="https://img.shields.io/badge/Email-tw52100725%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/IELTS-6.0-2E7D32?style=flat" alt="IELTS 6.0" />
  <img src="https://img.shields.io/badge/MOS-Excel-217346?style=flat&logo=microsoftexcel&logoColor=white" alt="MOS Excel" />
</p>

</div>

---

### What I Build

- **Applied AI, RAG & Agent Workflows:** Tool-calling APIs, hybrid vector search (`Qdrant`, `pgvector`, `FAISS`), `RAGAS` evaluation, and grounded LLM/VLM cascades.
- **Model Optimization & Reproducible ML:** PyTorch distillation, `ONNX INT8` CPU quantization, leakage-free held-out splits, bootstrap confidence intervals, and CPU/GPU parity testing.
- **Reliable Data & Backend Systems:** Idempotent ETL pipelines (`MSSQL`, `PostgreSQL/PostGIS`, `Kafka`), Kimball Star Schemas, `FastAPI` serving with concurrency load testing, `Docker`, and `Terraform` on AWS.

---

### Featured Projects

| Project | Highlights & Measured Results | Stack |
| :--- | :--- | :--- |
| [**vi-dfd**](https://github.com/tuan314159265/vi-dfd) | Compressed Vietnamese OCR **8.4× smaller** (`10.2 MiB`) and **2.5× faster** (`8.48 ms` CPU) than VietOCR while beating it (**82.71%** test / **86.06%** unseen word accuracy) across **30 ONNX models** & `43,045` crops, served via PyTorch-free Docker/FastAPI. | `PyTorch` `ONNX INT8` `FastAPI` `Docker` |
| [**News-RAG**](https://github.com/tuan314159265/News-RAG) · [Docs](https://github.com/tuan314159265/fcj-workshop-TranMinhTuan) | AWS serverless news data warehouse (`7-table Kimball Star Schema`, `27` Terraform resources, `Qdrant`/`pgvector`, `RAGAS`), cutting monthly cloud cost **~30–40%**, halving ETL (`180s → 90s`), and authored a **17-section EN/VI guide**. | `AWS` `Terraform` `PostgreSQL` `Qdrant` `RAGAS` |
| [**GovLeadPipeline**](https://github.com/tuan314159265/GovLeadPipeline) | 5-stage idempotent ETL (`54,852` raw records → `53,885` scored leads into 287-table MSSQL CRM) cutting crawl API calls **up to 50×**, removing **243 duplicates**, with FastAPI + XGBoost/Gemini scoring load-tested at **100 workers**. | `Python` `MSSQL` `FastAPI` `XGBoost` `SQLite` |
| [**capstone-fl-traffic**](https://github.com/tuan314159265/capstone-fl-traffic) | Dockerized PostgreSQL/PostGIS pipeline on AWS EC2 (`108k+` traffic & `26k+` weather records, `12.4k+` anomalies filtered, SHA-256 snapshots) + PyTorch GRU & Flower FL cutting MAE **40% vs. local-only GRU** across 60 clients. | `PostGIS` `PyTorch` `Flower FL` `Docker` `AWS` |
| [**parking-occupancy**](https://github.com/tuan314159265/parking-occupancy) | Benchmarked 4 CV pipelines (`HOG+SVM` `0.9654 F1`, `YOLO11n`, Hybrid `+0.0268 F1`) across `153` val configs & `15,120` held-out slots with **136 unit tests**, SHA-256 locks, and verified **CPU/T4 GPU replay parity**. | `OpenCV` `YOLO11` `scikit-learn` `pytest` |
| [**GigCa**](https://github.com/tuan314159265/GigCa) | **MLAI Hackathon 2026 Finalist:** 4-direction mobility decision engine combining Quantile GBDT & Logistic Regression Hazard vs. Kaplan–Meier via time-series backtesting and explicit data-readiness guards. | `Python` `GBDT` `Time Series` `Backtesting` |

---

### Experience & Highlights

- **Data Engineering Intern (Full-time) @ Gsoft** *(Jul. – Oct. 2026)* — 5-stage MSSQL ETL, SQL reconciliation & FastAPI hybrid XGBoost/Gemini lead scoring.
- **Software Engineering Intern (Part-time) @ ESC Vietnam** *(May – Aug. 2026)* — 8 modular tool-calling API skills for a live WooCommerce AI chatbot & Python pricing scraper across 171 WebNIC endpoints.
- **Education & Awards:** B.S. CS @ HCMUT (`GPA 3.1/4.0`, Big Data `9.8`, Data Warehousing `9.0`, Probability & Statistics `8.6`), **MLAI Hackathon 2026 Finalist**, **AWS FCJ Team Lead**.

---

### Core Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white) |
| **AI & ML** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat&logo=onnx&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white) |
| **Backend & Data** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) ![MSSQL](https://img.shields.io/badge/SQL_Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat) ![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat&logo=apachekafka&logoColor=white) |
| **Cloud & Infra** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white) |

---

### GitHub Activity

<div align="center">
  <img height="155" src="https://github-readme-stats.vercel.app/api?username=tuan314159265&show_icons=true&hide_border=true&theme=transparent" alt="GitHub Stats" />
  <img height="155" src="https://github-readme-stats.vercel.app/api/top-langs/?username=tuan314159265&layout=compact&hide_border=true&theme=transparent&hide=html,css,scss" alt="Top Languages" />
</div>
