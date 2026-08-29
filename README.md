# 🧠 The Ultimate AI Mastery Roadmap
## From Absolute Beginner to Frontier AI Researcher & Engineer

---

### 🌟 Introduction
Welcome to the most exhaustive, rigorous, and practical Artificial Intelligence roadmap ever created. This is not a superficial list of tutorials. This is a curriculum designed to replicate the rigor of a top-tier university degree (MIT/Stanford), combined with the practical, fast-paced engineering reality of top AI labs (OpenAI, DeepMind, Anthropic).

### 🎯 Goals
By completing this roadmap, you will be able to:
- Build State-of-the-Art (SOTA) AI systems and multi-modal architectures from scratch.
- Read, understand, and implement complex research papers.
- Fine-tune, align (RLHF/DPO), and serve Large Language Models (LLMs).
- Design complex AI agents with tool-calling and memory.
- Write optimized CUDA/Triton kernels for GPU acceleration.
- Deploy scalable, robust MLOps pipelines.
- Secure a role as a Machine Learning Engineer or AI Researcher at frontier labs, or build your own AI startup.

###  پیش‌نیازها Prerequisites
Discipline, a deep curiosity for mathematics, and the willingness to debug code for hours. No prior programming experience is strictly required (Phase 0 covers this), but logical thinking is mandatory.

### 🧭 How to Use This Roadmap
1. **Sequential but iterative:** Follow the phases sequentially. Do not skip the math.
2. **Project-driven learning:** Code every concept. If you haven't written it, you don't know it.
3. **Spaced Repetition:** Revisit Phase 1 (Math) periodically as you implement Phase 4 (Deep Learning).

### ⏱️ Expected Timeline & Difficulty
- **Difficulty Scale:** Exponential. Phase 0-3 (Accessible), Phase 4-6 (Challenging), Phase 7-12 (Expert).
- **Estimated Hours:** ~2,500 - 3,500 hours (2-3 years at 20-30 hours/week).

### 🧠 Learning Philosophy (The Karpathy/Feynman Method)
> *"What I cannot create, I do not understand."* - Richard Feynman
- **Bottom-up and Top-down:** Use PyTorch/HF for top-down rapid building. Write models in pure NumPy/C for bottom-up understanding.
- **Yes, you have to do the math.**

### ⚠️ Common Mistakes
- Tutorial hell: Watching videos without coding.
- Skipping Linear Algebra and Calculus.
- Treating Neural Networks as magical black boxes.
- Ignoring MLOps and clean software engineering practices.

### 💻 Recommended Setup
**Hardware:**
- Local: Minimum 16GB RAM, preferably a Mac M2/M3 or a Linux PC with an NVIDIA RTX 3090/4090 (24GB VRAM).
- Cloud: RunPod, Lambda Labs, AWS EC2, or Google Colab Pro for heavy training.
**Software & Dev Env:**
- OS: Ubuntu (WSL2 if on Windows) or macOS.
- IDE: VS Code or Cursor.
- Environments: `conda` or `uv` for python environments, Docker.
- Git, GitHub, and a WakaTime tracker for accountability.

### 📂 Recommended Project Structure
```text
ai_project/
├── data/            # raw, processed datasets
├── notebooks/       # EDA, experimental code
├── src/             # Source code
│   ├── data/        # Data loading scripts
│   ├── models/      # Model architectures
│   └── train.py     # Training loop
├── tests/           # Pytest unit tests
├── Dockerfile
├── requirements.txt
└── README.md
```

---

## 🗺️ Roadmap Architecture (Dependency Graph)
```mermaid
graph TD;
  P0[Phase 0: Programming Foundations] --> P1[Phase 1: Mathematics];
  P1 --> P2[Phase 2: Scientific Python];
  P2 --> P3[Phase 3: Machine Learning];
  P3 --> P4[Phase 4: Deep Learning];
  P4 --> P5[Phase 5: Computer Vision];
  P4 --> P6[Phase 6: NLP];
  P6 --> P7[Phase 7: Large Language Models];
  P5 --> P8[Phase 8: Generative AI];
  P7 --> P8;
  P4 --> P9[Phase 9: Reinforcement Learning];
  P7 --> P9;
  P3 --> P10[Phase 10: MLOps];
  P4 --> P11[Phase 11: AI Systems];
  P7 --> P11;
  P7 --> P12[Phase 12: AI Research];
  P8 --> P12;
  P11 --> P12;
  P12 --> P13[Phase 13: Specializations & Frontier];
```


---
# Phase 0: Programming Foundations
**Purpose:** Establish a bulletproof software engineering foundation.
- **Estimated Time:** 4-8 weeks
- **Difficulty:** Beginner
- **Required Prerequisites:** Basic computer literacy
- **Mathematics Required:** Basic Algebra
- **Programming Required:** None
- **Libraries to Learn:** os, sys, pytest, argparse
- **Common Mistakes:** Skipping testing; ignoring algorithmic complexity.

### 📖 Reading, Videos & Papers
- **Books:** Clean Code, Grokking Algorithms
- **Videos/Courses:** CS50, Corey Schafer

### 🏆 Milestones & Progress Checklist
- [ ] Build a CLI app
- [ ] Implement standard Data Structures

### 📚 Core Topics Deep Dive
#### 🧠 Topic: Python & Software Engineering
- **Definition:** Core programming paradigms including OOP, functional programming, and clean code principles.
- **Why it matters:** AI research and engineering requires writing efficient, maintainable, and robust code to handle complex data and model pipelines.
- **Prerequisites:** Basic computer literacy.
- **Learning objectives:** Master Python syntax, OOP, decorators, generators, testing, and debugging.
- **Resources:**
  - *Books:* Fluent Python, Clean Code
  - *Courses:* CS50P, MIT 6.0001
  - *YouTube:* Corey Schafer, ArjanCodes
- **Official documentation:** Python Official Docs, Pytest Docs
- **Important papers:** None
- **Implementation exercises:** Implement a custom decorator, write unit tests for a sorting algorithm.
- **Projects:** Mini: CLI Task Manager | Large: Custom Web Scraper and Data Pipeline
- **Interview questions:** Explain Python's GIL. How do decorators work under the hood?
- **Advanced topics:** Metaclasses, C-extensions, Asyncio.
- **Real-world applications:** Data pipelines, API backends, automation scripts.
<br>

#### 🧠 Topic: Data Structures & Algorithms
- **Definition:** Methods of organizing and processing data efficiently.
- **Why it matters:** Essential for optimizing ML code, passing interviews, and understanding graph/tree structures in AI.
- **Prerequisites:** Basic Python.
- **Learning objectives:** Understand Big O complexity, implement Trees, Graphs, Hash Maps, DP.
- **Resources:**
  - *Books:* Grokking Algorithms, CLRS
  - *Courses:* Stanford Algorithms (Coursera)
  - *YouTube:* NeetCode, Abdul Bari
- **Official documentation:** Python collections module
- **Important papers:** None
- **Implementation exercises:** Implement DFS/BFS, write a dynamic programming solution for Knapsack.
- **Projects:** Mini: Pathfinding Visualizer | Large: Custom Graph Database
- **Interview questions:** Reverse a linked list. Implement Dijkstra's algorithm.
- **Advanced topics:** B-Trees, Bloom Filters, Red-Black Trees.
- **Real-world applications:** Search engines, routing, AI state space search.
<br>

