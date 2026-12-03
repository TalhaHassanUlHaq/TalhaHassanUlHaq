# Talha Hassan Ul Haq

**BS Computer Science @ LUMS** (Expected May 2027 · CGPA: 3.65/4.0 · Dean's Honor List 2023–24, 2024–25)  
**Lahore, Pakistan** · Open to research collaborations & ML/AI internships

I am a Computer Science undergraduate at Lahore University of Management Sciences (LUMS) interested in **multimodal learning**, **foundation models**, and **model reliability in healthcare**. My research spans clinical-to-transcriptomic prediction, medical LLM reasoning, and vision-language model efficiency.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-talhahassanulhaq05-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/talhahassanulhaq05/)
[![Email](https://img.shields.io/badge/Email-27100306%40lums.edu.pk-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:27100306@lums.edu.pk)

---

## Research Experience

### Foundation Models for Parkinson's Disease · *LUMS Senior Research Project (Fall 2026 – Present)*
- Formulated a research direction predicting whole-blood RNA expression from longitudinal clinical and imaging data, using RNA-supervised representations for disease progression forecasting on the **Parkinson's Progression Markers Initiative (PPMI)** cohort (including movement data).
- Assessed modality availability, missingness, and participant overlap across PPMI modalities; designed class-balanced participant-level PCA in a shared component space with strict leakage safeguards and participant-level splits.
- **Repositories:** [`ppmi-multimodal-eda-notebooks`](https://github.com/TalhaHassanUlHaq/ppmi-multimodal-eda-notebooks) · [`parkinsons-motion-eda`](https://github.com/TalhaHassanUlHaq/parkinsons-motion-eda)

### TC-ViTok: Task-Conditioned Visual Tokenization · *Collaborative VLM Research (Spring 2026)*
- Contributed to a question-conditioned DINOv2/CLIP visual token selector targeting a **75% token reduction** (576 → 144 tokens) in **LLaVA-1.5-7B** while preserving answer quality.
- Investigated gradient flow through discrete top-*k* selection; contributed to temperature-independent gradient correction, parameter-free token merging, and adaptive token budgets across five benchmarks.
- Analyzed co-adaptation, budget collapse, and warm-start dependence, and contributed to manuscript preparation.
- **Repository:** [`whyeventry0103/TC-ViTok`](https://github.com/whyeventry0103/TC-ViTok)

---

## Experience

**AI Research Intern · Tibbling Technologies** *(Jun 2026 – Sep 2026 · Lahore, Pakistan)*
- Investigated why LLM explanations of quantitative findings from multidimensional medical imaging lacked clinically meaningful interpretation.
- Built a tool-augmented chatbot for mathematical operations and contextual reasoning over structured medical data.
- Evaluated prompting strategies for analytical depth, factual reliability, and hallucination mitigation.

---

## Selected Projects

| Project | Highlights | Repository |
| :--- | :--- | :--- |
| **Transformer LM from Scratch** | 19.27M-param decoder-only Transformer (RMSNorm, RoPE, SwiGLU, GQA) in PyTorch on TinyStories; **5.39 val perplexity** at 10k updates | [`cs5326-pa1`](https://github.com/TalhaHassanUlHaq/cs5326-pa1) |
| **Instruction Tuning & DPO** | Response-masked SFT and DPO for Qwen2.5-0.5B (30k instructions, two 15k preference datasets); 600 blinded pairwise judgments | [`model-alignment`](https://github.com/TalhaHassanUlHaq/model-alignment) |
| **LiTS17 Liver & Tumor Segmentation** | 3-class CT slice U-Net vs. segmentation autoencoder on case-level split (**0.822** vs. **0.676** validation Dice) | [`lits17-liver-tumor-segmentation`](https://github.com/TalhaHassanUlHaq/lits17-liver-tumor-segmentation) |

---

## Technical Stack

- **Languages:** Python, C/C++, Java, SQL
- **ML & AI:** PyTorch, Hugging Face Transformers, NumPy, Pandas, LangChain / LangGraph, FastAPI
- **Techniques:** Multimodal Learning, Model Evaluation, SFT, DPO, LoRA, RAG
