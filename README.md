<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Kenneth Sarip: machine learning, AI agents, and products for science. A DNA helix whose codons spell KENNETH.">
</picture>

<sub>The helix is real genetic code, and if you translate it into amino acids it spells my name.</sub>

I'm an EECS + Business student in **UC Berkeley's M.E.T. program**, and I build machine learning models, AI agents, and products for **biology**.

### Experience

Since October 2026 I've been the Machine Learning Team Lead (Contract) at **DrugRepAI**, where I lead a 10-person R&D team designing models that link genes to diseases and can explain why, so that approved drugs can be matched to new conditions.

I spent the summer of 2026 as a software engineering intern at **Rubi Labs**, a company that makes carbon-negative textiles. I shipped the platform they use for enzyme engineering, got an LLM extractor to 98% field accuracy, and built an assay pipeline that turned two hours of lab data analysis into two minutes.

Before that, I was a Machine Learning Engineer (Contract) at **NeuroAge Therapeutics** from February to May 2026. I trained a model that predicts a person's biological age from their blood proteins, using data from 50k UK Biobank participants. It was off by 4.75 years on average, and I was able to go from 1,460 proteins down to 10 features while keeping 96% of the baseline R².

I got my start in research at **Stanford** in the summer of 2025, studying whether near-infrared light could stand in for an MRI when tracking the fluid that flows around the brain. At Berkeley, I was also External Vice President of **Computational Biology @ Berkeley** in 2026, where I pitched labs and bio software companies and brought in 6 contracted projects for 36 students.

### Science and health projects

| Project | What it is | Stack |
|---|---|---|
| [**Query-to-Chart Agent**](https://github.com/kennethsarip/query-to-chart-agent) | Ask a question about clinical trials in plain English and get back a chart with its sources. The LLM only plans the analysis, while regular code computes every number and runs 15 checks on the result | FastAPI · React · PostgreSQL · Docker |
| [**Molecular Search Engine**](https://github.com/kennethsarip/molecular_search_engine) | Give it a molecule and it finds the most similar ones among 1M compounds you can actually buy, in 36 ms | Python · NumPy · RDKit · SQLite · Streamlit |
| [**DrugDev**](https://github.com/kennethsarip/DrugDev) | A toolkit for early drug discovery that predicts how soluble a molecule is from its structure and lets you filter FDA-approved drugs by Lipinski's Rule of Five | Python · RDKit · scikit-learn · Streamlit |
| [**iDiagnosis**](https://github.com/kennethsarip/iDiagnosis) | A prototype that reads brain waves from a consumer EEG headset and uses a Random Forest to screen for signs of Alzheimer's | Python · scikit-learn · SciPy · Muse EEG |

### More products and agents

| Project | What it is | Stack |
|---|---|---|
| **Mission Playback System** | I took a basic orbital simulator and made it live, so you can watch up to 32 bodies move as the simulation runs, scrub back through it, and compare runs side by side | Flask · PostgreSQL · React · Rust |
| [**Fount**](https://github.com/kennethsarip/memoverse) | A mobile app that's like Duolingo for memorizing the Bible, with spaced repetition, XP, and streaks, and it works offline too | React Native · Expo · TypeScript · Supabase |
| [**TrustBooks**](https://github.com/kennethsarip/trustbooks)<br>🥉 3rd Place, Berkeley 10² | An AI auditor for QuickBooks that looks for fraud by comparing each transaction with the vendor's history, and remembers what it learns for next time | TypeScript · Express · PostgreSQL |
| [**VacationGenius**](https://github.com/kennethsarip/VacationGenius)<br>🏆 Best Use of Redpanda | A team of agents that watches hotel prices as they stream in through Redpanda, scores the deals, and emails you the good ones | Next.js · Redpanda · PostgreSQL |
| [**Marvin**](https://github.com/kennethsarip/marvin)<br>Cal Hacks 12.0 | An AR assistant for Snap Spectacles that can see what you see, talk with you, and remember past conversations | TypeScript · Supabase · Lens Studio |
| [**LLM Extraction Eval**](https://github.com/kennethsarip/api-classification-extraction) | A head-to-head test of how well GPT-4o and DeepSeek classify news articles and pull out key details, scored against ground truth | Python · OpenAI · Pydantic |

### Toolbox

**Languages:** Python · TypeScript/JavaScript · Java · C · Rust · SQL  
**ML / AI:** PyTorch · scikit-learn · LightGBM · LLM APIs (OpenAI, Anthropic) · RAG · evals · Pandas · NumPy · RDKit  
**Web / Mobile:** React · Next.js · React Native/Expo · FastAPI · Node/Express · Tailwind  
**Infra:** PostgreSQL · Docker · Cloudflare Workers · Supabase · GitHub Actions

### Get in touch

I'm always happy to talk about ML, AI agents, or biology, and the best place to reach me is [LinkedIn](https://linkedin.com/in/kennethsarip).