### 🛠️ Phase 0 Projects
#### Project 1: Phase 0 Project 1: Custom CLI Tool
- **Difficulty:** Beginner
- **Skills learned:** Applied Programming Foundations
- **Estimated time:** 5 hours
- **Technologies:** Python, os, sys, regex
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 2: Phase 0 Project 2: File Organizer Script
- **Difficulty:** Intermediate
- **Skills learned:** Applied Programming Foundations
- **Estimated time:** 10 hours
- **Technologies:** Python, os, sys, regex
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 3: Phase 0 Project 3: Web Scraper
- **Difficulty:** Advanced
- **Skills learned:** Applied Programming Foundations
- **Estimated time:** 15 hours
- **Technologies:** Python, os, sys, regex
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 4: Phase 0 Project 4: API wrapper
- **Difficulty:** Expert
- **Skills learned:** Applied Programming Foundations
- **Estimated time:** 20 hours
- **Technologies:** Python, os, sys, regex
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 5: Phase 0 Project 5: Sorting Algorithm Visualizer
- **Difficulty:** Beginner
- **Skills learned:** Applied Programming Foundations
- **Estimated time:** 25 hours
- **Technologies:** Python, os, sys, regex
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 6: Phase 0 Project 6: Markdown to HTML Converter
- **Difficulty:** Intermediate
- **Skills learned:** Applied Programming Foundations
- **Estimated time:** 30 hours
- **Technologies:** Python, os, sys, regex
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 7: Phase 0 Project 7: Regex Engine Clone
- **Difficulty:** Advanced
- **Skills learned:** Applied Programming Foundations
- **Estimated time:** 35 hours
- **Technologies:** Python, os, sys, regex
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 8: Phase 0 Project 8: Custom JSON Parser
- **Difficulty:** Expert
- **Skills learned:** Applied Programming Foundations
- **Estimated time:** 40 hours
- **Technologies:** Python, os, sys, regex
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.


---
# Phase 1: Mathematics for AI
**Purpose:** Understand the language of AI.
- **Estimated Time:** 8-12 weeks
- **Difficulty:** Hard
- **Required Prerequisites:** Phase 0
- **Mathematics Required:** Calculus, LinAlg, Stats
- **Programming Required:** Python
- **Libraries to Learn:** N/A (Math focus)
- **Common Mistakes:** Getting stuck in pure math without implementing it in code.

### 📖 Reading, Videos & Papers
- **Books:** Mathematics for Machine Learning
- **Videos/Courses:** 3Blue1Brown, MIT OCW

### 🏆 Milestones & Progress Checklist
- [ ] Compute backprop by hand
- [ ] Understand PCA

### 📚 Core Topics Deep Dive

#### 🧠 Topic: Linear Algebra
- **Definition:** The branch of mathematics concerning linear equations, linear maps, and their representations in vector spaces and matrices.
- **Why it matters:** Neural networks are fundamentally large series of matrix multiplications. Concepts like SVD and Eigenvectors are core to dimensionality reduction (PCA).
- **Prerequisites:** High school algebra.
- **Learning objectives:** Master matrix operations, eigenvectors, eigenvalues, SVD, and PCA.
- **Resources:**
  - *Books:* Introduction to Linear Algebra (Strang)
  - *Courses:* MIT 18.06 (Gilbert Strang)
  - *YouTube:* 3Blue1Brown - Essence of Linear Algebra
- **Official documentation:** NumPy Linalg Docs
- **Important papers:** Eigenfaces for Recognition (Turk & Pentland)
- **Implementation exercises:** Calculate eigenvalues by hand. Implement matrix multiplication from scratch.
- **Projects:** Mini: PCA from scratch | Large: Image compression tool using SVD
- **Interview questions:** What is a matrix determinant? Explain SVD intuitively.
- **Advanced topics:** Tensor algebra, Manifold learning.
- **Real-world applications:** Model weights, embeddings, computer graphics.
<br>

#### 🧠 Topic: Calculus & Optimization
- **Definition:** Study of continuous change and finding the maxima/minima of functions.
- **Why it matters:** Gradient descent and backpropagation—the engines of deep learning—rely entirely on partial derivatives and the chain rule.
- **Prerequisites:** Algebra, Trigonometry.
- **Learning objectives:** Derivatives, integrals, partial derivatives, chain rule, convex optimization, Lagrange multipliers.
- **Resources:**
  - *Books:* Calculus (Spivak), Convex Optimization (Boyd)
  - *Courses:* MIT 18.01 & 18.02, Stanford Convex Optimization
  - *YouTube:* 3Blue1Brown - Essence of Calculus
- **Official documentation:** SciPy Optimize Docs
- **Important papers:** Adam: A Method for Stochastic Optimization
- **Implementation exercises:** Compute partial derivatives of a 3-layer neural network manually.
- **Projects:** Mini: Gradient Descent visualizer | Large: Custom Autograd Engine (like micrograd)
- **Interview questions:** Derive the backpropagation update rule for a dense layer.
- **Advanced topics:** Stochastic differential equations, Riemannian optimization.
- **Real-world applications:** Model training, trajectory planning.
<br>

#### 🧠 Topic: Probability & Statistics
- **Definition:** The mathematics of uncertainty and data analysis.
- **Why it matters:** AI models output probabilities. Bayesian thinking, distributions, and hypothesis testing are required to evaluate models and understand generative AI.
- **Prerequisites:** Calculus.
- **Learning objectives:** Bayes Theorem, probability distributions, expectation, variance, maximum likelihood estimation (MLE).
- **Resources:**
  - *Books:* Pattern Recognition and Machine Learning (Bishop)
  - *Courses:* Harvard Stat 110
  - *YouTube:* StatQuest with Josh Starmer
- **Official documentation:** SciPy Stats Docs
- **Important papers:** A Mathematical Theory of Communication (Shannon)
- **Implementation exercises:** Prove Bayes' theorem. Implement MLE for a Gaussian distribution.
- **Projects:** Mini: Naive Bayes classifier from scratch | Large: MCMC sampler for Bayesian inference
- **Interview questions:** Explain the Law of Large Numbers. What is a p-value?
- **Advanced topics:** Information Theory (Entropy, KL Divergence), Copulas.
- **Real-world applications:** Classification thresholds, AB testing, VAEs.
<br>

### 🛠️ Phase 1 Projects

#### Project 9: Phase 1 Project 1: Matrix Math Library from Scratch
- **Difficulty:** Beginner
- **Skills learned:** Applied Mathematics for AI
- **Estimated time:** 5 hours
- **Technologies:** Python (No external math libs)
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 10: Phase 1 Project 2: PCA Dimensionality Reducer
- **Difficulty:** Intermediate
- **Skills learned:** Applied Mathematics for AI
- **Estimated time:** 10 hours
- **Technologies:** Python (No external math libs)
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 11: Phase 1 Project 3: Gradient Descent Visualizer
- **Difficulty:** Advanced
- **Skills learned:** Applied Mathematics for AI
- **Estimated time:** 15 hours
- **Technologies:** Python (No external math libs)
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 12: Phase 1 Project 4: Naive Bayes Classifier by Hand
- **Difficulty:** Expert
- **Skills learned:** Applied Mathematics for AI
- **Estimated time:** 20 hours
- **Technologies:** Python (No external math libs)
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 13: Phase 1 Project 5: Markov Chain Text Generator
- **Difficulty:** Beginner
- **Skills learned:** Applied Mathematics for AI
- **Estimated time:** 25 hours
- **Technologies:** Python (No external math libs)
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 14: Phase 1 Project 6: SVD Image Compressor
- **Difficulty:** Intermediate
- **Skills learned:** Applied Mathematics for AI
- **Estimated time:** 30 hours
- **Technologies:** Python (No external math libs)
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 15: Phase 1 Project 7: Calculus Autograd Engine
- **Difficulty:** Advanced
- **Skills learned:** Applied Mathematics for AI
- **Estimated time:** 35 hours
- **Technologies:** Python (No external math libs)
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 16: Phase 1 Project 8: MCMC Sampler
- **Difficulty:** Expert
- **Skills learned:** Applied Mathematics for AI
- **Estimated time:** 40 hours
- **Technologies:** Python (No external math libs)
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.


---
# Phase 2: Scientific Python & Data
**Purpose:** Manipulate data effectively.
- **Estimated Time:** 3-4 weeks
- **Difficulty:** Intermediate
- **Required Prerequisites:** Phase 1
- **Mathematics Required:** Matrix Operations
- **Programming Required:** Python
- **Libraries to Learn:** NumPy, Pandas, Polars, PyArrow
- **Common Mistakes:** Using loops instead of vectorized NumPy operations.

### 📖 Reading, Videos & Papers
- **Books:** Python for Data Analysis
- **Videos/Courses:** Kaggle tutorials

### 🏆 Milestones & Progress Checklist
- [ ] Perform complete EDA
- [ ] Optimize memory usage

