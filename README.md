# Nikola Lichovski

*Data Scientist at A1 Macedonia · Skopje, North Macedonia*  
*BSc Computer Science, FINKI (Ss. Cyril and Methodius University), 2027*

**Abstract.** I build machine learning that has to survive contact with production, and I study how language models behave when you push on them. By day: customer-renewal models, data pipelines, and the unglamorous debugging that keeps scheduled models honest. In research: LLM evaluation and interpretability, with a strong preference for proper controls. Main finding so far: an effect that looks large against one baseline can vanish against the right ones.

---

### 1 · Production

Renewal prediction for convergent telecom customers, from data extraction to predicted probabilities that feed marketing campaigns: a two-stage XGBoost pipeline with Bayesian hyperparameter tuning, running on Azure ML and Synapse.

Also: voicebot integration with a vendor team, browser automation of trouble-ticket handling with Playwright, and migration of legacy pipelines to Azure ML SDK v2.

### 2 · Research

- **Does removing refusal make a model more sycophantic?** Bachelor's thesis. Pre-registered and externally time-stamped; 40 energy-matched random-direction controls; 3 models; 3,000 questions × 47 model conditions per model; all on a 6 GB laptop GPU. Short answer: not in general, and without proper controls you'd conclude it sometimes does. *(Code and data coming in 2027.)*

- **Can LLMs count?** [Paper](https://bilten.smm.org.mk/index.php/bilten/article/view/2003) · [Code](https://github.com/NikolaLichovski/LLMs-And-Formal-Languages). GPT-4o mini and Gemini tested on regular languages with modular conditions: they approximate counting rather than execute it. *Matematichki Bilten*, 2026.

### 3 · Methods

**ML & stats:** PyTorch · Hugging Face Transformers · Accelerate · bitsandbytes (4-bit quantization) · XGBoost · scikit-learn · statsmodels · SciPy · pandas · NumPy · Matplotlib

**LLM tooling:** LangChain · ChromaDB · Ollama · sentence-transformers · activation hooks / directional ablation

**Data & MLOps:** Azure ML (SDK v2) · Azure Synapse · MLflow · DuckDB · SQL · PostgreSQL · Kafka · Docker Compose

**Engineering:** Python · Playwright · pytest · Git (GitHub, GitLab, Bitbucket) · Streamlit · REST APIs

**Other technologies:** Java (Spring Boot) · C# (ASP.NET, WinForms) · JavaScript · LaTeX

### 4 · Limitations

One author, one 6 GB GPU, and a habit of asking "compared to what?"

---

### References

[LinkedIn](https://www.linkedin.com/in/nikola-lichovski-171b89387/)
