# Hi, I'm Raghav Upadhyay 👋

## 🤖 AI Engineer — LLMs · RAG · Production ML

I build **production-grade LLM systems**: RAG pipelines with hybrid retrieval and reranking, hallucination detection, LLM-as-a-judge evaluation, and CI pipelines that fail the build when quality drops. Currently a **Research Collaborator at the University of Arizona** working on vision-based robot navigation, alongside an M.S. in Data Science (May 2026). **Open to full-time AI / ML Engineer roles in the US.**

🔗 [Portfolio](https://raghavupadhyay.org) · 📄 [Paper on arXiv](https://arxiv.org/abs/2605.12898) · 🚀 [Try AskMyDocs live](https://huggingface.co/spaces/raghavupadhyay/askmydocs)

`7+ AI/ML projects` `192+ networks generated` `1 live LLM app` `1 first-author paper — under review, NeurIPS 2026`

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

### 🤖 [Vision-Based Virtual Maze Navigator](https://github.com/raghav-upadhyay2002/Vision-Based-Virtual-Maze-Navigator) — Camera-Only Robot Navigation

An e-puck robot solves an unmapped Webots maze from camera pixels only — no odometry, no map, no distance sensors.

- Seed project for faculty-advised research (Prof. Eungjoo Lee, University of Arizona) targeting **IEEE RA-L**
- Baseline Canny/HSV reactive controller evaluated across **792 trials** on 16 maze layouts (11 train / 5 held-out), surfacing a structural wall-following failure mode

`OpenCV` `Webots (e-puck)` `Canny Edges` `HSV Detection` `Reactive Control` `NumPy`

[Watch demo →](https://drive.google.com/file/d/1d2R76Qy9Kmbr4RCgXTRKCL5U3j1-cjew/view?usp=sharing) · [Read the write-up →](https://github.com/raghav-upadhyay2002/Vision-Based-Virtual-Maze-Navigator/blob/main/RESULTS.md) · [GitHub →](https://github.com/raghav-upadhyay2002/Vision-Based-Virtual-Maze-Navigator)

### 🌐 LLM-Generated Social Networks — Cross-Cultural Study (M.S. Capstone)

**Under review · NeurIPS 2026** — first-author paper, [arXiv:2605.12898](https://arxiv.org/abs/2605.12898)

Formalized four LLM-based tie-formation mechanisms (sequential, global, local, iterative) and generated 192 verified directed networks across 4 cultures × 4 prompt languages × 3 GPT-4.1 tiers × 4 prompting architectures × 2 seeds.

- Political affiliation dominates tie formation under 3 of 4 prompting methods; the global method substitutes age instead
- Model-scale divergence ranking reproduced across all three studies (GPT-4.1 ↔ mini = 0.074, ↔ nano = 0.119)

`GPT-4.1` `NetworkX` `pandas` `Experimental Design`

[Read on arXiv →](https://arxiv.org/abs/2605.12898)

### ✈️ [RUL Prediction with LSTM](https://github.com/raghav-upadhyay2002/RUL-prediction-using-LSTM-for-Aircraft-Engine) — Uncertainty-Aware Predictive Maintenance

Four LSTM architectures benchmarked on NASA C-MAPSS for turbofan Remaining Useful Life.

- **Monte Carlo Dropout + Deep Ensembles** for uncertainty quantification (mean − 2σ risk-adjusted decisions)
- Gradient-based **XAI** with temporal attention heatmaps; ipywidgets dashboard with tiered maintenance alerts and zero-shot cross-dataset transfer

`PyTorch` `TensorFlow` `scikit-learn` `NASA C-MAPSS`

---

## 🗂️ More Projects

| Project | Description | Tech |
|---|---|---|
| [Commonsense Reasoning Eval](https://github.com/raghav-upadhyay2002/-Evaluation-of-Commonsense-Reasoning-Using-Pre-trained-Language-Models) | Benchmarking RoBERTa-MNLI & OPT-1.3B on commonsense tasks (PIQA), zero-shot vs. fine-tuned | Transformers, PyTorch |
| [Hate Speech Detection](https://github.com/raghav-upadhyay2002/Text-Classification) | Text classification for content moderation, 92% accuracy | scikit-learn, NLP |
| [Abstractive Text Summarizer](https://github.com/raghav-upadhyay2002/text-summarizer) | Streamlit app condensing long articles with a distilBART seq2seq model | Hugging Face, distilBART, Streamlit |

Plus smaller ML and annotation work — spam detection, sentiment annotation, and more. [Browse all repositories →](https://github.com/raghav-upadhyay2002?tab=repositories)

---

## 💼 Experience

**Research Collaborator** · University of Arizona — *Aug 2026 – Present*
Advisor: Prof. Eungjoo Lee, School of Electrical, Computing & Software Engineering. Investigating whether a vision-only mobile robot can recognize when its visual evidence is unreliable; built a 16-layout Webots evaluation benchmark and an automated per-frame data-logging pipeline; ran the baseline Canny/HSV controller across 792 trials and uncovered a structural wall-following failure mode.

**Data Analyst Intern** · Sudhir Mehrotra & Associates, Chartered Accountants — *Jan 2025 – Aug 2025*
Built Python ETL pipelines that automated financial workflows; developed a time-series cash-flow forecasting module (+15% accuracy over baseline); automated recurring Excel reporting with Python and VBA.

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

**Computer Vision & Robotics**

![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![Webots](https://img.shields.io/badge/Webots-e--puck-000000?style=flat)

**MLOps & Infra**

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=github-actions&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazon-web-services&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Hugging Face Spaces](https://img.shields.io/badge/HF_Spaces-FFD21E?style=flat&logo=huggingface&logoColor=black)

---

## 🎓 Certifications

- **AI Fluency: Framework & Foundations** — Anthropic (Jun 2026)
- **Claude 101** — Anthropic (Jun 2026)
- **Fundamentals of Accelerated Data Science** — NVIDIA (Oct 2025)
- **AWS Academy Cloud Operations** — Amazon Web Services (Nov 2022)

---

## 📚 Research Interests

- Retrieval-Augmented Generation and grounded, citation-faithful AI
- LLM evaluation: LLM-as-a-judge, hallucination detection, CI-gated quality
- Vision-based robot navigation and failure/reliability detection
- Uncertainty quantification and explainability for deep learning
- LLM-based social simulation and computational social science

---

## 📫 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/raghavupadhya04/)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat&logo=googlechrome&logoColor=white)](https://raghavupadhyay.org)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black)](https://huggingface.co/raghavupadhyay)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:raghav0408upadhyay@gmail.com)