### 📚 Core Topics Deep Dive
#### 🧠 Topic: Scientific Python & Data Manipulation
- **Definition:** Using NumPy, Pandas, Polars, and PyArrow to process and analyze data.
- **Why it matters:** Data is the fuel for AI. Efficiently manipulating datasets in RAM (or out-of-core) is a daily task for an AI engineer.
- **Prerequisites:** Python (Phase 0).
- **Learning objectives:** Vectorization, broadcasting, DataFrame manipulations, zero-copy memory.
- **Resources:**
  - *Books:* Python for Data Analysis (McKinney)
  - *Courses:* Kaggle Pandas Micro-course
  - *YouTube:* Corey Schafer Pandas
- **Official documentation:** NumPy, Pandas, Polars official docs
- **Important papers:** Polars architecture blogs
- **Implementation exercises:** Rewrite a python loop using NumPy broadcasting.
- **Projects:** Mini: Exploratory Data Analysis (EDA) on Titanic dataset | Large: End-to-end automated data cleaning pipeline using Polars
- **Interview questions:** What is NumPy broadcasting? Pandas vs Polars memory models?
- **Advanced topics:** PyArrow memory mapping, Dask.
- **Real-world applications:** Feature engineering, dataset preparation.
<br>

### 🛠️ Phase 2 Projects
#### Project 17: Phase 2 Project 1: Titanic EDA
- **Difficulty:** Beginner
- **Skills learned:** Applied Scientific Python & Data
- **Estimated time:** 5 hours
- **Technologies:** NumPy, Pandas, Polars, Matplotlib
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 18: Phase 2 Project 2: Financial Time Series Analyzer
- **Difficulty:** Intermediate
- **Skills learned:** Applied Scientific Python & Data
- **Estimated time:** 10 hours
- **Technologies:** NumPy, Pandas, Polars, Matplotlib
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 19: Phase 2 Project 3: Polars Data Pipeline
- **Difficulty:** Advanced
- **Skills learned:** Applied Scientific Python & Data
- **Estimated time:** 15 hours
- **Technologies:** NumPy, Pandas, Polars, Matplotlib
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 20: Phase 2 Project 4: PyArrow Memory Mapper
- **Difficulty:** Expert
- **Skills learned:** Applied Scientific Python & Data
- **Estimated time:** 20 hours
- **Technologies:** NumPy, Pandas, Polars, Matplotlib
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 21: Phase 2 Project 5: COVID-19 Dashboard
- **Difficulty:** Beginner
- **Skills learned:** Applied Scientific Python & Data
- **Estimated time:** 25 hours
- **Technologies:** NumPy, Pandas, Polars, Matplotlib
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 22: Phase 2 Project 6: SQL to Pandas Translator
- **Difficulty:** Intermediate
- **Skills learned:** Applied Scientific Python & Data
- **Estimated time:** 30 hours
- **Technologies:** NumPy, Pandas, Polars, Matplotlib
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 23: Phase 2 Project 7: Out-of-core Data Processor
- **Difficulty:** Advanced
- **Skills learned:** Applied Scientific Python & Data
- **Estimated time:** 35 hours
- **Technologies:** NumPy, Pandas, Polars, Matplotlib
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 24: Phase 2 Project 8: Web Log Analyzer
- **Difficulty:** Expert
- **Skills learned:** Applied Scientific Python & Data
- **Estimated time:** 40 hours
- **Technologies:** NumPy, Pandas, Polars, Matplotlib
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.


---
# Phase 3: Classical Machine Learning
**Purpose:** Master foundational modeling techniques.
- **Estimated Time:** 6-8 weeks
- **Difficulty:** Intermediate
- **Required Prerequisites:** Phase 2
- **Mathematics Required:** Probability, Optimization
- **Programming Required:** Python, SciPy
- **Libraries to Learn:** Scikit-learn, XGBoost, LightGBM
- **Common Mistakes:** Not scaling data, data leakage in cross-validation.

### 📖 Reading, Videos & Papers
- **Books:** ISLR, Hands-on ML
- **Videos/Courses:** Andrew Ng ML

### 🏆 Milestones & Progress Checklist
- [ ] Train an XGBoost model
- [ ] Build a pipeline

### 📚 Core Topics Deep Dive
#### 🧠 Topic: Classical Machine Learning
- **Definition:** Algorithms that learn patterns from data without deep neural networks (e.g., Trees, SVMs, Ensembles).
- **Why it matters:** For tabular data, models like XGBoost often outperform Deep Learning. Crucial for establishing baselines.
- **Prerequisites:** Phase 1 & Phase 2.
- **Learning objectives:** Regression, Classification, Decision Trees, Random Forests, Gradient Boosting (XGBoost/LightGBM), Cross-validation, Hyperparameter tuning.
- **Resources:**
  - *Books:* Hands-On Machine Learning (Géron), Introduction to Statistical Learning (ISLR)
  - *Courses:* Andrew Ng Machine Learning Specialization
  - *YouTube:* StatQuest ML Series
- **Official documentation:** Scikit-learn documentation
- **Important papers:** XGBoost: A Scalable Tree Boosting System
- **Implementation exercises:** Implement K-Means clustering from scratch.
- **Projects:** Mini: Predict house prices using Random Forest | Large: Credit card fraud detection system with XGBoost and SMOTE
- **Interview questions:** Explain the bias-variance tradeoff. How does a Random Forest prevent overfitting?
- **Advanced topics:** Explainable AI (SHAP), Survival Analysis.
- **Real-world applications:** Churn prediction, financial modeling, recommender baselines.
<br>

### 🛠️ Phase 3 Projects
#### Project 25: Phase 3 Project 1: House Price Predictor (XGBoost)
- **Difficulty:** Beginner
- **Skills learned:** Applied Classical Machine Learning
- **Estimated time:** 5 hours
- **Technologies:** Scikit-learn, XGBoost, SHAP
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 26: Phase 3 Project 2: Spam Classifier (SVM)
- **Difficulty:** Intermediate
- **Skills learned:** Applied Classical Machine Learning
- **Estimated time:** 10 hours
- **Technologies:** Scikit-learn, XGBoost, SHAP
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 27: Phase 3 Project 3: Customer Churn Predictor
- **Difficulty:** Advanced
- **Skills learned:** Applied Classical Machine Learning
- **Estimated time:** 15 hours
- **Technologies:** Scikit-learn, XGBoost, SHAP
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 28: Phase 3 Project 4: Credit Card Fraud Detection
- **Difficulty:** Expert
- **Skills learned:** Applied Classical Machine Learning
- **Estimated time:** 20 hours
- **Technologies:** Scikit-learn, XGBoost, SHAP
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 29: Phase 3 Project 5: Movie Recommender System
- **Difficulty:** Beginner
- **Skills learned:** Applied Classical Machine Learning
- **Estimated time:** 25 hours
- **Technologies:** Scikit-learn, XGBoost, SHAP
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 30: Phase 3 Project 6: K-Means Customer Segmentation
- **Difficulty:** Intermediate
- **Skills learned:** Applied Classical Machine Learning
- **Estimated time:** 30 hours
- **Technologies:** Scikit-learn, XGBoost, SHAP
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 31: Phase 3 Project 7: Hyperparameter Tuning Pipeline
- **Difficulty:** Advanced
- **Skills learned:** Applied Classical Machine Learning
- **Estimated time:** 35 hours
- **Technologies:** Scikit-learn, XGBoost, SHAP
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 32: Phase 3 Project 8: Explainable AI Dashboard (SHAP)
- **Difficulty:** Expert
- **Skills learned:** Applied Classical Machine Learning
- **Estimated time:** 40 hours
- **Technologies:** Scikit-learn, XGBoost, SHAP
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.


---
# Phase 4: Deep Learning Fundamentals
**Purpose:** Understand neural networks and PyTorch.
- **Estimated Time:** 8-10 weeks
- **Difficulty:** Hard
- **Required Prerequisites:** Phase 3
- **Mathematics Required:** Calculus (Chain Rule)
- **Programming Required:** OOP Python
- **Libraries to Learn:** PyTorch, TensorFlow
- **Common Mistakes:** Treating PyTorch as a black box without understanding Autograd.

### 📖 Reading, Videos & Papers
- **Books:** Deep Learning (Goodfellow)
- **Videos/Courses:** Karpathy Zero to Hero

### 🏆 Milestones & Progress Checklist
- [ ] Build an MLP from scratch
- [ ] Train on GPU

