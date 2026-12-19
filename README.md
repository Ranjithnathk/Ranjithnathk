<p align="center">
<img src="./assets/banner.svg" width="100%" alt="Ranjithnath Karunanidhi - AI Engineer · Data Scientist · Data Analyst. Production RAG, Agentic AI, Machine Learning, Data Analytics. Illustration of a developer building at a laptop, linked to an animated diagram: Data Pipelines and Knowledge Base flow into an Agentic AI &amp; RAG core, then out to LLM Evaluation, ML Risk Models, and BI &amp; Analytics." />
</p>

<h3 align="center">AI Engineer · Data Scientist · Data Analyst</h3>

<p align="center">
<b>AI Engineer @ ViMee Technologies</b> · <b>6+ years across GenAI, Machine Learning, Data Engineering &amp; Analytics</b><br/>
<b>M.S. Information Systems, Northeastern University '26</b>
</p>

<p align="center">
<a href="https://www.linkedin.com/in/ranjithnathk/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:ranjithnathk96@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://public.tableau.com/app/profile/ranjithnath.k/viz/EV_Analytics_Dashboard/EV_Analytics_Dashboard"><img src="https://img.shields.io/badge/Tableau_Public-E97627?style=for-the-badge&logo=tableau&logoColor=white" alt="Tableau Public" /></a>
</p>


---

## 👋 About Me

Hi, I'm **Ranjithnath**, an **AI Engineer at ViMee Technologies** (Irving, TX). I bring **6+ years of experience** across financial services and telecom, first as a **Data Analyst at Tata Consultancy Services** and then as a **Data Scientist at Temenos**. After that I earned my **Master of Science in Information Systems at Northeastern University** (2024–2026), where I built multi-agent RAG systems, LLM-powered document intelligence, and real-time data platforms.

My work spans the full data-to-AI lifecycle:

- 🤖 **AI & Generative AI:** production RAG pipelines (chunking, embeddings, vector search, re-ranking), agentic workflows with LangGraph, function calling and structured outputs, prompt engineering, fine-tuning, and LLM evaluation
- 📊 **Data Science, ML & Statistical Analysis:** Random Forest models for fraud and credit risk, churn prediction, customer segmentation, statistical analysis, and deep learning
- 🛠️ **Data Engineering:** Python and SQL pipelines (CTEs, window functions, stored procedures, query optimization), Snowflake, dbt, Airflow, Spark, and Databricks lakehouses
- 📈 **Analytics & BI:** self-service Power BI and Tableau KPI dashboards for operational reporting, churn, ARPU, and NPS

I care most about **turning data into reliable, measurable outcomes**, whether that's a grounded RAG answer with citations or a dashboard that replaces hours of manual reporting.

---

## 🚀 Featured Projects

