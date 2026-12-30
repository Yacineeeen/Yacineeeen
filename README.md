<div align="center">

<img src="assets/banner.svg" width="100%" alt="Mohamed Yassine Abidi — Data Science & AI Engineer">

<a href="https://github.com/Yacineeeen"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=3200&pause=900&color=5EEAD4&center=true&vCenter=true&width=720&lines=Corrective+RAG+%E2%80%94+every+citation+checked+against+the+source;Multi-agent+CI%2FCD+with+LoRA-tuned+Qwen2.5-Coder;Arabic+OCR+%2B+LLMs+for+land-title+documents;Stock+forecasting+%26+French+financial+NLP;Open+to+a+6-month+PFE+from+January+2027" alt="What I build"></a>

<a href="https://www.linkedin.com/in/mohamed-yassine-abidi/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:Mohamedyassine.Abidi@Esprit.tn"><img src="https://img.shields.io/badge/Email-0B2233?style=for-the-badge&logo=gmail&logoColor=5EEAD4" alt="Email"></a>
<a href="#-featured-work"><img src="https://img.shields.io/badge/Projects-0B2233?style=for-the-badge&logo=github&logoColor=5EEAD4" alt="Projects"></a>
<a href="#-contact"><img src="https://img.shields.io/badge/Open_to_PFE-Jan_2027-14B8A6?style=for-the-badge" alt="Open to PFE from January 2027"></a>

</div>

<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:06131F,50:14B8A6,100:34D399&height=3&section=header" width="100%" alt=""></p>

## `>` whoami

**Mohamed Yassine Abidi** — Data Science & AI engineering student at **ESPRIT**, Tunisia.

I like building complete systems rather than isolated notebooks: data and documents come in, models and agents do the work, a deterministic layer checks the output, and an API and a real interface put it in front of users.

<div align="center">

| | |
|---|---|
| **Available** | 6-month final-year internship (PFE) in Data Science / AI — from January 2027 |
| **School** | ESPRIT — Engineering degree in ICT, Data Science & AI (2022 – present) |
| **Focus** | RAG · Agentic AI · NLP & OCR · Time-series forecasting · MLOps |
| **Languages** | French (B2) · English (B2) |

</div>

```text
Raw data / documents ─► ETL · OCR · hybrid retrieval ─► ML · DL · multi-agent AI
                     ─► deterministic validation & evaluation ─► FastAPI · .NET · Flask ─► app & dashboards
```

<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:06131F,50:14B8A6,100:34D399&height=3&section=header" width="100%" alt=""></p>

## `>` experience

```text
2026 · Jul–Aug   Data Science Intern — NaSoft
                 BVMT Analytics: per-company LSTM forecasts with Monte Carlo uncertainty bands,
                 and a French financial-news sentiment pipeline (scraping, CamemBERT, LSTM).

2025 · Jul–Aug   Data Science Intern — BH Bank
                 Automated pipeline that extracts, cleans and structures Arabic text from official
                 land titles: EasyOCR + LLMs → validated JSON, behind an interactive interface.

2024 · Jun–Jul   Software Intern — Extech Clouds
                 Full-stack medical app (.NET, Angular, SQL Express) to follow patients with thalassemia.
```

<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:06131F,50:14B8A6,100:34D399&height=3&section=header" width="100%" alt=""></p>

## `>` featured work

### 🚗 Nexus CarClaim AI — multimodal insurance claim triage

A claim comes in with documents and photos; Document and Vision agents read them, and a **Corrective RAG agent** checks the claim against the insurance contract. I built the Corrective RAG agent: **hybrid retrieval (BGE-M3 + BM25, fused with RRF)** and a deterministic layer that **verifies every citation the LLM makes against the contract clauses** before an answer is accepted.

<img src="https://img.shields.io/badge/Corrective_RAG-0B2233?style=flat-square" alt="Corrective RAG"> <img src="https://img.shields.io/badge/BGE--M3-0B2233?style=flat-square" alt="BGE-M3"> <img src="https://img.shields.io/badge/BM25-0B2233?style=flat-square" alt="BM25"> <img src="https://img.shields.io/badge/n8n-0B2233?style=flat-square&logo=n8n&logoColor=5EEAD4" alt="n8n"> <img src="https://img.shields.io/badge/Flask-0B2233?style=flat-square&logo=flask&logoColor=5EEAD4" alt="Flask"> <img src="https://img.shields.io/badge/Streamlit-0B2233?style=flat-square&logo=streamlit&logoColor=5EEAD4" alt="Streamlit"> <img src="https://img.shields.io/badge/Multimodal-0B2233?style=flat-square" alt="Multimodal">