### 📚 Core Topics Deep Dive
#### 🧠 Topic: Deep Learning Fundamentals
- **Definition:** Representation learning using multi-layered artificial neural networks.
- **Why it matters:** The foundation of all modern AI (CV, NLP, LLMs, GenAI).
- **Prerequisites:** Phase 1 (Calculus/LinAlg) & Phase 3.
- **Learning objectives:** Perceptrons, MLPs, Backpropagation, Activation Functions, Regularization (Dropout, BatchNorm), Optimizers (Adam, SGD).
- **Resources:**
  - *Books:* Deep Learning (Goodfellow), Dive into Deep Learning
  - *Courses:* DeepLearning.AI Deep Learning Specialization, Fast.ai
  - *YouTube:* Andrej Karpathy 'Neural Networks: Zero to Hero'
- **Official documentation:** PyTorch documentation
- **Important papers:** Deep Residual Learning for Image Recognition (ResNet)
- **Implementation exercises:** Build an MLP in PyTorch to classify MNIST.
- **Projects:** Mini: PyTorch autoencoder | Large: Implement ResNet from scratch in PyTorch
- **Interview questions:** What is vanishing gradient? How does BatchNorm help?
- **Advanced topics:** Mixed Precision Training, Distributed Data Parallel (DDP).
- **Real-world applications:** Speech recognition, self-driving cars, deep reinforcement learning.
<br>

### 🛠️ Phase 4 Projects
#### Project 33: Phase 4 Project 1: MNIST MLP from Scratch
- **Difficulty:** Beginner
- **Skills learned:** Applied Deep Learning Fundamentals
- **Estimated time:** 5 hours
- **Technologies:** PyTorch, Torchvision, Accelerate
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 34: Phase 4 Project 2: PyTorch ResNet Implementation
- **Difficulty:** Intermediate
- **Skills learned:** Applied Deep Learning Fundamentals
- **Estimated time:** 10 hours
- **Technologies:** PyTorch, Torchvision, Accelerate
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 35: Phase 4 Project 3: Custom Dataloader Architecture
- **Difficulty:** Advanced
- **Skills learned:** Applied Deep Learning Fundamentals
- **Estimated time:** 15 hours
- **Technologies:** PyTorch, Torchvision, Accelerate
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 36: Phase 4 Project 4: Dropout and BatchNorm Experiments
- **Difficulty:** Expert
- **Skills learned:** Applied Deep Learning Fundamentals
- **Estimated time:** 20 hours
- **Technologies:** PyTorch, Torchvision, Accelerate
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 37: Phase 4 Project 5: Neural Style Transfer
- **Difficulty:** Beginner
- **Skills learned:** Applied Deep Learning Fundamentals
- **Estimated time:** 25 hours
- **Technologies:** PyTorch, Torchvision, Accelerate
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 38: Phase 4 Project 6: PyTorch Lightning Refactor
- **Difficulty:** Intermediate
- **Skills learned:** Applied Deep Learning Fundamentals
- **Estimated time:** 30 hours
- **Technologies:** PyTorch, Torchvision, Accelerate
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 39: Phase 4 Project 7: Distributed Training Script
- **Difficulty:** Advanced
- **Skills learned:** Applied Deep Learning Fundamentals
- **Estimated time:** 35 hours
- **Technologies:** PyTorch, Torchvision, Accelerate
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 40: Phase 4 Project 8: Mixed Precision Benchmark
- **Difficulty:** Expert
- **Skills learned:** Applied Deep Learning Fundamentals
- **Estimated time:** 40 hours
- **Technologies:** PyTorch, Torchvision, Accelerate
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.


---
# Phase 5: Computer Vision
**Purpose:** Process and understand images/video.
- **Estimated Time:** 6-8 weeks
- **Difficulty:** Intermediate to Hard
- **Required Prerequisites:** Phase 4
- **Mathematics Required:** Convolutions, LinAlg
- **Programming Required:** PyTorch
- **Libraries to Learn:** OpenCV, Ultralytics, torchvision
- **Common Mistakes:** Ignoring data augmentation.

### 📖 Reading, Videos & Papers
- **Books:** CV: Algorithms and Applications
- **Videos/Courses:** CS231n

### 🏆 Milestones & Progress Checklist
- [ ] Fine-tune YOLO
- [ ] Use SAM

### 📚 Core Topics Deep Dive
#### 🧠 Topic: Computer Vision (CV)
- **Definition:** Teaching machines to understand and process visual data (images, video).
- **Why it matters:** Critical for robotics, medical imaging, and autonomous systems.
- **Prerequisites:** Deep Learning (Phase 4).
- **Learning objectives:** Image processing (OpenCV), CNNs, Object Detection (YOLO), Segmentation (SAM), Vision Transformers (ViT).
- **Resources:**
  - *Books:* Computer Vision: Algorithms and Applications (Szeliski)
  - *Courses:* Stanford CS231n
  - *YouTube:* Michigan EECS 498-007
- **Official documentation:** OpenCV, Ultralytics YOLO docs
- **Important papers:** An Image is Worth 16x16 Words (ViT), Segment Anything (SAM)
- **Implementation exercises:** Apply edge detection using OpenCV. Fine-tune YOLOv8.
- **Projects:** Mini: Face mask detector | Large: Real-time multi-object tracking system
- **Interview questions:** Explain IoU and Non-Maximum Suppression (NMS).
- **Advanced topics:** 3D Point Clouds, NeRFs, 3D Gaussian Splatting.
- **Real-world applications:** Medical diagnosis, security, autonomous driving.
<br>

### 🛠️ Phase 5 Projects
#### Project 41: Phase 5 Project 1: OpenCV Document Scanner
- **Difficulty:** Beginner
- **Skills learned:** Applied Computer Vision
- **Estimated time:** 5 hours
- **Technologies:** OpenCV, YOLO, PyTorch
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 42: Phase 5 Project 2: YOLOv8 Custom Object Detector
- **Difficulty:** Intermediate
- **Skills learned:** Applied Computer Vision
- **Estimated time:** 10 hours
- **Technologies:** OpenCV, YOLO, PyTorch
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 43: Phase 5 Project 3: Face Mask Detection
- **Difficulty:** Advanced
- **Skills learned:** Applied Computer Vision
- **Estimated time:** 15 hours
- **Technologies:** OpenCV, YOLO, PyTorch
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 44: Phase 5 Project 4: SAM (Segment Anything) App
- **Difficulty:** Expert
- **Skills learned:** Applied Computer Vision
- **Estimated time:** 20 hours
- **Technologies:** OpenCV, YOLO, PyTorch
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 45: Phase 5 Project 5: Self-Driving Car Lane Detection
- **Difficulty:** Beginner
- **Skills learned:** Applied Computer Vision
- **Estimated time:** 25 hours
- **Technologies:** OpenCV, YOLO, PyTorch
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 46: Phase 5 Project 6: Zero-shot Image Classifier (CLIP)
- **Difficulty:** Intermediate
- **Skills learned:** Applied Computer Vision
- **Estimated time:** 30 hours
- **Technologies:** OpenCV, YOLO, PyTorch
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 47: Phase 5 Project 7: Medical Image Segmentation
- **Difficulty:** Advanced
- **Skills learned:** Applied Computer Vision
- **Estimated time:** 35 hours
- **Technologies:** OpenCV, YOLO, PyTorch
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 48: Phase 5 Project 8: Real-time Pose Estimation
- **Difficulty:** Expert
- **Skills learned:** Applied Computer Vision
- **Estimated time:** 40 hours
- **Technologies:** OpenCV, YOLO, PyTorch
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.


---
# Phase 6: Natural Language Processing
**Purpose:** Process and understand text data.
- **Estimated Time:** 6-8 weeks
- **Difficulty:** Intermediate to Hard
- **Required Prerequisites:** Phase 4
- **Mathematics Required:** Probability
- **Programming Required:** PyTorch
- **Libraries to Learn:** Transformers, Datasets, NLTK
- **Common Mistakes:** Misunderstanding tokenization.

### 📖 Reading, Videos & Papers
- **Books:** Speech and Language Processing
- **Videos/Courses:** CS224n, Hugging Face

### 🏆 Milestones & Progress Checklist
- [ ] Train Word2Vec
- [ ] Fine-tune BERT

