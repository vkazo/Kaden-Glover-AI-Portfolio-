# Kaden Glover — Applied AI Portfolio

**Houston Central College | AI & Robotics Program**
**Associate of Technology in Artificial Intelligence**

---

## About Me

I'm an AI student at Houston Central College specializing in deep learning, natural language processing, and AI agent development. This portfolio showcases the projects and labs I completed throughout the Applied AI & Robotics program, from foundational neural networks to a fully deployed phishing detection agent.

---

## Technical Skills

- **Languages:** Python
- **Deep Learning:** PyTorch, TensorFlow, HuggingFace Transformers
- **Frameworks:** LangChain, LangChain-Groq, scikit-learn
- **Models:** CNNs, RNNs (LSTM/GRU), Transformers, DistilBERT, Diffusion Models (UNet)
- **AI Agents:** LangChain, Chain of Thought reasoning, feature extraction pipelines
- **Tools:** Google Colab, Jupyter Notebooks, Kaggle, GitHub
- **Other:** Reinforcement Learning (Gymnasium/CartPole), NLP, RAG

---

## Courses

| Course | Title |
|---|---|
| ITAI 2376 | Deep Learning |
| ITAI 2377 | Applied AI Systems |

---

## Featured Projects

### 🛡️ Phishing Email Detection Agent *(Final Project — ITAI 2376)*
**[View Repository →](https://github.com/vkazo/KadenGlover_Final_ITAI2376)**

A fully functional AI agent that analyzes suspicious emails and returns a plain-English verdict — phishing or legitimate — with a confidence score and red flag breakdown. Built with LangChain, DistilBERT (HuggingFace), and Llama 3 via Groq's free API. Evaluated on the Kaggle Phishing Email Dataset (18,650 emails).

- **Architecture:** Input → Preprocessor → Feature Extractor → Transformer Classifier → LLM (Chain of Thought) → Verdict
- **Deep Learning:** DistilBERT transformer classifier, Chain of Thought prompting, transfer learning
- **Dataset:** [Kaggle — Phishing Email Detection](https://www.kaggle.com/datasets/subhajournal/phishingemails)

---

## Labs & Assignments — ITAI 2376

### Module 02 — Neural Network Foundations
**File:** `Module_02_Lab_KadenGlover.ipynb`

Hands-on comparison of PyTorch vs TensorFlow for building neural networks from scratch. Covers framework setup, data preparation, and foundational model training workflows.

---

### Module 03 — CNNs for Image Classification
**File:** `Module_03_Lab_KadenGlover.ipynb`

Built a Convolutional Neural Network classifier on the "Puppy or Bagel" image dataset. Covers CNN architecture — convolutional layers, pooling layers, and activation functions — and evaluates classification accuracy.

---

### Lab 05 — RNNs vs. Transformers vs. Vision Transformers
**File:** `L05_Kaden_Glover_ITAI2376.ipynb`

Comparative study of three sequence modeling architectures: LSTM/GRU recurrent networks, Transformer-based models (HuggingFace), and Vision Transformers. Highlights why Transformers replaced RNNs for long-range dependency tasks.

---

### Lab 09 — Reinforcement Learning: CartPole
**File:** `L09_KadenGlover_ITAI_2376.ipynb`

Implemented RL foundations using OpenAI Gymnasium. Trained an agent to balance a pole using Q-learning, comparing a random untrained agent against a trained policy to demonstrate the learning process.

---

### Midterm — Diffusion Model Lab
**Files:** `MD_Notebook_Kaden_Glover_ITAI.ipynb` | `MD_Report_Kaden_Glover_ITAI.docx`

Trained a UNet-based diffusion model on CIFAR-10 (32×32 RGB, 50,000 samples) to generate images from noise. Used a linear beta schedule across 100 timesteps, 50 epochs, Tesla T4 GPU. Achieved stable image generation with 1.6M parameters.

**Key specs:**
- Model: UNet — down_chs=(32, 64, 128) — 1,616,459 params
- Training: 50 epochs, batch 32, Adam lr=0.001, 80/20 val split

---

### Midterm Blueprint — Phishing Agent Design
**File:** `MD_Blueprint_Glover_Kaden_ITAI2376.docx`

Four-page architectural blueprint for the Phishing Email Detection Agent. Covers problem statement, option selection rationale, full architecture diagram, deep learning connections (Transformers, RNNs), framework justification, 4-week build plan, and anticipated challenges with mitigations.

---

### A02 — Neural Network Zoo
**File:** `A02_Kaden_Glover_ITAI2376.pdf`

Creative presentation mapping neural network architectures to zoo animals to explain their behaviors and use cases. Covers MLPs, GANs, Autoencoders, and Graph Neural Networks.

---

### A04 — Gradient Descent Presentation
**File:** `A04_KadenGlover_ITAI2376.pptx`

Slide deck explaining gradient descent as a teaching aid — how neural networks minimize loss step by step, visualized using a hill-descent analogy.

---

### A05 — NLP Analysis: *Arrival* (2016)
**File:** `A05_KadenGlover__ITAI_2376.docx`

Academic analysis of NLP challenges through the lens of Denis Villeneuve's *Arrival*. Identifies five core NLP problems depicted in the film — ambiguity resolution, context-dependency, non-linearity, multi-modal communication, and semantic grounding — and connects them to modern deep learning architectures.

---

## Contact

- **GitHub:** [github.com/vkazo](https://github.com/vkazo)
- **Email:** *(add your HCC email)*
- **LinkedIn:** *(add your LinkedIn URL)*