<a href="https://github.com/Yacineeeen/CarClaim-Nexus"><img src="https://raw.githubusercontent.com/Yacineeeen/CarClaim-Nexus/main/docs/images/demo.gif" width="100%" alt="CarClaim AI demo"></a>

<details>
<summary><b>More detail</b></summary>

- Agents orchestrated through an **n8n** workflow, exposed with a **Flask** API and a **Streamlit** interface.
- Splitting the contract per article instead of by fixed size raised retrieval **MRR from 0.54 to 0.79**.
- Routing to standard processing, a claims handler or an expert follows fixed rules, never an LLM decision.
</details>

📂 [Repository →](https://github.com/Yacineeeen/CarClaim-Nexus) · 🎬 [Demo video →](https://youtu.be/6I13wFk5pX4)

---

### 🤖 AgentDeploy — multi-agent DevOps / MLOps platform

A team platform where specialised agents monitor, diagnose, repair and deploy, coordinated by **LangGraph**. I built **Agent A7, CI/CD efficiency & FinOps**, which makes pipelines cheaper and faster: **LightGBM** predicts build time, **Test Impact Analysis** picks the tests worth running, and a **RAG pipeline (ChromaDB)** with a **LoRA-fine-tuned Qwen2.5-Coder** proposes Dockerfile and GitHub Actions patches. Agents talk through strict **Pydantic v2** JSON contracts, with **human-in-the-loop** approval before anything changes.

<img src="https://img.shields.io/badge/LangGraph-0B2233?style=flat-square&logo=langgraph&logoColor=5EEAD4" alt="LangGraph"> <img src="https://img.shields.io/badge/Qwen2.5--Coder-0B2233?style=flat-square" alt="Qwen2.5-Coder"> <img src="https://img.shields.io/badge/LoRA-0B2233?style=flat-square" alt="LoRA"> <img src="https://img.shields.io/badge/ChromaDB-0B2233?style=flat-square" alt="ChromaDB"> <img src="https://img.shields.io/badge/LightGBM-0B2233?style=flat-square" alt="LightGBM"> <img src="https://img.shields.io/badge/Pydantic_v2-0B2233?style=flat-square&logo=pydantic&logoColor=5EEAD4" alt="Pydantic v2"> <img src="https://img.shields.io/badge/Docker-0B2233?style=flat-square&logo=docker&logoColor=5EEAD4" alt="Docker">

<details>
<summary><b>See Agent A7 and its 7 modules</b></summary>

<br>

<img src="assets/projects/agentdeploy.gif" width="100%" alt="AgentDeploy demo">

| Module | What it does |
|---|---|
| Duration predictor | Predicts how long a CI run will take |
| Test selector | Picks the tests affected by a change |
| Cache optimizer | Finds missing or weak caching in workflows |
| Docker optimizer | Suggests lighter Dockerfiles |
| Runner autoscaler | Sizes the CI runner pool from forecast load |
| FinOps advisor | Recommends the cheapest runner for a workflow |
| Carbon scheduler | Shifts jobs to lower-carbon hours |

- Quantile **LightGBM** trained on 146k CI runs: median absolute error of **23.5 s**, and 78% of runs fall inside the predicted interval (target: 80%).
- A change goes through automatically only when risk is low and confidence is high; otherwise a person decides.
</details>

📂 [Agent A7 code →](https://github.com/wiem2002/Multi-Agents-Pipeline-DevOps-MLOps/tree/main/Backend/Agents/Agent-CI-CD-Efficiency-FinOps) · [Team repository →](https://github.com/wiem2002/Multi-Agents-Pipeline-DevOps-MLOps)

---

### 📈 BVMT Analytics — Tunisian stock market AI & financial NLP

Built at **NaSoft**. One **LSTM per listed company** (39 companies) forecasting up to 21 trading days ahead, served as a median with P10–P90 bands; French financial news scored by **CamemBERT + LSTM** and linked to the stock it mentions; an **Angular** dashboard on a **PHP/MySQL** API. Every model is compared against a naive baseline, and the metrics are stored per company.

<img src="https://img.shields.io/badge/LSTM-0B2233?style=flat-square" alt="LSTM"> <img src="https://img.shields.io/badge/Keras-0B2233?style=flat-square&logo=keras&logoColor=5EEAD4" alt="Keras"> <img src="https://img.shields.io/badge/CamemBERT-0B2233?style=flat-square&logo=huggingface&logoColor=5EEAD4" alt="CamemBERT"> <img src="https://img.shields.io/badge/Monte_Carlo-0B2233?style=flat-square" alt="Monte Carlo"> <img src="https://img.shields.io/badge/Angular-0B2233?style=flat-square&logo=angular&logoColor=5EEAD4" alt="Angular"> <img src="https://img.shields.io/badge/PHP-0B2233?style=flat-square&logo=php&logoColor=5EEAD4" alt="PHP"> <img src="https://img.shields.io/badge/MySQL-0B2233?style=flat-square&logo=mysql&logoColor=5EEAD4" alt="MySQL">

<details>
<summary><b>Screenshots</b></summary>

<br>

| Market overview | LSTM forecast |
|---|---|
| <img src="https://raw.githubusercontent.com/Yacineeeen/Bvmt/main/docs/screenshots/market-overview.jpg" alt="Market overview"> | <img src="https://raw.githubusercontent.com/Yacineeeen/Bvmt/main/docs/screenshots/forecast-lstm.jpg" alt="LSTM forecast"> |

</details>

📂 [Repository →](https://github.com/Yacineeeen/Bvmt)

---

### ⚽ FIFA World Cup 2022 — BI & data warehouse

An **ETL pipeline** and **data warehouse** that integrate six datasets, **63 DAX measures** and an interactive **Power BI** report, with a **Vercel-hosted** landing page.

<img src="https://img.shields.io/badge/Power_BI-0B2233?style=flat-square&logo=powerbi&logoColor=5EEAD4" alt="Power BI"> <img src="https://img.shields.io/badge/DAX-0B2233?style=flat-square" alt="DAX"> <img src="https://img.shields.io/badge/ETL-0B2233?style=flat-square" alt="ETL"> <img src="https://img.shields.io/badge/Data_Warehouse-0B2233?style=flat-square" alt="Data Warehouse"> <img src="https://img.shields.io/badge/Vercel-0B2233?style=flat-square&logo=vercel&logoColor=5EEAD4" alt="Vercel">

<a href="https://github.com/Yacineeeen/World-Cup-BI"><img src="https://raw.githubusercontent.com/Yacineeeen/World-Cup-BI/main/docs/images/web-app.jpg" width="100%" alt="FIFA Data Hub web app"></a>

📂 [Repository →](https://github.com/Yacineeeen/World-Cup-BI) · 🌐 [Web app →](https://v0-football-data-website-six.vercel.app/)

---

### 🌱 SeniTech — AI assistant for Tunisian farmers

A team project that turns farm photos, weather and soil data into advice a farmer can act on.

**My part:** plant disease detection and the phenology web app.

- 🍃 **Plant disease detection:** recognises 38 crop and disease classes from a leaf photo. I compared MobileNet, EfficientNetB0 and VGG16 with transfer learning on about 88,000 images; MobileNet did best, with about 95% validation accuracy on a public dataset.
- 🌳 **Phenology web app:** a Dash dashboard that shows the yearly cycle of cork oaks at five stations in north-west Tunisia, with projections to 2030, a warming-scenario builder, user accounts and a chatbot (PhenoBot).

<img src="https://img.shields.io/badge/TensorFlow-0B2233?style=flat-square&logo=tensorflow&logoColor=5EEAD4" alt="TensorFlow"> <img src="https://img.shields.io/badge/MobileNet-0B2233?style=flat-square" alt="MobileNet"> <img src="https://img.shields.io/badge/VGG16-0B2233?style=flat-square" alt="VGG16"> <img src="https://img.shields.io/badge/Dash-0B2233?style=flat-square&logo=plotly&logoColor=5EEAD4" alt="Dash"> <img src="https://img.shields.io/badge/Flask-0B2233?style=flat-square&logo=flask&logoColor=5EEAD4" alt="Flask"> <img src="https://img.shields.io/badge/EfficientNet-0B2233?style=flat-square" alt="EfficientNet"> <img src="https://img.shields.io/badge/TFLite-0B2233?style=flat-square" alt="TFLite"> <img src="https://img.shields.io/badge/Grok-0B2233?style=flat-square" alt="Grok"> <img src="https://img.shields.io/badge/scikit--learn-0B2233?style=flat-square&logo=scikitlearn&logoColor=5EEAD4" alt="scikit-learn"> <img src="https://img.shields.io/badge/Time_series-0B2233?style=flat-square" alt="Time series">

<img src="assets/projects/senitech-phenology-app.png" width="100%" alt="Phenology web app: predicted 2024 cycle of cork oaks at Khroufa">

<p align="center"><i>The phenology app: predicted 2024 cycle at the Khroufa station</i></p>

<details>
<summary><b>More detail</b></summary>

<br>

**Plant disease detection: MobileNet on nine test photos, eight correct**

<img src="assets/projects/senitech-plant-disease.jpg" width="100%" alt="MobileNet predictions on nine leaf photos">

**The whole team project**

| Objective | Approach |
|---|---|
| Reduce crop losses | Pest and disease recognition from photos, with an urgency level and a recommendation |
| Follow crop growth | Budburst, flowering and leaf-fall models, with projections to 2030 |
| Save water and fertilizer | Irrigation needs from rainfall and soil data |
| Sell at the right time | Price and demand forecasting |

- **Insect recognition** compares MobileNetV2, EfficientNetB0 and EfficientNetB7 on 15 pest and disease classes; an **AI agent** then routes the photo and writes a recommendation.
- **MobileNetV2** was chosen for deployment there: close to the larger models, but light enough to run as **TFLite** on a phone.
- Insect images were cleaned before training: corrupted, blurred and duplicate files were checked and classes balanced.

**Web mockups**

<img src="assets/projects/senitech-web.gif" width="100%" alt="SeniTech web mockups: dashboard, irrigation and phenology">

**Mobile mockups**

<img src="assets/projects/senitech-mobile.jpg" width="100%" alt="SeniTech mobile mockups">

**Cork-oak budburst window by station: the higher the station, the later the buds**

<img src="assets/projects/senitech-budburst.png" width="100%" alt="Cork-oak budburst window by station">

**Planned architecture**

<img src="assets/projects/senitech-architecture.jpg" width="100%" alt="SeniTech architecture">

</details>

🔒 Private team repository

---

<details>
<summary><b>🔬 Research & team ML projects</b></summary>

<br>

| Project | What it is | Stack | |
|---|---|---|---|
| **Reinforcement Learning Trees (RLT)** | Reproduction of a JASA paper; RLT benchmarked against Random Forest and Extra Trees, with an experiment-tracking platform | Python · scikit-learn · FastAPI · Symfony · MLflow | [team repo](https://github.com/shahd-ai/Nexus_v1.1) |
| **Health Insurance ML** | Claims cost regression (Random Forest), client segmentation (KMeans), fraud detection (Isolation Forest) | Python · scikit-learn · Jupyter | [team repo](https://github.com/shahd-ai/Nexus) |
| **Semiconductor time series** | Stationarity tests and a 24-month forecast on FRED economic data | Time-series analysis | course project |
| **Arabic land-title OCR** (BH Bank) | EasyOCR + LLMs turning official Arabic land titles into validated JSON | Python · EasyOCR · LLMs | internship project |

</details>

<details>
<summary><b>🛠️ Software engineering projects</b></summary>

<br>

| Project | What it is | Stack |
|---|---|---|
| [**AgriFarm Web**](https://github.com/Yacineeeen/AgriFarm_Website) | Farm management platform with a Random Forest maintenance-status model. **My part:** crop studies | Symfony · PHP · MySQL · scikit-learn · Flask |
| [**AgriFarm Desktop**](https://github.com/Yacineeeen/AgriFarm_Desktop_App) | JavaFX farm app: crops, livestock, sales, machinery, billing. **My part:** crop studies | Java · JavaFX · MySQL · Stripe |
| [**Thalassemia API**](https://github.com/Yacineeeen/thalessemia_backend_mytask) | ASP.NET Core API for thalassemia patient records (Extech Clouds) | C# · .NET 8 · EF Core · SQL Server |
| [**Thalassemia UI**](https://github.com/Yacineeeen/thalessemia_Frontend_mytaskk) | Angular interface for the same platform | Angular · TypeScript · Tailwind |
| [**Smart Nautical Club**](https://github.com/Yacineeeen/Smart_nautical_club) | Qt club manager with OpenCV face detection and Arduino. **My part:** stock management | C++ · Qt · OpenCV · Arduino |
| [**Sadaka**](https://github.com/Yacineeeen/Donation_Website) | Charity platform in plain PHP MVC: campaigns, events, auctions, blog, JWT sign-in | PHP · MySQL · JavaScript |
| **Lost from Light** | 2D game with three levels | C++ |

</details>

<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:06131F,50:14B8A6,100:34D399&height=3&section=header" width="100%" alt=""></p>

## `>` stack

**AI · LLMs · Agents**
<img src="https://img.shields.io/badge/PyTorch-0B2233?style=flat-square&logo=pytorch&logoColor=5EEAD4" alt="PyTorch"> <img src="https://img.shields.io/badge/Transformers-0B2233?style=flat-square&logo=huggingface&logoColor=5EEAD4" alt="Transformers"> <img src="https://img.shields.io/badge/LangGraph-0B2233?style=flat-square&logo=langgraph&logoColor=5EEAD4" alt="LangGraph"> <img src="https://img.shields.io/badge/LangChain-0B2233?style=flat-square&logo=langchain&logoColor=5EEAD4" alt="LangChain"> <img src="https://img.shields.io/badge/ChromaDB-0B2233?style=flat-square" alt="ChromaDB"> <img src="https://img.shields.io/badge/LoRA-0B2233?style=flat-square" alt="LoRA"> <img src="https://img.shields.io/badge/n8n-0B2233?style=flat-square&logo=n8n&logoColor=5EEAD4" alt="n8n">

**ML · Data**
<img src="https://img.shields.io/badge/Python-0B2233?style=flat-square&logo=python&logoColor=5EEAD4" alt="Python"> <img src="https://img.shields.io/badge/scikit--learn-0B2233?style=flat-square&logo=scikitlearn&logoColor=5EEAD4" alt="scikit-learn"> <img src="https://img.shields.io/badge/Keras-0B2233?style=flat-square&logo=keras&logoColor=5EEAD4" alt="Keras"> <img src="https://img.shields.io/badge/LightGBM-0B2233?style=flat-square" alt="LightGBM"> <img src="https://img.shields.io/badge/pandas-0B2233?style=flat-square&logo=pandas&logoColor=5EEAD4" alt="pandas"> <img src="https://img.shields.io/badge/Power_BI-0B2233?style=flat-square&logo=powerbi&logoColor=5EEAD4" alt="Power BI"> <img src="https://img.shields.io/badge/EasyOCR-0B2233?style=flat-square" alt="EasyOCR">

**Serving · MLOps**
<img src="https://img.shields.io/badge/FastAPI-0B2233?style=flat-square&logo=fastapi&logoColor=5EEAD4" alt="FastAPI"> <img src="https://img.shields.io/badge/Flask-0B2233?style=flat-square&logo=flask&logoColor=5EEAD4" alt="Flask"> <img src="https://img.shields.io/badge/Docker-0B2233?style=flat-square&logo=docker&logoColor=5EEAD4" alt="Docker"> <img src="https://img.shields.io/badge/MLflow-0B2233?style=flat-square&logo=mlflow&logoColor=5EEAD4" alt="MLflow"> <img src="https://img.shields.io/badge/Streamlit-0B2233?style=flat-square&logo=streamlit&logoColor=5EEAD4" alt="Streamlit"> <img src="https://img.shields.io/badge/AWS-0B2233?style=flat-square&logo=amazonwebservices&logoColor=5EEAD4" alt="AWS"> <img src="https://img.shields.io/badge/Vercel-0B2233?style=flat-square&logo=vercel&logoColor=5EEAD4" alt="Vercel">

**Software · Databases**
<img src="https://img.shields.io/badge/.NET-0B2233?style=flat-square&logo=dotnet&logoColor=5EEAD4" alt=".NET"> <img src="https://img.shields.io/badge/Angular-0B2233?style=flat-square&logo=angular&logoColor=5EEAD4" alt="Angular"> <img src="https://img.shields.io/badge/React-0B2233?style=flat-square&logo=react&logoColor=5EEAD4" alt="React"> <img src="https://img.shields.io/badge/Symfony-0B2233?style=flat-square&logo=symfony&logoColor=5EEAD4" alt="Symfony"> <img src="https://img.shields.io/badge/Java-0B2233?style=flat-square&logo=openjdk&logoColor=5EEAD4" alt="Java"> <img src="https://img.shields.io/badge/C%2B%2B_%2F_Qt-0B2233?style=flat-square&logo=qt&logoColor=5EEAD4" alt="C++ / Qt"> <img src="https://img.shields.io/badge/MySQL-0B2233?style=flat-square&logo=mysql&logoColor=5EEAD4" alt="MySQL"> <img src="https://img.shields.io/badge/MongoDB-0B2233?style=flat-square&logo=mongodb&logoColor=5EEAD4" alt="MongoDB"> <img src="https://img.shields.io/badge/Neo4j-0B2233?style=flat-square&logo=neo4j&logoColor=5EEAD4" alt="Neo4j">

<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:06131F,50:14B8A6,100:34D399&height=3&section=header" width="100%" alt=""></p>

## `>` certifications

<details>
<summary><b>NVIDIA · AWS · Hedera · GOMYCODE</b></summary>

<br>

| Certification | Issuer |
|---|---|
| Building Transformer-Based NLP Applications | NVIDIA Deep Learning Institute |
| Building AI Agents with Multimodal Models | NVIDIA Deep Learning Institute |
| Building LLM Applications With Prompt Engineering | NVIDIA Deep Learning Institute |
| Generative AI with Diffusion Models | NVIDIA Deep Learning Institute |
| Rapid Application Development with LLMs | NVIDIA Deep Learning Institute |
| Cloud Foundations | AWS |
| Hedera Certified Foundation (HCF) · Developer Associate (HCDA) · Business Foundation (HBF) | Hedera |
| Software Engineering & Web Development Bootcamp | GOMYCODE |

</details>

<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:06131F,50:14B8A6,100:34D399&height=3&section=header" width="100%" alt=""></p>

## `>` github activity

<div align="center">

<img width="49%" src="https://github-stats-extended.vercel.app/api?username=Yacineeeen&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&bg_color=06131F&title_color=5EEAD4&icon_color=34D399" alt="GitHub statistics">
<img width="40%" src="https://github-stats-extended.vercel.app/api/top-langs/?username=Yacineeeen&layout=compact&theme=tokyonight&hide_border=true&langs_count=8&bg_color=06131F&title_color=5EEAD4" alt="Top languages">

<img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=Yacineeeen&bg_color=06131F&color=5EEAD4&line=34D399&point=E6FFFA&area=true&hide_border=true&custom_title=Contribution%20graph" alt="Contribution graph">

</div>

<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:06131F,50:14B8A6,100:34D399&height=3&section=header" width="100%" alt=""></p>

## `>` contact

<div align="center">

**Looking for a 6-month final-year internship (PFE) in Data Science / AI Engineering — from January 2027**

RAG · Agentic AI · NLP & OCR · Forecasting · MLOps

<a href="https://www.linkedin.com/in/mohamed-yassine-abidi/"><img src="https://img.shields.io/badge/LinkedIn-Mohamed_Yassine_Abidi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:Mohamedyassine.Abidi@Esprit.tn"><img src="https://img.shields.io/badge/Email-Contact_me-0B2233?style=for-the-badge&logo=gmail&logoColor=5EEAD4" alt="Email"></a>

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:06131F,50:0B2233,100:14B8A6&height=110&section=footer" width="100%" alt="">