### 📚 Core Topics Deep Dive
#### 🧠 Topic: Natural Language Processing (NLP)
- **Definition:** Computational methods for understanding and generating human language.
- **Why it matters:** The precursor and foundation to modern LLMs.
- **Prerequisites:** Phase 4.
- **Learning objectives:** Tokenization, Word2Vec, GloVe, RNN/LSTM/GRU, Attention Mechanism, Transformer Basics, BERT.
- **Resources:**
  - *Books:* Speech and Language Processing (Jurafsky)
  - *Courses:* Stanford CS224n
  - *YouTube:* Hugging Face Course
- **Official documentation:** Hugging Face Transformers Docs
- **Important papers:** Attention Is All You Need (Vaswani et al.)
- **Implementation exercises:** Train Word2Vec using Gensim. Implement Self-Attention.
- **Projects:** Mini: Sentiment Analysis using BERT | Large: Machine Translation model (Seq2Seq with Attention)
- **Interview questions:** How does Self-Attention work computationally?
- **Advanced topics:** Subword tokenization algorithms (BPE, WordPiece).
- **Real-world applications:** Search engines, translation, sentiment analysis.
<br>

### 🛠️ Phase 6 Projects
#### Project 49: Phase 6 Project 1: Word2Vec from Scratch
- **Difficulty:** Beginner
- **Skills learned:** Applied Natural Language Processing
- **Estimated time:** 5 hours
- **Technologies:** Transformers, Datasets, NLTK
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 50: Phase 6 Project 2: Hugging Face Sentiment Analyzer
- **Difficulty:** Intermediate
- **Skills learned:** Applied Natural Language Processing
- **Estimated time:** 10 hours
- **Technologies:** Transformers, Datasets, NLTK
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 51: Phase 6 Project 3: Named Entity Recognition API
- **Difficulty:** Advanced
- **Skills learned:** Applied Natural Language Processing
- **Estimated time:** 15 hours
- **Technologies:** Transformers, Datasets, NLTK
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 52: Phase 6 Project 4: Machine Translation (Seq2Seq)
- **Difficulty:** Expert
- **Skills learned:** Applied Natural Language Processing
- **Estimated time:** 20 hours
- **Technologies:** Transformers, Datasets, NLTK
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 53: Phase 6 Project 5: Semantic Search Engine
- **Difficulty:** Beginner
- **Skills learned:** Applied Natural Language Processing
- **Estimated time:** 25 hours
- **Technologies:** Transformers, Datasets, NLTK
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 54: Phase 6 Project 6: BERT Fine-tuning for Law
- **Difficulty:** Intermediate
- **Skills learned:** Applied Natural Language Processing
- **Estimated time:** 30 hours
- **Technologies:** Transformers, Datasets, NLTK
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 55: Phase 6 Project 7: Text Summarizer
- **Difficulty:** Advanced
- **Skills learned:** Applied Natural Language Processing
- **Estimated time:** 35 hours
- **Technologies:** Transformers, Datasets, NLTK
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 56: Phase 6 Project 8: Custom Tokenizer implementation
- **Difficulty:** Expert
- **Skills learned:** Applied Natural Language Processing
- **Estimated time:** 40 hours
- **Technologies:** Transformers, Datasets, NLTK
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.


---
# Phase 7: Large Language Models (LLMs) & Agents
**Purpose:** Master the current frontier of AI.
- **Estimated Time:** 10-12 weeks
- **Difficulty:** Very Hard
- **Required Prerequisites:** Phase 6
- **Mathematics Required:** Information Theory
- **Programming Required:** PyTorch, Asyncio
- **Libraries to Learn:** PEFT, TRL, vLLM, LangChain, LlamaIndex
- **Common Mistakes:** Prompting only instead of understanding architecture and alignment.

### 📖 Reading, Videos & Papers
- **Books:** Llama 3 Paper, DPO Paper
- **Videos/Courses:** Karpathy State of GPT

### 🏆 Milestones & Progress Checklist
- [ ] Implement LoRA
- [ ] Build a RAG Agent

### 📚 Core Topics Deep Dive
#### 🧠 Topic: Large Language Models (LLMs) & Agents
- **Definition:** Scaling Transformer architectures to billions of parameters; instructing them, and building agentic loops.
- **Why it matters:** The frontier of AI. Essential for building general-purpose AI applications and reasoning engines.
- **Prerequisites:** Phase 6.
- **Learning objectives:** Scaling Laws, Pretraining, SFT, RLHF, DPO, LoRA/QLoRA, RAG, Tool Calling, Agent Architectures, vLLM inference.
- **Resources:**
  - *Books:* Build a Large Language Model (From Scratch) by Sebastian Raschka
  - *Courses:* Cohere LLM University, DeepLearning.AI GenAI with LLMs
  - *YouTube:* Andrej Karpathy State of GPT
- **Official documentation:** LangChain, LlamaIndex, vLLM, TRL
- **Important papers:** Llama 3 paper, Direct Preference Optimization (DPO), LoRA
- **Implementation exercises:** Fine-tune a 7B model using QLoRA. Implement a naive RAG pipeline.
- **Projects:** Mini: Personal PDF Q&A Bot (RAG) | Large: Autonomous web-research Agent with Tool Calling
- **Interview questions:** Explain the difference between PPO (in RLHF) and DPO. How does LoRA save memory?
- **Advanced topics:** KV Cache optimizations, Speculative Decoding, MoE (Mixture of Experts).
- **Real-world applications:** Coding assistants, AI customer support, reasoning agents.
<br>

### 🛠️ Phase 7 Projects
#### Project 57: Phase 7 Project 1: Local PDF RAG System
- **Difficulty:** Beginner
- **Skills learned:** Applied Large Language Models (LLMs) & Agents
- **Estimated time:** 5 hours
- **Technologies:** vLLM, LangChain, PEFT, TRL
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 58: Phase 7 Project 2: QLoRA Fine-tune on Custom Data
- **Difficulty:** Intermediate
- **Skills learned:** Applied Large Language Models (LLMs) & Agents
- **Estimated time:** 10 hours
- **Technologies:** vLLM, LangChain, PEFT, TRL
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 59: Phase 7 Project 3: Agent with Web Search Tools
- **Difficulty:** Advanced
- **Skills learned:** Applied Large Language Models (LLMs) & Agents
- **Estimated time:** 15 hours
- **Technologies:** vLLM, LangChain, PEFT, TRL
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 60: Phase 7 Project 4: Implement DPO from scratch
- **Difficulty:** Expert
- **Skills learned:** Applied Large Language Models (LLMs) & Agents
- **Estimated time:** 20 hours
- **Technologies:** vLLM, LangChain, PEFT, TRL
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 61: Phase 7 Project 5: Deploy vLLM Server
- **Difficulty:** Beginner
- **Skills learned:** Applied Large Language Models (LLMs) & Agents
- **Estimated time:** 25 hours
- **Technologies:** vLLM, LangChain, PEFT, TRL
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 62: Phase 7 Project 6: Multi-Agent Debate System
- **Difficulty:** Intermediate
- **Skills learned:** Applied Large Language Models (LLMs) & Agents
- **Estimated time:** 30 hours
- **Technologies:** vLLM, LangChain, PEFT, TRL
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 63: Phase 7 Project 7: Prompt Engineering Evaluation Suite
- **Difficulty:** Advanced
- **Skills learned:** Applied Large Language Models (LLMs) & Agents
- **Estimated time:** 35 hours
- **Technologies:** vLLM, LangChain, PEFT, TRL
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 64: Phase 7 Project 8: KV Cache visualizer
- **Difficulty:** Expert
- **Skills learned:** Applied Large Language Models (LLMs) & Agents
- **Estimated time:** 40 hours
- **Technologies:** vLLM, LangChain, PEFT, TRL
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.


---
# Phase 8: Generative AI & Multimodal
**Purpose:** Build systems that create images, audio, and video.
- **Estimated Time:** 6-8 weeks
- **Difficulty:** Hard
- **Required Prerequisites:** Phase 5 & 7
- **Mathematics Required:** Stochastic differential equations (basics)
- **Programming Required:** PyTorch
- **Libraries to Learn:** Diffusers, Accelerate
- **Common Mistakes:** Not understanding the math behind diffusion processes.

### 📖 Reading, Videos & Papers
- **Books:** LDM Paper
- **Videos/Courses:** HF Diffusion Course

### 🏆 Milestones & Progress Checklist
- [ ] Train a GAN
- [ ] Fine-tune Stable Diffusion

