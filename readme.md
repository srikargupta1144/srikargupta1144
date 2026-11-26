<!--
File: readme.md (GitHub profile README for srikargupta1144)
Description: Public profile page: role, featured projects, experience, skills, awards.
Created by: Srikar Gupta
Created date:
Updated by: Srikar Gupta
Updated date: 2026-11-26
Change log:
  2026-11-26  Srikar Gupta  Voice RAG Assistant and Video RAG Search featured; experience,
                            skills and awards aligned with the current resume; languages added.
-->

# Srikar Tadakamalla

**AI / ML Engineer** building LLM, speech and retrieval systems that run in production, not just in notebooks. I take a problem from data preparation and model choice through evaluation to a deployed, tested Python service on Azure and Kubernetes.

Associate AI Engineer at **Centific** | B.Tech, Artificial Intelligence & Data Science, Woxsen University | Co-inventor on a published vehicle-safety patent

Portfolio: [srikargupta1144.github.io/srikar_res.github.io](https://srikargupta1144.github.io/srikar_res.github.io/) | [LinkedIn](https://www.linkedin.com/in/srikar-tadakamalla-1a5a43221/) | [Email](mailto:srikartadakamalla22@gmail.com)

---

## Featured Projects

### [Voice RAG Assistant](https://github.com/srikargupta1144/voice-rag-assistant)

Ask a question out loud about a set of documents and hear a cited answer, or an honest "not found". Runs entirely on a CPU laptop.

- **Pipeline:** faster-whisper speech-to-text, query clean-up, hybrid retrieval (FAISS with BGE embeddings plus BM25, fused with reciprocal rank fusion, then a cross-encoder re-ranker), an evidence gate, grounded answers from Llama 3.2 3B through Ollama, and Piper speaking the answer sentence by sentence over a WebSocket.
- **Measured:** Recall@5 rose from 0.933 with dense search alone to 1.000 with hybrid search and re-ranking (MRR 0.978); all 5 unanswerable test questions were declined; every citation pointed to the right source.
- **Engineering:** FastAPI, 259 unit tests at 95 percent coverage plus functional tests with the real models and end-to-end tests with Ollama, and a GitHub Actions gate that fails the build when Recall@5 drops.

`Python` `FastAPI` `WebSocket` `faster-whisper` `FAISS` `BM25` `LlamaIndex` `Ollama` `Piper` `pytest` `GitHub Actions`

### Video RAG Search

Ask questions about hours of video and get answers with timestamps and clips. (Repository being prepared for publication.)

- Turned raw video into searchable scene records with faster-whisper, YOLO11 tracking, grounded captions and OCR, indexed in Qdrant for hybrid search (BGE dense, BM25 sparse and SigLIP image vectors fused with RRF) with a cross-encoder re-ranker and a LoRA-tuned variant.
- A LangGraph agent routes each question to semantic retrieval, SQL counting over detected events, or a visual re-check, and answers only from evidence.
- FastAPI gateway with JWT auth, rate limits and a semantic cache; Docker and Kubernetes; PII redaction at write time; Prometheus and Grafana; 116 unit tests and a CI gate on Recall@5.

`Python` `Qdrant` `LangGraph` `FastAPI` `YOLO11` `SigLIP` `Docker` `Kubernetes` `Prometheus`

---

## Experience

### Associate AI Engineer, Centific (Oct 2024 - Present)

- **Healthcare Speech + LLM Pipeline:** doctor-patient recordings through Whisper transcription and speaker diarization, redaction of sensitive details, and GPT-4o flagging of sensitive clinical topics, so clinicians receive structured notes instead of hours of audio.
- **LLM Dataset Classification:** compared open-source (Gemma, Moondream) and closed (GPT-4o, Gemini) models with zero-shot and few-shot prompts, tuned prompts and temperature for stable labels, and shipped the winner as Python microservices inside ETL/ELT pipelines with lineage and quality checks.
- **PII Detection for an LLM Agent Platform:** Presidio, GLiNER, an LLM fallback and custom recognizers for financial, identity and healthcare data, with consistent fake values across datasets. The anonymized data powers a reinforcement-learning environment where an agent answers questions through MCP tools, running on AKS.
- **Pseudonym Consistency at Scale:** traced why one real name could receive several different fakes, wrote the rules that fix it, and built parallel repair tooling with dry runs, change logs and rollback. Applied to 33 production tables (5.4M+ cells) with every table backed up and verified, backed by 2,500+ automated tests, and cut database storage from 297 GB to 210 GB.
- **Multi-Model Video Inference:** video pre-annotation pipeline running YOLOv11, Grounding DINO, a vision-language model and pose models in parallel on Apache Ray and Ray Serve across CPU and GPU, merged into one result per video for human review.
- **Real-time Video AI:** perimeter-breach and crowd-counting services on live RTSP streams with region-of-interest logic and RabbitMQ; MediaMTX to replay recorded footage as live cameras for testing.
- **Credit Risk ML:** credit-risk (XGBoost) and loan-default early-warning (Balanced Random Forest) models, from data cleaning and feature engineering to IFRS 9 Expected Loss with PD, LGD and EAD.

### AI & ML Research Intern, IIT Hyderabad (Feb 2024 - Aug 2024)

- CNN and LSTM models (TensorFlow) on GRACE satellite time series to study groundwater trends in the Ganga basin.

### Machine Learning Intern, Exposys Data Labs (Dec 2023 - Jan 2024)

- Customer segmentation with K-means clustering for targeted marketing insights.

---

## Technical Skills

| Area | Skills |
| --- | --- |
| LLMs and GenAI | GPT-4o, Gemini, open-source LLMs (Gemma, Moondream, Cosmos Reason 7B, Llama), Hugging Face, prompt engineering (zero-shot, few-shot), RAG, hybrid search, re-ranking, LangGraph, MCP |
| Vector search | Embeddings (BGE, SigLIP), FAISS, Qdrant, BM25, reciprocal rank fusion, semantic caching |
| Voice and NLP | Speech-to-text (Whisper, faster-whisper), text-to-speech (Piper), speaker diarization, NER (Presidio, GLiNER), PII redaction, LLM-based classification |
| ML and DL | Python, NumPy, Pandas, scikit-learn, PyTorch, TensorFlow, XGBoost, feature engineering, model evaluation |
| Vision | YOLOv11, Grounding DINO, pose estimation, OpenCV, RTSP, MediaMTX |
| Deployment | FastAPI, REST and WebSocket APIs, Docker, Kubernetes (AKS), Azure (Blob Storage, Key Vault, Monitor), Apache Ray, Ray Serve, RabbitMQ, SQL Server, Databricks, Prometheus, Grafana |
| Quality | pytest, coverage gates, CI quality gates on retrieval metrics, GitHub Actions, data lineage |

---

## Earlier Projects

| Project | Summary |
| --- | --- |
| [NLP Sentiment API for Amazon Reviews](https://github.com/srikargupta1144/NLP-Driven-Sentiment-API-for-Amazon-Reviews) | Sentiment classification of product reviews served through an API |
| [Insurance Charge Prediction App](https://github.com/srikargupta1144/Insurance-Prediction-Streamlit-app) | Streamlit app with a PyCaret model for real-time insurance charge prediction |
| [Quora Question Pairs](https://github.com/srikargupta1144/NLP_Question_Pairs) | Semantic similarity detection for duplicate questions with NLP preprocessing |
| [Real-time Face Detection](https://github.com/srikargupta1144/Real-time-face-detection-using-opencv) | Live face detection with OpenCV |
| [Aluminium Domain Chatbot](https://github.com/srikargupta1144/Acatalyst-Aluminium-chatbot) | Domain chatbot built in Python |

---

## Patent and Awards

- **Star Award, Centific:** recognized for delivery and impact on AI platform projects.
- **Published Patent:** Vehicle Proximity Alert System for Car Door Openings (co-inventor).
- **Best Implementation Award:** national-level hackathon, OIST Bhopal.

## Certifications

- Certified System Administrator, ServiceNow
- Exploratory Data Analysis for Machine Learning (IBM)
- Databases and SQL for Data Science with Python (IBM)

## Languages

English (professional), Telugu (native), Hindi (conversational)
