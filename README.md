# Hi, I'm Raghav Upadhyay 👋

## 🤖 AI Engineer — LLMs · RAG · Production ML

I build **production-grade LLM systems**: RAG pipelines with hybrid retrieval and reranking, hallucination detection, LLM-as-a-judge evaluation, and CI pipelines that fail the build when quality drops. M.S. Data Science @ University of Arizona (May 2026). **Open to full-time AI / ML Engineer roles in the US.**

🔗 [Portfolio](https://raghavupadhyay.org) · [LinkedIn](https://www.linkedin.com/in/raghavupadhya2002/) · 🚀 [Try AskMyDocs live](https://huggingface.co/spaces/raghavupadhyay/askmydocs)

---

## 🚀 Flagship Projects

### 🔍 [AskMyDocs](https://github.com/raghav-upadhyay2002/AskMyDocs) — Production-Grade RAG with CI-Gated Evaluation
**[▶ Live demo on Hugging Face Spaces](https://huggingface.co/spaces/raghavupadhyay/askmydocs)**

Ask questions over your PDFs and get grounded, citation-tagged answers.
- **Hybrid retrieval**: ChromaDB vector similarity (60%) + BM25 keyword scoring (40%), re-ranked top-10 → top-3 with a cross-encoder (`ms-marco-MiniLM-L-6-v2`)
- **Hallucination detection** flags any answer lacking inline citations; versioned prompt templates (default / strict / concise)
- **LLM-as-a-judge eval harness** (faithfulness, relevance, citation rate) wired into **GitHub Actions** — the build fails if faithfulness < 0.70, relevance < 0.70, or citation rate < 0.80
- Swappable modules: loader · chunker · embedder · vectorstore · reranker · llm · prompts · pipeline

`Python` `LLaMA (Groq)` `ChromaDB` `BM25` `Cross-Encoder` `GitHub Actions` `Gradio`

### 🌐 LLM-Generated Social Networks — Cross-Cultural Study (M.S. Capstone)
Replicated and extended an **ICWSM 2025** paper (Chang et al.) on whether LLMs generate structurally realistic social networks.
- 4 prompting methods × 4 cultures × 4 prompt languages × 3 GPT-4.1 model tiers × 2 seeds = **96+ verified conditions**
- Quantified inter-model divergence via pairwise edge distance (4.1↔mini = 0.074, 4.1↔nano = 0.119); identified **political affiliation as the dominant homophily dimension**

`OpenAI API (GPT-4.1)` `NetworkX` `pandas` `Matplotlib`

### ✈️ [RUL Prediction with LSTM](https://github.com/raghav-upadhyay2002/RUL-prediction-using-LSTM-for-Aircraft-Engine) — Uncertainty-Aware Predictive Maintenance
Four LSTM architectures benchmarked on NASA C-MAPSS for turbofan Remaining Useful Life.
- **Monte Carlo Dropout + Deep Ensembles** for uncertainty quantification (mean − 2σ risk-adjusted decisions)
- Gradient-based **XAI** with temporal attention heatmaps; ipywidgets dashboard with tiered maintenance alerts and zero-shot cross-dataset transfer

`PyTorch` `TensorFlow` `scikit-learn` `NASA C-MAPSS`

---

## 🗂️ More Projects

| Project | Description | Tech |
|---|---|---|
| [Commonsense Reasoning Eval](https://github.com/raghav-upadhyay2002/-Evaluation-of-Commonsense-Reasoning-Using-Pre-trained-Language-Models) | Benchmarking RoBERTa-MNLI & OPT-1.3B on commonsense tasks (PIQA) | Transformers, PyTorch |
| [Hate Speech Detection](https://github.com/raghav-upadhyay2002/Text-Classification) | Text classification for content moderation, 92% accuracy | scikit-learn, NLP |
| [Text Summarizer](https://github.com/raghav-upadhyay2002/text-summarizer) | Automatic text summarization pipeline | Python, NLP |
| [Spam Detector](https://github.com/raghav-upadhyay2002/Spam-Detector-Annotation) | Email spam classification with annotation methodology | Naive Bayes, NLP |

---

## 🧠 Stack

**LLMs & RAG**

![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat&logo=openai&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![ChromaDB](https://img.shields.io/badge/ChromaDB-5C2D91?style=flat)
![LangChain-free](https://img.shields.io/badge/RAG_from_scratch-0A0A0A?style=flat)

**ML / Deep Learning**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)

**MLOps & Infra**

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=github-actions&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazon-web-services&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Hugging Face Spaces](https://img.shields.io/badge/HF_Spaces-FFD21E?style=flat&logo=huggingface&logoColor=black)

---

## 📚 Research Interests

- Retrieval-Augmented Generation and grounded, citation-faithful AI
- LLM evaluation: LLM-as-a-judge, hallucination detection, CI-gated quality
- Uncertainty quantification and explainability for deep learning
- LLM-based social simulation and computational social science

---

## 📫 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/raghavupadhya2002/)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat&logo=googlechrome&logoColor=white)](https://raghavupadhyay.org)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:raghav0408upadhyay@gmail.com)