### 📚 Core Topics Deep Dive
#### 🧠 Topic: Generative AI & Multimodal
- **Definition:** Models that generate novel content (images, video, audio) across modalities.
- **Why it matters:** Revolutionizing creative industries, synthetic data generation, and human-computer interaction.
- **Prerequisites:** Phase 5 (CV) & Phase 7 (LLMs).
- **Learning objectives:** GANs, VAEs, Diffusion Models (DDPM), Stable Diffusion, Flux, Audio Generation, CLIP.
- **Resources:**
  - *Books:* Generative Deep Learning (Foster)
  - *Courses:* Hugging Face Diffusion Course
  - *YouTube:* Umar Jamil (Paper read-throughs)
- **Official documentation:** Hugging Face Diffusers
- **Important papers:** High-Resolution Image Synthesis with Latent Diffusion Models
- **Implementation exercises:** Implement a basic GAN to generate digits.
- **Projects:** Mini: Text-to-Image pipeline using Diffusers | Large: Custom fine-tuned Diffusion model (ControlNet/DreamBooth) for specific art style
- **Interview questions:** What is the forward and reverse process in Diffusion?
- **Advanced topics:** Video Generation (Sora-style architectures), Flow Matching.
- **Real-world applications:** Art generation, deepfakes, synthetic training data.
<br>

### 🛠️ Phase 8 Projects
#### Project 65: Phase 8 Project 1: DCGAN for Anime Faces
- **Difficulty:** Beginner
- **Skills learned:** Applied Generative AI & Multimodal
- **Estimated time:** 5 hours
- **Technologies:** Diffusers, PyTorch
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 66: Phase 8 Project 2: VAE for Latent Space Interpolation
- **Difficulty:** Intermediate
- **Skills learned:** Applied Generative AI & Multimodal
- **Estimated time:** 10 hours
- **Technologies:** Diffusers, PyTorch
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 67: Phase 8 Project 3: Stable Diffusion Custom UI
- **Difficulty:** Advanced
- **Skills learned:** Applied Generative AI & Multimodal
- **Estimated time:** 15 hours
- **Technologies:** Diffusers, PyTorch
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 68: Phase 8 Project 4: ControlNet Architecture implementation
- **Difficulty:** Expert
- **Skills learned:** Applied Generative AI & Multimodal
- **Estimated time:** 20 hours
- **Technologies:** Diffusers, PyTorch
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 69: Phase 8 Project 5: Text-to-Speech API integration
- **Difficulty:** Beginner
- **Skills learned:** Applied Generative AI & Multimodal
- **Estimated time:** 25 hours
- **Technologies:** Diffusers, PyTorch
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 70: Phase 8 Project 6: LoRA for Flux model
- **Difficulty:** Intermediate
- **Skills learned:** Applied Generative AI & Multimodal
- **Estimated time:** 30 hours
- **Technologies:** Diffusers, PyTorch
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 71: Phase 8 Project 7: Audio Spectrogram Generator
- **Difficulty:** Advanced
- **Skills learned:** Applied Generative AI & Multimodal
- **Estimated time:** 35 hours
- **Technologies:** Diffusers, PyTorch
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 72: Phase 8 Project 8: Video frame interpolation
- **Difficulty:** Expert
- **Skills learned:** Applied Generative AI & Multimodal
- **Estimated time:** 40 hours
- **Technologies:** Diffusers, PyTorch
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.


---
# Phase 9: Reinforcement Learning
**Purpose:** Train agents via rewards.
- **Estimated Time:** 8-10 weeks
- **Difficulty:** Hard
- **Required Prerequisites:** Phase 4
- **Mathematics Required:** Bellman Equations, Markov Chains
- **Programming Required:** PyTorch
- **Libraries to Learn:** Ray RLlib, Gym/Gymnasium
- **Common Mistakes:** Reward hacking, unstable training loops.

### 📖 Reading, Videos & Papers
- **Books:** Sutton & Barto
- **Videos/Courses:** David Silver RL

### 🏆 Milestones & Progress Checklist
- [ ] Train PPO on a custom environment

### 📚 Core Topics Deep Dive
#### 🧠 Topic: Reinforcement Learning (RL)
- **Definition:** Training agents to make a sequence of decisions by maximizing a reward signal.
- **Why it matters:** Crucial for robotics, game AI, and aligning LLMs (RLHF).
- **Prerequisites:** Phase 4 (Deep Learning).
- **Learning objectives:** MDPs, Q-Learning, DQN, Policy Gradients, Actor-Critic, PPO, SAC.
- **Resources:**
  - *Books:* Reinforcement Learning: An Introduction (Sutton & Barto)
  - *Courses:* DeepMind RL Course (UCL)
  - *YouTube:* David Silver RL course
- **Official documentation:** Ray RLlib, Stable Baselines3
- **Important papers:** Proximal Policy Optimization Algorithms (Schulman)
- **Implementation exercises:** Implement tabular Q-learning for a grid world.
- **Projects:** Mini: Train an agent to play CartPole using DQN | Large: Multi-agent RL environment for traffic simulation
- **Interview questions:** Explain the Exploration vs Exploitation tradeoff. What is the Bellman equation?
- **Advanced topics:** Offline RL, Inverse Reinforcement Learning.
- **Real-world applications:** Robotics, stock trading, LLM alignment.
<br>

### 🛠️ Phase 9 Projects
#### Project 73: Phase 9 Project 1: Q-Learning Gridworld
- **Difficulty:** Beginner
- **Skills learned:** Applied Reinforcement Learning
- **Estimated time:** 5 hours
- **Technologies:** Ray RLlib, Stable Baselines3
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 74: Phase 9 Project 2: DQN for Atari Breakout
- **Difficulty:** Intermediate
- **Skills learned:** Applied Reinforcement Learning
- **Estimated time:** 10 hours
- **Technologies:** Ray RLlib, Stable Baselines3
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 75: Phase 9 Project 3: PPO for BipedalWalker
- **Difficulty:** Advanced
- **Skills learned:** Applied Reinforcement Learning
- **Estimated time:** 15 hours
- **Technologies:** Ray RLlib, Stable Baselines3
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 76: Phase 9 Project 4: Multi-Agent Hide and Seek
- **Difficulty:** Expert
- **Skills learned:** Applied Reinforcement Learning
- **Estimated time:** 20 hours
- **Technologies:** Ray RLlib, Stable Baselines3
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 77: Phase 9 Project 5: AlphaZero Tic-Tac-Toe
- **Difficulty:** Beginner
- **Skills learned:** Applied Reinforcement Learning
- **Estimated time:** 25 hours
- **Technologies:** Ray RLlib, Stable Baselines3
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 78: Phase 9 Project 6: Trading Bot RL Agent
- **Difficulty:** Intermediate
- **Skills learned:** Applied Reinforcement Learning
- **Estimated time:** 30 hours
- **Technologies:** Ray RLlib, Stable Baselines3
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 79: Phase 9 Project 7: Offline RL on D4RL
- **Difficulty:** Advanced
- **Skills learned:** Applied Reinforcement Learning
- **Estimated time:** 35 hours
- **Technologies:** Ray RLlib, Stable Baselines3
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 80: Phase 9 Project 8: Custom Gymnasium Environment
- **Difficulty:** Expert
- **Skills learned:** Applied Reinforcement Learning
- **Estimated time:** 40 hours
- **Technologies:** Ray RLlib, Stable Baselines3
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.


---
# Phase 10: MLOps & Engineering
**Purpose:** Deploy models to production.
- **Estimated Time:** 6-8 weeks
- **Difficulty:** Intermediate
- **Required Prerequisites:** Phase 0 & 4
- **Mathematics Required:** N/A
- **Programming Required:** Python, Bash, Docker
- **Libraries to Learn:** Docker, K8s, FastAPI, MLflow
- **Common Mistakes:** Ignoring model drift and logging.

### 📖 Reading, Videos & Papers
- **Books:** Designing ML Systems
- **Videos/Courses:** Made With ML

### 🏆 Milestones & Progress Checklist
- [ ] Deploy a model API via Docker and CI/CD

