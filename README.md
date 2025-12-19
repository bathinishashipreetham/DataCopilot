# DataCopilot  
**Ask your database anything. Get SQL, insights, and visualizations instantly.**

---

## 📌 Overview  
DataCopilot is an AI-powered assistant that converts **natural language queries → SQL → insights** using LLMs, Azure/GCP, and Streamlit.

It enables non-technical users to explore enterprise data without writing SQL or relying on data teams.

---

## ✨ Features  
- 💬 **Natural Language → SQL** (schema-aware generation)  
- 🧠 **LLM-powered schema understanding**  
- 🔐 **SQL guardrails** (blocks DROP/DELETE/ALTER)  
- 📊 **Auto-generated charts & visualizations**  
- 📈 **Trend detection and anomaly analysis**  
- 📝 **Insight summaries from LLM**  
- 🧾 **Downloadable reports**  
- ☁ **Supports Azure SQL & Google BigQuery**  

-----------------------------------------------------------

## 🏗 Architecture  

                          ┌───────────────────────────┐
                          │        User Interface      │
                          │      (Streamlit Web App)   │
                          └──────────────┬────────────┘
                                         │
                                         ▼
                          ┌───────────────────────────┐
                          │  Query Processing Layer    │
                          │   - Input parsing          │
                          │   - Intent detection       │
                          └──────────────┬────────────┘
                                         │
                                         ▼
                       ┌────────────────────────────────────┐
                       │         LLM Intelligence Layer      │
                       │-------------------------------------│
                       │  • NL → SQL Generator (OpenAI/Gemini│
                       │  • Query optimization agent         │
                       │  • Data insight summarizer          │
                       │  • Error correction agent           │
                       └─────────────────┬──────────────────┘
                                         │
                                         ▼
                     ┌────────────────────────────────────────┐
                     │         Database Execution Layer        │
                     │-----------------------------------------│
                     │  • PostgreSQL / BigQuery / Snowflake    │
                     │  • Safe-guarded SQL executor            │
                     │  • Query cost estimation                │
                     └──────────────────┬──────────────────────┘
                                        │
                                        ▼
                       ┌────────────────────────────────────┐
                       │       Analytics & Visualization     │
                       │-------------------------------------│
                       │  • Dataframes                        │
                       │  • Auto-generated charts             │
                       │  • Statistical summaries             │
                       └────────────────────────────────────┘


--------------------------------------------------------------

## ⚙️ Tech Stack  

### **AI / LLM**
- OpenAI API / Azure OpenAI  
- LangChain  
- Prompt Templates  
- LLM Insight Engine  

### **Backend**
- Python  
- FastAPI  
- SQLAlchemy  

### **Cloud**
- Azure SQL  
- Google BigQuery  
- Azure App Service  

### **Frontend**
- Streamlit  

---

## 📁 Folder Structure  

datacopilot/
│
├── app/
│   ├── main.py                  # Streamlit UI entry
│   ├── pages/
│   │   ├── query.py
│   │   ├── insights.py
│   │   └── admin.py
│   ├── components/
│   │   ├── header.py
│   │   ├── sidebar.py
│   │   └── charts.py
│   ├── utils/
│   │   ├── helpers.py
│   │   ├── validators.py
│   │   ├── sql_formatter.py
│   │   └── logger.py
│   └── styles/
│       └── style.css
│
├── core/
│   ├── llm/
│   │   ├── nlp_to_sql.py            # LLM SQL generator
│   │   ├── summarizer.py            # insight generation
│   │   ├── optimizer.py             # query optimizer agent
│   │   └── error_fix.py             # SQL error correction
│   │
│   ├── pipeline/
│   │   ├── query_pipeline.py
│   │   └── insight_pipeline.py
│   │
│   └── security/
│       ├── sanitizer.py

---

## 🚀 Getting Started

### **1. Clone the Repository**
```bash
git clone https://github.com/your-username/datacopilot.git
cd datacopilot

2. Install Dependencies

pip install -r requirements.txt

3. Add Enviroment Varibales
create a .env file

OPENAI_API_KEY=your_key
AZURE_SQL_CONNECTION=your_connection_string
BIGQUERY_PROJECT_ID=your_project_id
BIGQUERY_CREDENTIALS=path/to/credentials.json



