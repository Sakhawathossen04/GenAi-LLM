#  100 Days Generative AI Roadmap (2025)

**IMPORTANT:** এই roadmap টা **PURE GENERATIVE AI**।

এখানে ধরে নেওয়া হচ্ছে যে **Python, ML, NLP, Deep Learning, Transformers এর বেসিক আগে থেকেই জানা আছে**।


---

##  Roadmap Goal 

এই 100 দিনের শেষে তুমি পারবে:

* LLM কীভাবে কাজ করে সেটা **system-level এ বোঝা**
* GPT / LLaMA / Mistral টাইপ মডেল **ব্যবহার + কাস্টমাইজ** করা
* RAG-based knowledge system বানানো
* LLM Fine-tune করা (LoRA / QLoRA)
* Agentic AI system ডিজাইন করা
* Production-ready GenAI app deploy করা

 **Target Role:** GenAI Engineer / LLM Engineer 

---

##  Assumed Knowledge 

* Python programming
* Machine Learning basics
* NLP fundamentals
* Deep Learning basics
* Transformer architecture (basic idea)

 এগুলো ছাড়া GenAI বোঝা যাবে না।

---

##  100 Days PURE Generative AI Roadmap

---

## 🔹 Phase 1: LLM Foundations (Day 1–20)

**Day 1–3: Generative AI Landscape**

* What is Generative AI (beyond hype)
* LLM vs Diffusion vs Multimodal models
* Closed-source vs Open-source LLMs

**Day 4–7: LLM Architecture (High-Level)**

* Decoder-only architecture (GPT-style)
* Why transformers scale well
* Parameters, tokens, context window

**Day 8–10: Tokenization & Embedding Systems**

* BPE, SentencePiece (LLM view)
* Embedding space geometry
* Prompt + embedding interaction

**Day 11–15: How LLMs Are Trained**

* Pretraining objective (Causal LM)
* Data pipelines for LLMs
* Scaling laws (data, model, compute)

**Day 16–20: Inference & Decoding Control**

* Temperature, Top-k, Top-p
* Hallucination: why it happens
* Controlling output behavior

---

## 🔹 Phase 2: Prompt Engineering (Day 21–35)

**Day 21–25: Prompt Design Basics**

* Instruction prompting
* System vs user prompt
* Prompt templates

**Day 26–30: Advanced Prompting**

* Chain-of-Thought (conceptual)
* ReAct prompting
* Self-reflection prompts

**Day 31–35: Prompt Evaluation & Safety**

* Prompt robustness
* Guardrails
* Prompt versioning & testing

---

## 🔹 Phase 3: Retrieval-Augmented Generation (RAG) (Day 36–55)

**Day 36–40: Vector Systems**

* Embedding models
* FAISS, ChromaDB, LanceDB
* Similarity search at scale

**Day 41–45: RAG System Design**

* Chunking strategies
* Retriever–Generator architecture
* Context window optimization

**Day 46–50: Advanced RAG**

* Hybrid retrieval
* Re-ranking
* Context compression

**Day 51–55: RAG Evaluation**

* Faithfulness
* Groundedness
* Hallucination metrics

---

## 🔹 Phase 4: Fine-tuning & Alignment (Day 56–70)

**Day 56–60: Fine-tuning Methods**

* Full fine-tuning (when needed)
* PEFT: LoRA, QLoRA

**Day 61–65: Instruction Fine-tuning**

* Dataset creation
* Prompt–response formatting

**Day 66–70: Alignment Techniques**

* RLHF (conceptual)
* DPO (Direct Preference Optimization)

---

## 🔹 Phase 5: Agentic Generative AI (Day 71–85)

**Day 71–75: LLM Agents**

* What is an agent?
* Planner–Executor pattern

**Day 76–80: Tool-Using LLMs**

* Function calling
* Code & API tools

**Day 81–85: Multi-Agent Systems**

* Memory-based agents
* Self-reflection & correction

---

## 🔹 Phase 6: Deployment & Production (Day 86–100)

**Day 86–90: GenAI Frameworks**

* LangChain vs LangGraph
* LangServe, LangSmith

**Day 91–95: Deployment**

* FastAPI for LLM apps
* Hugging Face Spaces
* Cloud (AWS / Azure / GCP)

**Day 96–100: Capstone Systems**

* Enterprise GenAI assistant
* Domain-specific LLM system
* Research-grade GenAI pipeline

---

##  Tech Stack (GenAI Focused)

* Hugging Face Transformers
* PyTorch
* FAISS / ChromaDB
* LangChain / LangGraph
* OpenAI / Open-source LLMs
* FastAPI

---


 Maintained by: **Sakhawat Hossen**