| Project | What it does | Stack |
|---|---|---|
| **[SignalFlowAI](https://github.com/Ranjithnathk/SignalFlowAI)** | Decision intelligence platform (graduate capstone). Turns **43M Amazon reviews** into **828K high-confidence operational complaints**, then uses LangGraph agents to retrieve evidence and write 5-section decision briefs with a verification step. Evaluated with the RAGalyst framework: retrieval relevance **0.94**, answerability **1.00**, answer correctness **0.86**, faithfulness **0.82**. | Snowflake · Snowflake Cortex Search · dbt · Airflow · AWS S3 · LangGraph · GPT-4o · Streamlit |
| **[Logistics & Supply Chain Risk Assistant](https://github.com/Ranjithnathk/Logistics-Supply-Chain-Risk-AI-FDE-Assistant)** | LangGraph agent that lets dispatchers "chat with their data." It combines fleet telemetry from **SQL Server** (read-only view), live weather from the **Open-Meteo API**, and **SOPs from Pinecone**, then returns an executive summary and an SOP-cited action plan. Every tool call is written to an audit log, and GitHub Actions deploys it to a GCP VM. | LangGraph · Pinecone · SQL Server · Streamlit · Gemini / OpenAI / DeepSeek / Ollama · GitHub Actions · GCP |
| **[ClauseWise](https://github.com/Ranjithnathk/ClauseWise)** | Full-stack multi-LLM RAG assistant for legal documents. Upload PDFs, pick a model (GPT-4o, Gemini, Llama 3, Mistral, DeepSeek), and get citation-backed answers. Includes login/signup auth, a FastAPI backend, and Docker + GitHub Actions deployment to GCP Cloud Run. | LangChain · FAISS · FastAPI · Streamlit · JWT · SQLAlchemy · Docker · GCP Cloud Run |
| **[HeyDocAI – Medical Report Explainer](https://github.com/Ranjithnathk/HeyDoc-AI-RAG-Medical-Report-Explainer)** · [Project page](https://ranjithnathk.github.io/HeyDoc-AI-RAG-Medical-Report-Explainer/) | RAG app that explains radiology reports in plain English at three levels, extracts findings into structured JSON, and answers questions with page-level citations from trusted references. On a 10-question eval it reached **90% citation coverage**, **90% evidence availability**, and **100% citation coverage when evidence was found**. | OpenAI GPT · OpenAI Embeddings · RAG · Python · GitHub Pages |
| **[MedStream – Real-Time Healthcare Analytics](https://github.com/Ranjithnathk/MedStream_Real_Time_Healthcare_Analytics)** | Real-time healthcare data platform on Azure. Streaming patient encounters arrive through Event Hubs and batch clinical and claims data through ADF. Databricks/Spark processes both into a **Bronze → Silver → Gold** lakehouse, and Power BI dashboards cover department, organization, and payer analytics. | Azure Event Hubs (Kafka) · ADF · ADLS Gen2 · Databricks · Spark · Synapse Serverless SQL · Power BI |
| **[Money on the Table](https://github.com/Ranjithnathk/MoneyOnTheTable)** | Team hackathon project (Grok Bot Hackathon, Massachusetts Infrastructure, Schools track, Dec 2026). Screens **141 Boston Public Schools buildings** against state (MSBA) co-funding rules, matches them to city capital projects, and turns evidence packs into reviewed Statements of Interest. A plain-Python validator rejects any drafted sentence that isn't backed by cited evidence. | Python · Streamlit · Rule-based eligibility engine · Evidence validation · Audit logging |

<details>
<summary><b>📂 More projects</b></summary>

<br/>

| Project | Summary | Stack |
|---|---|---|
| [Telco Customer Churn – End-to-End ML](https://github.com/Ranjithnathk/Customer_churn) | XGBoost churn model served through FastAPI with a Gradio UI, tracked in MLflow, containerized with Docker, and deployed on AWS ECS Fargate behind an ALB via GitHub Actions | XGBoost · FastAPI · MLflow · Docker · AWS ECS |
| [Kidney Disease Classification – MLOps Pipeline](https://github.com/Ranjithnathk/Kidney-Disease-Classification-Deep-Learning-MLOps-Pipeline) | CNN-based CT classification built as a modular MLOps pipeline with DVC, MLflow, Docker, and GitHub Actions | TensorFlow · DVC · MLflow · Docker |
| [CleanFlowRL](https://github.com/Ranjithnathk/CleanFlowRL) | Reinforcement-learning agent that learns which data-cleaning steps to apply. Q-learning with ε-greedy reached an average reward of **0.524**, compared with **0.067** for the baseline. | Python · Q-learning · MDP design |
| [Fine-Tuning a Large Language Model](https://github.com/Ranjithnathk/Fine-Tuning-a-Large-Language-Model) | LoRA fine-tuning of DistilBERT for medical specialty classification of clinical transcriptions, with hyperparameter search and baseline comparison | Hugging Face PEFT · LoRA · DistilBERT |
| [Electric Vehicle Analytics Dashboard](https://github.com/Ranjithnathk/Electric-Vehicle-Analytics-Dashboard) · [Tableau Public](https://public.tableau.com/app/profile/ranjithnath.k/viz/EV_Analytics_Dashboard/EV_Analytics_Dashboard) | Interactive Tableau dashboard on US EV adoption: KPIs, state map, manufacturer rankings, and BEV vs PHEV split | Tableau · Data visualization |
| [Patient Management System Dashboard](https://github.com/Ranjithnathk/Patient-Management-System) | Power BI dashboard for hospital waitlists by case type, specialty, and time band, with drill-downs | Power BI |
| [EasePlease-GenAI](https://github.com/Ranjithnathk/EasePlease-GenAI) | GenAI chatbot with Pinecone retrieval, deployed on AWS EC2/ECR through GitHub Actions | LangChain · Flask · OpenAI · Pinecone · AWS |

</details>

---

## 🧰 Tech Stack

**🤖 AI & Generative AI**
![RAG Pipelines](https://img.shields.io/badge/RAG_Pipelines-6B3FA0?style=flat-square) ![Agentic Workflows](https://img.shields.io/badge/Agentic_Workflows-6B3FA0?style=flat-square) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square) ![OpenAI GPT-4o](https://img.shields.io/badge/OpenAI_GPT--4o-412991?style=flat-square&logo=openai&logoColor=white) ![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![Function Calling](https://img.shields.io/badge/Function_Calling-6B3FA0?style=flat-square) ![Structured Outputs](https://img.shields.io/badge/Structured_Outputs-6B3FA0?style=flat-square) ![Re-ranking](https://img.shields.io/badge/Re--ranking-6B3FA0?style=flat-square) ![Fine-Tuning (LoRA / PEFT)](https://img.shields.io/badge/Fine--Tuning_(LoRA_/_PEFT)-FFD21E?style=flat-square) ![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering-6B3FA0?style=flat-square) ![Vector Search](https://img.shields.io/badge/Vector_Search-0078D4?style=flat-square) ![FAISS](https://img.shields.io/badge/FAISS-0078D4?style=flat-square) ![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square) ![LLM Evaluation](https://img.shields.io/badge/LLM_Evaluation-6B3FA0?style=flat-square)

**📊 Data Science, ML & Statistics**
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![Random Forest](https://img.shields.io/badge/Random_Forest-F7931E?style=flat-square) ![XGBoost](https://img.shields.io/badge/XGBoost-0099C6?style=flat-square) ![Statistical Analysis](https://img.shields.io/badge/Statistical_Analysis-2E7D32?style=flat-square) ![Fraud & Credit Risk Modeling](https://img.shields.io/badge/Fraud_&_Credit_Risk_Modeling-2E7D32?style=flat-square) ![Customer Segmentation](https://img.shields.io/badge/Customer_Segmentation-2E7D32?style=flat-square) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white) ![DVC](https://img.shields.io/badge/DVC-945DD6?style=flat-square&logo=dvc&logoColor=white)

**🛠️ Data Engineering & Pipelines**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL: CTEs · Window Functions · Stored Procedures · Query Optimization](https://img.shields.io/badge/SQL:_CTEs_·_Window_Functions_·_Stored_Procedures_·_Query_Optimization-4479A1?style=flat-square) ![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white) ![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white) ![Apache Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white) ![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white) ![Azure Databricks](https://img.shields.io/badge/Azure_Databricks-EF3E42?style=flat-square&logo=databricks&logoColor=white) ![Kafka / Event Hubs](https://img.shields.io/badge/Kafka_/_Event_Hubs-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![SQL Server (T-SQL)](https://img.shields.io/badge/SQL_Server_(T--SQL)-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)

**📈 Analytics & BI**
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) ![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white) ![KPI & Self-Service Dashboards](https://img.shields.io/badge/KPI_&_Self--Service_Dashboards-0F6CBD?style=flat-square)

**☁️ Cloud, Serving & DevOps**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

## 💼 Experience

### 🤖 AI Engineer — ViMee Technologies · Irving, TX
*Dec 2026 – Present*
- Designed and built production **Retrieval-Augmented Generation (RAG)** pipelines with chunking, embeddings, vector search, and re-ranking.
- Implemented **Agentic AI workflows** that route user requests to relevant tools using prompt engineering, function calling, structured outputs, and fine-tuning.

### 📊 Data Scientist — Temenos Pvt Ltd · India
*Feb 2022 – Jul 2024*
- Reduced research lookup time by **60%** by building a Python RAG application (LangChain, LLMs, Vector DBs) over **750+ unstructured documents**, with tuned chunking, embedding retrieval, and evaluation.
- Protected **$180M in at-risk assets annually** by mining large-scale transaction data with Python/SQL pipelines and building **Random Forest** ML models for fraud and credit risk.
- Saved **20 hours/month** of manual reporting by building SQL views, stored procedures, and **Power BI** dashboards tracking STP rates, exceptions, and operational KPIs.

### 📈 Data Analyst — Tata Consultancy Services · India
*Jun 2018 – Feb 2022*
- Accelerated operational SQL query runtime from **45 minutes to 4 minutes** by optimizing complex subqueries into CTEs, window functions, and stored procedures, and by adding indexes.
- Eliminated **25 hours/week** of manual work with Python and SQL pipelines that extracted, transformed, and validated **5M+ records** across multiple data sources, automating data quality checks and validation for customer segmentation analysis.
- Replaced **15+ manual Excel reports** with self-service **Tableau** KPI dashboards for churn, ARPU, and NPS reporting.

---

## 🎓 Education

| Degree | Institution | Period |
|---|---|---|
| **Master of Science in Information Systems** | Northeastern University, Boston, MA | Sep 2024 – May 2026 |
| **Bachelor of Technology in Mechanical Engineering** | SASTRA University, Thanjavur, India | Jun 2015 – May 2018 |


---

## 📊 GitHub Activity

<p align="center">
<img src="https://github-readme-stats.vercel.app/api?username=Ranjithnathk&show_icons=true&theme=tokyonight&hide_border=true&hide_rank=true" height="170" alt="GitHub stats" />
</p>


---

## 🎯 Open To

**AI Engineer · Generative AI / ML Engineer · Data Scientist · Data Engineer · Data Analyst roles**

I'm looking for roles where I can take AI and data systems from idea to production, covering evaluation, deployment, and measurable business impact.

---

## 📬 Let's Connect

<p align="center">
<a href="https://www.linkedin.com/in/ranjithnathk/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:ranjithnathk96@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://github.com/Ranjithnathk"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</p>

<p align="center"><i>Thanks for stopping by. Feel free to reach out!</i></p>
