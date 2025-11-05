# 🧠 Content Consumption Analyzer  
### _AI-Powered Mental Health Insights from YouTube Watch History_  

---

## 📋 Overview  
This project is an **AI-driven web application** that analyzes your **YouTube watch history** to uncover patterns in your digital consumption behavior.  
It uses **Gemini API**, **Flask**, and **RAG (Retrieval-Augmented Generation)** models to classify watched content, generate behavioral summaries, and deliver **psychological insights** — helping users build healthier online habits.

---

## 🎯 Key Objectives  
- 📊 **Parse and analyze YouTube watch history** (HTML/CSV).  
- 🧩 **Categorize videos** by themes like education, entertainment, self-help, etc.  
- 🧠 **Generate psychological analysis** from viewing patterns.  
- 💬 Provide **AI-generated insights** on mental well-being and attention span.  
- 🌐 Deliver all results through a **simple Flask web interface**.  

---

## ⚙️ Tech Stack  

| Category | Technologies |
|:----------|:-------------|
| **Backend Framework** | Flask (Python) |
| **AI & NLP Models** | Google Gemini API, RAG, Sentence Transformers |
| **Data Processing** | Pandas, NumPy |
| **Machine Learning** | Torch, FAISS |
| **Frontend** | HTML, CSS, JavaScript |
| **Environment Management** | python-dotenv |
| **APIs** | Flask-CORS for cross-origin access |

---

## 🧩 Workflow  

### 1️⃣ Upload  
Users upload their YouTube **`watch-history.html`** file exported from Google Takeout.  

### 2️⃣ Data Parsing  
The app converts the raw HTML into a structured **CSV file** using the custom `WatchHistoryParser` module.  

### 3️⃣ Classification  
Videos are analyzed and categorized using NLP-based classifiers to determine the **dominant content themes**.  

### 4️⃣ Behavioral Summary  
Generates a summary like:  
> “User watched: 40% educational, 25% entertainment, 20% motivational, 15% music.”  

### 5️⃣ Psychological Insight  
The **RAG model** and **Gemini API** interpret the summary to produce a **mental health and attention profile**, e.g.:  
> “You show curiosity and a growth mindset but need balanced screen time.”  

---

## 🧠 Core Features  

✅ **AI-Driven Content Classification** – Understands what kind of videos dominate your watch pattern.  
✅ **RAG + Gemini Integration** – Generates context-aware mental health insights.  
✅ **Automated Report Generation** – Summaries and analysis saved as `.txt` and `.json`.  
✅ **Lightweight Flask Web App** – Easy to deploy locally or on cloud.  
✅ **Real-Time Visualization Ready** – Insights can be integrated with charts or dashboards.  