### 📚 Core Topics Deep Dive
#### 🧠 Topic: MLOps & Engineering
- **Definition:** Practices to deploy, monitor, and scale AI models in production reliably.
- **Why it matters:** A model in a notebook is useless. Industry needs models running efficiently in production.
- **Prerequisites:** Phase 0 (Linux/Docker) & Phase 3/4.
- **Learning objectives:** Docker, Kubernetes, FastAPI, CI/CD, MLflow, Weights & Biases, Cloud (AWS/GCP), Model Serving.
- **Resources:**
  - *Books:* Designing Machine Learning Systems (Chip Huyen)
  - *Courses:* Made With ML (Goku Mohandas), Coursera MLOps Specialization
  - *YouTube:* Abhishek Thakur
- **Official documentation:** Docker, MLflow, Ray docs
- **Important papers:** Hidden Technical Debt in Machine Learning Systems
- **Implementation exercises:** Dockerize a FastAPI model endpoint.
- **Projects:** Mini: Streamlit dashboard for a classification model | Large: End-to-end automated retraining pipeline on AWS with GitHub Actions
- **Interview questions:** How do you detect model drift in production?
- **Advanced topics:** Kubeflow, TensorRT serving.
- **Real-world applications:** Enterprise AI platforms, scalable APIs.
<br>

### 🛠️ Phase 10 Projects
#### Project 81: Phase 10 Project 1: Dockerized FastAPI Model Endpoint
- **Difficulty:** Beginner
- **Skills learned:** Applied MLOps & Engineering
- **Estimated time:** 5 hours
- **Technologies:** Docker, K8s, MLflow, FastAPI
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 82: Phase 10 Project 2: GitHub Actions CI/CD for ML
- **Difficulty:** Intermediate
- **Skills learned:** Applied MLOps & Engineering
- **Estimated time:** 10 hours
- **Technologies:** Docker, K8s, MLflow, FastAPI
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 83: Phase 10 Project 3: MLflow Tracking Server Setup
- **Difficulty:** Advanced
- **Skills learned:** Applied MLOps & Engineering
- **Estimated time:** 15 hours
- **Technologies:** Docker, K8s, MLflow, FastAPI
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 84: Phase 10 Project 4: Gradio/Streamlit Model Hub
- **Difficulty:** Expert
- **Skills learned:** Applied MLOps & Engineering
- **Estimated time:** 20 hours
- **Technologies:** Docker, K8s, MLflow, FastAPI
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 85: Phase 10 Project 5: Kubernetes Model Deployment
- **Difficulty:** Beginner
- **Skills learned:** Applied MLOps & Engineering
- **Estimated time:** 25 hours
- **Technologies:** Docker, K8s, MLflow, FastAPI
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 86: Phase 10 Project 6: Model Drift Detection Script
- **Difficulty:** Intermediate
- **Skills learned:** Applied MLOps & Engineering
- **Estimated time:** 30 hours
- **Technologies:** Docker, K8s, MLflow, FastAPI
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 87: Phase 10 Project 7: A/B Testing Framework
- **Difficulty:** Advanced
- **Skills learned:** Applied MLOps & Engineering
- **Estimated time:** 35 hours
- **Technologies:** Docker, K8s, MLflow, FastAPI
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 88: Phase 10 Project 8: Serverless AWS Lambda Inference
- **Difficulty:** Expert
- **Skills learned:** Applied MLOps & Engineering
- **Estimated time:** 40 hours
- **Technologies:** Docker, K8s, MLflow, FastAPI
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.


---
# Phase 11: AI Systems & Hardware Acceleration
**Purpose:** Optimize models for speed and memory.
- **Estimated Time:** 8-12 weeks
- **Difficulty:** Expert
- **Required Prerequisites:** Phase 10
- **Mathematics Required:** Hardware Architecture
- **Programming Required:** CUDA C++, Triton, Python
- **Libraries to Learn:** FAISS, Chroma, TensorRT, Triton
- **Common Mistakes:** Ignoring hardware constraints (memory bandwidth vs compute bound).

### 📖 Reading, Videos & Papers
- **Books:** Parallel Programming
- **Videos/Courses:** Stanford CS149

### 🏆 Milestones & Progress Checklist
- [ ] Write a Triton Kernel
- [ ] Optimize with ONNX

### 📚 Core Topics Deep Dive
#### 🧠 Topic: AI Systems & Hardware Acceleration
- **Definition:** Optimizing AI workloads at the systems and hardware level.
- **Why it matters:** Training massive models requires distributed systems and squeezing every flop out of GPUs.
- **Prerequisites:** Phase 4 & Phase 10.
- **Learning objectives:** Vector Databases (FAISS, Milvus), GPU Architecture, CUDA, Triton, Parallel Computing.
- **Resources:**
  - *Books:* Programming Massively Parallel Processors (Kirk)
  - *Courses:* NVIDIA DLI, Stanford CS149
  - *YouTube:* Jeremy Howard (Fast.ai Deep Learning Foundations)
- **Official documentation:** CUDA Toolkit, OpenAI Triton docs
- **Important papers:** FlashAttention (Dao et al.)
- **Implementation exercises:** Write a basic matrix multiplication kernel in CUDA.
- **Projects:** Mini: Custom indexing mechanism using FAISS | Large: Implement FlashAttention in Triton
- **Interview questions:** What is GPU Shared Memory? Explain Ring All-Reduce.
- **Advanced topics:** Custom Silicon (TPUs, Groq), Kernel fusion.
- **Real-world applications:** Low-latency inference engines, Vector Search.
<br>

### 🛠️ Phase 11 Projects
#### Project 89: Phase 11 Project 1: Vector Search using FAISS
- **Difficulty:** Beginner
- **Skills learned:** Applied AI Systems & Hardware Acceleration
- **Estimated time:** 5 hours
- **Technologies:** CUDA, Triton, FAISS, ONNX
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 90: Phase 11 Project 2: Custom CUDA Matrix Multiply Kernel
- **Difficulty:** Intermediate
- **Skills learned:** Applied AI Systems & Hardware Acceleration
- **Estimated time:** 10 hours
- **Technologies:** CUDA, Triton, FAISS, ONNX
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 91: Phase 11 Project 3: Triton FlashAttention Implementation
- **Difficulty:** Advanced
- **Skills learned:** Applied AI Systems & Hardware Acceleration
- **Estimated time:** 15 hours
- **Technologies:** CUDA, Triton, FAISS, ONNX
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 92: Phase 11 Project 4: Deploy ChromaDB locally
- **Difficulty:** Expert
- **Skills learned:** Applied AI Systems & Hardware Acceleration
- **Estimated time:** 20 hours
- **Technologies:** CUDA, Triton, FAISS, ONNX
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 93: Phase 11 Project 5: ONNX Runtime Optimization
- **Difficulty:** Beginner
- **Skills learned:** Applied AI Systems & Hardware Acceleration
- **Estimated time:** 25 hours
- **Technologies:** CUDA, Triton, FAISS, ONNX
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 94: Phase 11 Project 6: TensorRT Engine builder
- **Difficulty:** Intermediate
- **Skills learned:** Applied AI Systems & Hardware Acceleration
- **Estimated time:** 30 hours
- **Technologies:** CUDA, Triton, FAISS, ONNX
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 95: Phase 11 Project 7: GPU Memory Profiler
- **Difficulty:** Advanced
- **Skills learned:** Applied AI Systems & Hardware Acceleration
- **Estimated time:** 35 hours
- **Technologies:** CUDA, Triton, FAISS, ONNX
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 96: Phase 11 Project 8: GraphDB Knowledge Graph Loader
- **Difficulty:** Expert
- **Skills learned:** Applied AI Systems & Hardware Acceleration
- **Estimated time:** 40 hours
- **Technologies:** CUDA, Triton, FAISS, ONNX
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.


---
# Phase 12: AI Research
**Purpose:** Contribute novel ideas.
- **Estimated Time:** Ongoing
- **Difficulty:** Expert
- **Required Prerequisites:** Phases 1-11
- **Mathematics Required:** Advanced Mathematical Maturity
- **Programming Required:** PyTorch
- **Libraries to Learn:** All
- **Common Mistakes:** Reading passively without reproducing code.

### 📖 Reading, Videos & Papers
- **Books:** arXiv
- **Videos/Courses:** Yannic Kilcher

### 🏆 Milestones & Progress Checklist
- [ ] Publish a paper/blog
- [ ] Open Source contribution

### 📚 Core Topics Deep Dive
#### 🧠 Topic: Frontier AI Research
- **Definition:** Creating novel algorithms, architectures, and pushing the boundaries of AI knowledge.
- **Why it matters:** To transition from consuming AI technology to creating it.
- **Prerequisites:** All previous phases.
- **Learning objectives:** Reading papers, reproducing results, writing ablation studies, benchmarking, publishing.
- **Resources:**
  - *Books:* The Art of Doing Science and Engineering (Hamming)
  - *Courses:* None (Self-directed)
  - *YouTube:* Yannic Kilcher
- **Official documentation:** arXiv
- **Important papers:** Read minimum 100 influential papers.
- **Implementation exercises:** Reproduce a recent arXiv paper from scratch without looking at its codebase.
- **Projects:** Mini: Write a blog post dissecting a complex paper | Large: Publish a novel architecture/dataset on arXiv and Hugging Face
- **Interview questions:** Walk me through your research process.
- **Advanced topics:** Peer review, Open Source maintainership.
- **Real-world applications:** Research Labs (OpenAI, DeepMind).
<br>

### 🛠️ Phase 12 Projects
#### Project 97: Phase 12 Project 1: Reproduce ResNet paper
- **Difficulty:** Beginner
- **Skills learned:** Applied AI Research
- **Estimated time:** 5 hours
- **Technologies:** PyTorch, LaTeX, Git
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 98: Phase 12 Project 2: Ablation Study on Attention Heads
- **Difficulty:** Intermediate
- **Skills learned:** Applied AI Research
- **Estimated time:** 10 hours
- **Technologies:** PyTorch, LaTeX, Git
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 99: Phase 12 Project 3: Benchmark LLMs on custom dataset
- **Difficulty:** Advanced
- **Skills learned:** Applied AI Research
- **Estimated time:** 15 hours
- **Technologies:** PyTorch, LaTeX, Git
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 100: Phase 12 Project 4: Write comprehensive literature review
- **Difficulty:** Expert
- **Skills learned:** Applied AI Research
- **Estimated time:** 20 hours
- **Technologies:** PyTorch, LaTeX, Git
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 101: Phase 12 Project 5: Contribute to HuggingFace Transformers
- **Difficulty:** Beginner
- **Skills learned:** Applied AI Research
- **Estimated time:** 25 hours
- **Technologies:** PyTorch, LaTeX, Git
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 102: Phase 12 Project 6: Publish custom dataset to HF
- **Difficulty:** Intermediate
- **Skills learned:** Applied AI Research
- **Estimated time:** 30 hours
- **Technologies:** PyTorch, LaTeX, Git
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 103: Phase 12 Project 7: Write optimization blog post
- **Difficulty:** Advanced
- **Skills learned:** Applied AI Research
- **Estimated time:** 35 hours
- **Technologies:** PyTorch, LaTeX, Git
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 104: Phase 12 Project 8: Propose novel activation function
- **Difficulty:** Expert
- **Skills learned:** Applied AI Research
- **Estimated time:** 40 hours
- **Technologies:** PyTorch, LaTeX, Git
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.


---
# Phase 13: Specializations
**Purpose:** Apply AI to high-impact domains.
- **Estimated Time:** Ongoing
- **Difficulty:** Variable
- **Required Prerequisites:** Varies
- **Mathematics Required:** Varies
- **Programming Required:** Varies
- **Libraries to Learn:** Varies
- **Common Mistakes:** Ignoring domain experts.

### 📖 Reading, Videos & Papers
- **Books:** Domain Journals
- **Videos/Courses:** Varies

### 🏆 Milestones & Progress Checklist
- [ ] Build a domain-specific portfolio

### 📚 Core Topics Deep Dive
#### 🧠 Topic: AI Specializations
- **Definition:** Deep-diving into domain-specific applications of AI.
- **Why it matters:** Most high-paying and impactful roles require domain expertise combined with AI.
- **Prerequisites:** Core roadmap.
- **Learning objectives:** Learn constraints and data structures of specific domains (e.g., Healthcare, Finance, Robotics).
- **Resources:**
  - *Books:* Domain specific literature.
  - *Courses:* Domain specific courses.
  - *YouTube:* N/A
- **Official documentation:** N/A
- **Important papers:** AlphaFold (Biology), BloombergGPT (Finance)
- **Implementation exercises:** Acquire domain-specific datasets.
- **Projects:** Mini: Build a domain-specific baseline model | Large: State-of-the-art implementation in your chosen domain
- **Interview questions:** Domain specific constraints (e.g., HIPAA for Healthcare AI).
- **Advanced topics:** Cross-disciplinary innovation.
- **Real-world applications:** Autonomous driving, drug discovery, algorithmic trading.
<br>

### 🛠️ Phase 13 Projects
#### Project 105: Phase 13 Project 1: Healthcare: DICOM viewer and classifier
- **Difficulty:** Beginner
- **Skills learned:** Applied Specializations
- **Estimated time:** 5 hours
- **Technologies:** Domain specific tools
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 106: Phase 13 Project 2: Finance: Algorithmic Trading Backtester
- **Difficulty:** Intermediate
- **Skills learned:** Applied Specializations
- **Estimated time:** 10 hours
- **Technologies:** Domain specific tools
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 107: Phase 13 Project 3: Robotics: ROS2 Navigation Stack
- **Difficulty:** Advanced
- **Skills learned:** Applied Specializations
- **Estimated time:** 15 hours
- **Technologies:** Domain specific tools
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 108: Phase 13 Project 4: Audio: Music Genre Classifier
- **Difficulty:** Expert
- **Skills learned:** Applied Specializations
- **Estimated time:** 20 hours
- **Technologies:** Domain specific tools
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 109: Phase 13 Project 5: Security: Malware Detection via ML
- **Difficulty:** Beginner
- **Skills learned:** Applied Specializations
- **Estimated time:** 25 hours
- **Technologies:** Domain specific tools
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 110: Phase 13 Project 6: Science: Protein Folding Baseline
- **Difficulty:** Intermediate
- **Skills learned:** Applied Specializations
- **Estimated time:** 30 hours
- **Technologies:** Domain specific tools
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 111: Phase 13 Project 7: Gaming: Unity ML-Agents character
- **Difficulty:** Advanced
- **Skills learned:** Applied Specializations
- **Estimated time:** 35 hours
- **Technologies:** Domain specific tools
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.

#### Project 112: Phase 13 Project 8: Agriculture: Crop Disease classifier
- **Difficulty:** Expert
- **Skills learned:** Applied Specializations
- **Estimated time:** 40 hours
- **Technologies:** Domain specific tools
- **Deliverables:** GitHub Repo + README
- **Extensions:** Deploy to cloud, add unit tests.


---

# 🌍 Master Resource Library
### Universities & Institutions
- **MIT OCW:** 18.06 (Linear Algebra), 6.036 (Machine Learning)
- **Stanford:** CS224N (NLP), CS231N (CV), CS224W (Graphs), CS330 (Deep Multi-task/Meta Learning)
- **UC Berkeley:** CS285 (Deep Reinforcement Learning)
- **CMU:** Intro to Deep Learning (11-485)

### Companies & Frameworks
- **OpenAI:** Spinning Up in Deep RL, Research blog
- **Anthropic:** Constitutional AI papers, Mechanistic Interpretability research
- **Google DeepMind:** Research publications, AlphaFold papers
- **Hugging Face:** NLP/Diffusion courses, `transformers`, `peft`, `datasets` documentation
- **NVIDIA:** Deep Learning Institute (DLI), CUDA Toolkit documentation, TensorRT

### Platforms & Communities
- **Kaggle:** Competitions, Datasets, Notebooks (Crucial for Phase 2 & 3)
- **GitHub:** Explore trending repositories (vLLM, LangChain, LlamaIndex)
- **arXiv / Hugging Face Papers:** Daily reading for Phase 12+
- **Discord:** EleutherAI, Hugging Face, LangChain communities
- **Newsletters:** The Batch (DeepLearning.AI), TLDR AI, AlphaSignal

---

## 🚀 Final Words
Mastering AI is a marathon, not a sprint. The frontier of AI is moving faster than any other field in human history. To succeed, you must build strong foundations in mathematics and software engineering, write code daily, and constantly read new research papers.

**Start with Phase 0 today. Good luck.**
