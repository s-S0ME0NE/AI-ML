# 🧠 The Ultimate AI Mastery Roadmap
### From Absolute Beginner → Frontier AI Researcher & Engineer
### macOS Edition (Apple Silicon & Intel)

> **"The best time to start was yesterday. The best roadmap is the one that actually gets you there."**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform: macOS](https://img.shields.io/badge/Platform-macOS-lightgrey?logo=apple)](https://www.apple.com/macos/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

---

## 📋 Table of Contents

- [Introduction](#introduction)
- [Goals](#goals)
- [Prerequisites](#prerequisites)
- [How to Use This Roadmap](#how-to-use-this-roadmap)
- [Expected Timeline](#expected-timeline)
- [Difficulty Scale](#difficulty-scale)
- [Estimated Hours](#estimated-hours)
- [Learning Philosophy](#learning-philosophy)
- [How to Study Efficiently](#how-to-study-efficiently)
- [Common Mistakes](#common-mistakes)
- [Recommended Hardware](#recommended-hardware)
- [Recommended Software](#recommended-software)
- [Development Environment](#development-environment)
- [Phase 0 — Programming Foundations](#phase-0--programming-foundations)
- [Phase 1 — Mathematics for AI](#phase-1--mathematics-for-ai)
- [Phase 2 — Scientific Python Ecosystem](#phase-2--scientific-python-ecosystem)
- [Phase 3 — Classical Machine Learning](#phase-3--classical-machine-learning)
- [Phase 4 — Deep Learning](#phase-4--deep-learning)
- [Phase 5 — Computer Vision](#phase-5--computer-vision)
- [Phase 6 — Natural Language Processing](#phase-6--natural-language-processing)
- [Phase 7 — Large Language Models](#phase-7--large-language-models)
- [Phase 8 — Generative AI](#phase-8--generative-ai)
- [Phase 9 — Reinforcement Learning](#phase-9--reinforcement-learning)
- [Phase 10 — MLOps & Production AI](#phase-10--mlops--production-ai)
- [Phase 11 — AI Systems Engineering](#phase-11--ai-systems-engineering)
- [Phase 12 — AI Research](#phase-12--ai-research)
- [Phase 13 — Specializations](#phase-13--specializations)
- [Master Projects List (100+)](#master-projects-list-100)
- [Master Resources](#master-resources)
- [Master Libraries Reference](#master-libraries-reference)
- [Career Paths](#career-paths)

---

## Introduction

This roadmap is not a shortcut. It is a deliberate, structured, and uncompromising curriculum designed to take you from knowing almost nothing about AI to being capable of working at the frontier — reading, implementing, and publishing cutting-edge research, building production AI systems, and contributing meaningfully to the field.

This edition is written specifically for **macOS users**, including both Apple Silicon (M1/M2/M3/M4) and Intel Macs. Every command, install instruction, and tool recommendation has been verified for Mac. Where CUDA/NVIDIA GPU access is needed (Phases 7–11), cloud GPU options are recommended and explained.

The AI field is enormous. Most roadmaps fail because they are either too shallow (a list of YouTube videos), too narrow (only covering one framework), or too disconnected from real practice. This roadmap is built around:

- **First-principles understanding** — you will know *why* things work, not just *that* they work
- **Hands-on building** — you will implement everything from scratch at least once
- **Progressive depth** — each phase builds on the last with deliberate complexity increases
- **Research awareness** — you will learn to read, reproduce, and eventually extend papers
- **Production readiness** — you will learn how to ship real systems, not just notebooks
- **Mac-native** — every command runs on macOS out of the box

You will not finish this in three months. Depending on your starting point and available time, this roadmap represents **2–4 years of serious, focused study**. That is not a bug — that is the price of genuine expertise.

---

## Goals

By completing this roadmap, you will be capable of:

| Capability | Description |
|---|---|
| 🏗️ **Build from scratch** | Implement neural networks, transformers, diffusion models without frameworks |
| 📖 **Read papers** | Understand and critically evaluate NeurIPS, ICML, ICLR, ACL papers |
| 🔁 **Reproduce research** | Re-implement SOTA results from recent papers |
| 🧪 **Train large models** | Run pretraining and fine-tuning jobs (locally + cloud) |
| 🤖 **Build LLMs** | Understand and implement full transformer pipelines |
| 🎯 **Fine-tune LLMs** | Apply LoRA, QLoRA, RLHF, DPO to open-source models |
| 🕵️ **Build AI agents** | Design multi-step reasoning, tool-using, memory-augmented agents |
| 🖼️ **Multimodal systems** | Build systems that combine vision, language, audio |
| 🚀 **Ship to production** | Deploy models with proper monitoring, scaling, and reliability |
| 🧩 **Open source** | Contribute meaningfully to major AI repositories |
| 🏢 **Industry-ready** | Work as ML Engineer or AI Research Engineer at top labs |
| 🎓 **Research** | Write, submit, and publish AI research papers |

---

## Prerequisites

This roadmap assumes **almost nothing**. You should have:

- [x] Basic computer literacy (can use Terminal, install apps)
- [x] Some exposure to programming (even if minimal)
- [x] A Mac (Apple Silicon M1/M2/M3/M4 strongly preferred; Intel works for Phases 0–6)
- [x] Genuine curiosity and willingness to struggle

You do **not** need:
- A CS degree
- Prior ML experience
- An external GPU (for Phases 0–6)
- A PhD

---

## How to Use This Roadmap

```
┌─────────────────────────────────────────────────────────────┐
│  1. Read each phase fully before starting it               │
│  2. Check off prerequisites before moving forward          │
│  3. Build EVERY project — reading alone teaches nothing    │
│  4. Use the checklists to track your progress              │
│  5. Return to earlier phases when you feel shaky           │
│  6. Spend at least 50% of your time coding, not watching   │
│  7. Join communities: Discord, Reddit, Twitter/X, GitHub   │
│  8. Write about what you learn (blog, notes, GitHub)       │
└─────────────────────────────────────────────────────────────┘
```

**The 70-20-10 Rule:**
- **70%** of your time: building projects and writing code
- **20%** of your time: reading books, papers, and documentation
- **10%** of your time: watching lectures and tutorials

---

## Expected Timeline

| Phase | Name | Duration | Cumulative |
|---|---|---|---|
| Phase 0 | Programming Foundations | 4–8 weeks | 2 months |
| Phase 1 | Mathematics | 8–16 weeks | 6 months |
| Phase 2 | Scientific Python | 2–4 weeks | 7 months |
| Phase 3 | Classical ML | 6–10 weeks | 9 months |
| Phase 4 | Deep Learning | 8–12 weeks | 12 months |
| Phase 5 | Computer Vision | 6–10 weeks | 14 months |
| Phase 6 | NLP | 6–10 weeks | 16 months |
| Phase 7 | LLMs | 8–12 weeks | 19 months |
| Phase 8 | Generative AI | 6–10 weeks | 22 months |
| Phase 9 | Reinforcement Learning | 8–12 weeks | 25 months |
| Phase 10 | MLOps | 4–8 weeks | 27 months |
| Phase 11 | AI Systems | 4–8 weeks | 29 months |
| Phase 12 | AI Research | Ongoing | — |
| Phase 13 | Specialization | 6–12 months | 3–4 years |

> **Note:** Times assume 10–20 hours/week of focused study. Full-time study (40+ hrs/week) can compress this significantly.

---

## Difficulty Scale

| Level | Symbol | Description |
|---|---|---|
| Beginner | 🟢 | No prior knowledge needed |
| Intermediate | 🟡 | Requires Phase 0–2 |
| Advanced | 🔴 | Requires Phases 0–6 |
| Expert | 🟣 | Requires most prior phases |
| Research | ⚫ | Frontier knowledge required |

---

## Estimated Hours

| Category | Hours |
|---|---|
| Reading & Lectures | ~600 hrs |
| Coding & Projects | ~1,400 hrs |
| Research & Papers | ~400 hrs |
| Community & Review | ~200 hrs |
| **Total** | **~2,600 hrs** |

---

## Learning Philosophy

### 1. Understand Before Memorizing
Never memorize a formula you don't understand. If you can derive it from scratch, you actually know it.

### 2. Implement Everything at Least Once
Before using a library, implement the thing it does. Write backpropagation before using autograd. Write attention before using `nn.MultiheadAttention`. This cements true understanding.

### 3. Learn by Doing, Not Watching
A 3-hour lecture you follow passively teaches less than 30 minutes of struggling with a bug in your own code.

### 4. Embrace Confusion
Confusion is the feeling of your brain forming new connections. If you are never confused, you are not learning at the frontier of your knowledge.

### 5. Build a Portfolio That Proves You Know What You Know
Your GitHub is your degree. Projects beat certificates every single time.

### 6. Cultivate Mathematical Maturity
AI is fundamentally mathematical. You cannot shortcut the math. But you can learn it in context — implementing gradient descent makes calculus more intuitive than any pure math course.

### 7. Stay Connected to Research
Read at least one paper per week, even if you don't understand everything. Over time, reading papers becomes fast and natural.

---

## How to Study Efficiently

```
Morning (High Energy):    Complex derivations, hard problems, paper reading
Afternoon (Medium Energy): Coding projects, debugging, implementing
Evening (Lower Energy):   Review notes, watch lectures, read blogs

Spaced Repetition:        Use Anki for formulas, definitions, key concepts
Pomodoro:                 25-min focused blocks, 5-min breaks
Weekly Review:            Every Sunday, review what you learned and update notes
Monthly Projects:         Ship something every month, no matter how small
```

**Recommended Tools:**
- **Anki** — Spaced repetition flashcards
- **Obsidian / Notion** — Personal knowledge base
- **GitHub** — Version control everything
- **Weights & Biases** — Experiment tracking from Day 1
- **Overleaf** — LaTeX for when you write papers

---

## Common Mistakes

| ❌ Mistake | ✅ Fix |
|---|---|
| Watching lectures without coding | Code along, then rebuild from scratch |
| Skipping math to get to "the good stuff" | Math IS the good stuff — invest in it |
| Tutorial hell — endlessly following guides | Build your own projects with incomplete knowledge |
| Only using high-level APIs | Implement from scratch first |
| Neglecting version control | Git commit from day 1 |
| Not reading papers | Start with 1 paper/week, no matter how slow |
| Trying to learn everything at once | Follow the phase sequence |
| Giving up when stuck | Struggle is the signal of growth |
| Never shipping | Release projects publicly, imperfect is fine |
| Isolation | Join Discord/Slack communities |
| Waiting for a big GPU | Mac MPS is enough for Phases 0–6; rent cloud for the rest |

---

## Recommended Hardware

### Mac-Specific GPU Strategy

Apple Silicon Macs have **unified memory** — GPU and CPU share the same RAM pool. This is a major advantage: a 64GB M3 Max can run a 7B model entirely in memory.

| Mac | RAM | Good For |
|---|---|---|
| M1/M2 MacBook Air 8GB | 8GB | Phases 0–4 (small models) |
| M1/M2 MacBook Pro 16GB | 16GB | Phases 0–5 |
| M2/M3 Pro 32GB | 32GB | Phases 0–7, fine-tune 7B |
| M3/M4 Max 64GB+ | 64GB+ | Phases 0–11, fine-tune 13B |

### Cloud GPU (Required for Phases 7–11)

| Service | Best For | Cost |
|---|---|---|
| [Google Colab Pro](https://colab.research.google.com) | Learning, experimentation | ~$10/month |
| [Vast.ai](https://vast.ai) | Training runs, flexible | ~$0.30–$1.50/hr |
| [RunPod](https://runpod.io) | Training, reliable | ~$0.30–$1.00/hr |
| [Lambda Labs](https://lambdalabs.com) | Longer research jobs | ~$0.50–$2.00/hr |
| [AWS SageMaker](https://aws.amazon.com/sagemaker/) | Production | Varies |
| [GCP Vertex AI](https://cloud.google.com/vertex-ai) | Production | Varies |

> **Rule of thumb:** Use your Mac for all code development and testing. Rent a cloud GPU (A100 or H100) for serious training runs. This is how most professional ML engineers work.

---

## Recommended Software

```bash
# Terminal: iTerm2 (much better than default Terminal)
# Download from: https://iterm2.com/

# Shell: zsh (default on Mac since Catalina) ✅
# Shell framework: Oh My Zsh — adds plugins, themes, autocomplete
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# Package manager: Homebrew (essential — like apt for Mac)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# After installing Homebrew, add to ~/.zshrc (Apple Silicon):
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zshrc
source ~/.zshrc

# Essential tools
brew install git wget curl tmux htop neovim
brew install pyenv                # Python version management
brew install --cask docker        # Docker Desktop for Mac
brew install --cask iterm2        # Better terminal (if not already)

# GPU monitoring (Mac equivalent of nvidia-smi)
pip install asitop                # GPU/CPU monitor for Apple Silicon
# Run with: sudo asitop

# Editors
brew install --cask visual-studio-code   # Primary editor
brew install --cask cursor               # AI-native editor (highly recommended)
```

---

## Development Environment

### Initial Setup

```bash
# 1. Install Homebrew (if not already done)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 2. Install pyenv
brew install pyenv

# Add pyenv to ~/.zshrc (Mac uses zsh by default)
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
echo 'eval "$(pyenv init -)"' >> ~/.zshrc
source ~/.zshrc

# 3. Install Python 3.11
pyenv install 3.11.9
pyenv global 3.11.9
python --version  # Should show 3.11.9

# 4. Install Miniforge (conda for Apple Silicon — MUCH better than Anaconda)
brew install --cask miniforge
conda init zsh
source ~/.zshrc

# 5. Create AI environment
conda create -n ai python=3.11 -y
conda activate ai

# 6. Install PyTorch for Mac (MPS support built-in — no CUDA flag needed)
pip install torch torchvision torchaudio

# Verify MPS is available
python -c "
import torch
print('PyTorch version:', torch.__version__)
print('MPS available:', torch.backends.mps.is_available())
print('MPS built:', torch.backends.mps.is_built())
"

# 7. Install core packages
pip install numpy scipy pandas matplotlib seaborn scikit-learn
pip install transformers datasets accelerate
pip install jupyter jupyterlab notebook
pip install wandb mlflow

# 8. Install uv (ultra-fast Python package installer)
pip install uv
# Usage: uv pip install package_name (much faster than pip)
```

### Device Detection — The Mac Pattern

Every PyTorch script in this roadmap should use this device detection pattern instead of CUDA-only:

```python
import torch

def get_device():
    """Mac-compatible device detection."""
    if torch.cuda.is_available():
        return torch.device('cuda')           # NVIDIA GPU (cloud)
    elif torch.backends.mps.is_available():
        return torch.device('mps')            # Apple Silicon ✅
    else:
        return torch.device('cpu')            # Fallback

device = get_device()
print(f"Using device: {device}")

# Move tensors/models to device
x = torch.randn(3, 4).to(device)
model = MyModel().to(device)
```

> **Note:** Throughout this roadmap, wherever you see `torch.device('cuda')`, replace it with `get_device()`. MPS supports the vast majority of PyTorch operations.

### MPS Limitations to Know

```python
# A few operations fall back to CPU on MPS — this is automatic and fine
# Known limitations (as of PyTorch 2.x):
# - Some complex64/float64 operations → use float32
# - bitsandbytes (4-bit quantization) → not supported; use cloud GPU
# - Triton CUDA kernels → not supported; use cloud GPU

# For most operations, MPS just works:
import torch
device = torch.device('mps')

A = torch.randn(1000, 1000, device=device)
B = torch.randn(1000, 1000, device=device)
C = A @ B   # Fast matrix multiply on Apple GPU ✅
```

### Recommended VS Code Extensions

```
Python (Microsoft)
Pylance
Jupyter
GitLens
GitHub Copilot (or use Cursor)
Docker
Rainbow CSV
Error Lens
Remote - SSH          ← critical for connecting to cloud GPU instances
```

### Recommended Project Structure

```
your-project/
├── README.md
├── pyproject.toml
├── requirements.txt
├── .env.example
├── .gitignore
├── data/
│   ├── raw/
│   ├── processed/
│   └── external/
├── notebooks/
│   ├── 01_exploration.ipynb
│   ├── 02_preprocessing.ipynb
│   └── 03_modeling.ipynb
├── src/
│   ├── __init__.py
│   ├── data/
│   │   ├── __init__.py
│   │   └── loader.py
│   ├── models/
│   │   ├── __init__.py
│   │   └── model.py
│   ├── training/
│   │   ├── __init__.py
│   │   └── trainer.py
│   └── utils/
│       ├── __init__.py
│       └── helpers.py
├── tests/
│   ├── test_data.py
│   └── test_model.py
├── scripts/
│   ├── train.py
│   └── evaluate.py
├── configs/
│   └── config.yaml
└── outputs/
    ├── models/
    ├── logs/
    └── figures/
```

---

# Phase 0 — Programming Foundations

> **"You cannot build a skyscraper on sand. Programming fundamentals are your foundation."**

---

### 🎯 Purpose
Build the technical foundation required for all AI work. Without solid programming, version control, macOS terminal skills, and debugging ability, every subsequent phase becomes exponentially harder.

### 📊 Phase Overview

| Item | Detail |
|---|---|
| **Estimated Time** | 4–8 weeks |
| **Difficulty** | 🟢 Beginner |
| **Prerequisite** | Basic computer literacy |
| **Outcome** | Job-ready Python developer |

---

### Python Mastery

**Core Python:**
```python
# Variables, types, operators
# Control flow (if/elif/else, for, while)
# Functions, *args, **kwargs, closures
# Classes, OOP, dunder methods, inheritance
# Decorators, generators, context managers
# Comprehensions (list, dict, set, generator)
# Exception handling, custom exceptions
# Modules, packages, __init__.py
# Type hints (typing module)
# Dataclasses
# Abstract base classes
```

**Advanced Python:**
```python
# Itertools, functools
# Threading vs multiprocessing
# Async/await, asyncio
# Memory management, garbage collection
# Profiling: cProfile, line_profiler, memory_profiler
# Metaclasses (understand, don't overuse)
```

**Best Books:**
- 📗 *Fluent Python* — Luciano Ramalho (the definitive Python book)
- 📘 *Python Tricks* — Dan Bader (practical patterns)
- 📕 *Effective Python* — Brett Slatkin
- 📙 *Python Cookbook* — Beazley & Jones

**Best Courses:**
- [Python for Everybody](https://www.coursera.org/specializations/python) — Coursera
- [Python Tutorial — Official Docs](https://docs.python.org/3/tutorial/)
- [Real Python](https://realpython.com) — Deep dives on specific topics

**Key Implementations:**
```python
# Implement these from scratch to prove mastery:
# 1. Linked List (singly and doubly)
# 2. Stack and Queue
# 3. Binary Search Tree
# 4. Hash Map (with collision handling)
# 5. Graph (adjacency list + matrix)
# 6. Quicksort, mergesort
# 7. BFS, DFS
# 8. Dijkstra's algorithm
# 9. Decorator that memoizes results
# 10. Context manager for timing code blocks
```

---

### Git & Version Control

```bash
# Core Git workflow
git init
git clone https://github.com/user/repo.git
git add .
git commit -m "feat: add transformer attention implementation"
git push origin main

# Branching
git checkout -b feature/gpt-from-scratch
git merge feature/gpt-from-scratch
git rebase main

# On Mac — set up SSH key for GitHub
ssh-keygen -t ed25519 -C "your_email@example.com"
# Add ~/.ssh/id_ed25519.pub to GitHub Settings → SSH Keys

# GitHub CLI (very useful on Mac)
brew install gh
gh auth login
gh repo create my-project --public
gh pr create
```

**Resources:**
- 📗 *Pro Git* — Scott Chacon (free at git-scm.com)
- [Oh My Git!](https://ohmygit.org/) — Interactive game to learn Git
- [Learn Git Branching](https://learngitbranching.js.org/) — Visual interactive tutorial

---

### macOS Terminal & Command Line

Mac's Terminal (or iTerm2) is a full Unix environment. Almost everything from Linux tutorials works directly.

```bash
# Navigation — identical to Linux
ls -la                  # list files with details
cd ~/projects           # change directory (~ = home = /Users/yourname)
pwd                     # print working directory
find . -name "*.py"     # find Python files
open .                  # open current folder in Finder (Mac-only, handy)
open file.pdf           # open any file in default app (Mac-only)

# File Operations
cp file.py backup.py
mv old_name.py new_name.py
rm -rf directory/
mkdir -p nested/deep/folder
cat file.py | head -50

# Text Processing
grep -r "def train" src/     # search in all files recursively
sed -i '' 's/old/new/g' file.py  # Mac sed needs '' after -i (different from Linux!)
awk '{print $1}' data.csv
sort -u file.txt | wc -l

# Mac-specific
pbcopy < file.txt        # copy file to clipboard
pbpaste > file.txt       # paste clipboard to file
open -a "Visual Studio Code" .  # open VS Code in current dir
say "training complete"  # text-to-speech (great for long training runs!)

# Process Management
ps aux | grep python
kill -9 PID
# Mac activity monitor from terminal:
top -o cpu               # sort by CPU usage
sudo asitop              # GPU/CPU monitor for Apple Silicon (pip install asitop)

# Networking
curl -O https://example.com/file.zip
wget https://example.com/file.zip  # brew install wget first
ssh user@remote_server   # connect to cloud GPU instance
scp file.py user@server:~/  # copy to server

# Homebrew package management (Mac equivalent of apt)
brew search package_name
brew install package_name
brew upgrade               # update all packages
brew list                  # show installed packages
brew doctor                # check for issues

# tmux — terminal multiplexer (same as Linux)
brew install tmux
tmux new -s training       # new session named "training"
tmux attach -t training    # reattach after disconnect
# Ctrl+b d  → detach session (keeps running!)
# Ctrl+b c  → new window
# Ctrl+b %  → split vertical
```

**Zsh Configuration (Mac default shell):**

```bash
# ~/.zshrc — your shell config file (equivalent of .bashrc on Linux)
# Edit it: code ~/.zshrc  or  nano ~/.zshrc

# Useful aliases to add to ~/.zshrc:
alias ll='ls -la'
alias gs='git status'
alias gp='git push'
alias gc='git commit -m'
alias py='python'
alias jl='jupyter lab'
alias act='conda activate ai'

# Add Homebrew to PATH (Apple Silicon — important!)
eval "$(/opt/homebrew/bin/brew shellenv)"

# Add pyenv
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"

# Show git branch in prompt (Oh My Zsh does this automatically)
# Theme recommendation: powerlevel10k
# brew install --cask font-hack-nerd-font
# then set ZSH_THEME="powerlevel10k/powerlevel10k" in ~/.zshrc

# Reload shell config
source ~/.zshrc
```

**Resources:**
- 📗 *The Linux Command Line* — William Shotts (97% applies to Mac Terminal)
- [Mac Command Line Tutorial](https://www.learnenough.com/command-line-tutorial) — Michael Hartl

---

### Data Structures & Algorithms

**Essential Topics:**
```
Arrays, Strings
Linked Lists
Stacks, Queues, Deques
Hash Tables / Hash Maps
Trees: BST, AVL, Red-Black
Heaps / Priority Queues
Graphs: BFS, DFS, Dijkstra, Bellman-Ford
Sorting: Quicksort, Mergesort, Heapsort, Timsort
Searching: Binary Search
Dynamic Programming
Greedy Algorithms
Backtracking
Divide and Conquer
Recursion & Memoization
Big-O, Big-Ω, Big-Θ notation
```

**Resources:**
- 📗 *Algorithm Design* — Kleinberg & Tardos
- 📘 *Cracking the Coding Interview* — Gayle McDowell
- [NeetCode](https://neetcode.io/) — Curated LeetCode by pattern
- [LeetCode](https://leetcode.com/) — Practice (aim for 100 medium problems)
- [Visualgo](https://visualgo.net/) — Visual algorithm animations

**Practice Plan:**
```
Week 1-2: Arrays, Strings, Hash Maps (30 easy problems)
Week 3-4: Trees, Graphs (30 medium problems)
Week 5-6: DP, Backtracking (40 medium problems)
Goal: 100 problems solved before Phase 3
```

---

### Clean Code & Testing

```python
import pytest

# Clean Code Principles:
# 1. Meaningful names — reader should understand intent
# 2. Functions do ONE thing
# 3. DRY (Don't Repeat Yourself)
# 4. SOLID principles
# 5. Comments explain WHY, not WHAT

def test_softmax_sums_to_one():
    import numpy as np
    x = np.array([1.0, 2.0, 3.0])
    result = softmax(x)
    assert np.allclose(result.sum(), 1.0)
    assert (result > 0).all()

# Run tests:
# pytest tests/ -v --cov=src

# Code formatting (install these)
pip install ruff black mypy

# Auto-format on save in VS Code — add to settings.json:
# "[python]": { "editor.defaultFormatter": "charliermarsh.ruff" }
```

**Resources:**
- 📗 *Clean Code* — Robert C. Martin
- 📘 *The Pragmatic Programmer* — Hunt & Thomas

---

### 🏗️ Phase 0 Projects

#### Project 0.1 — Python Swiss Army Knife 🟢
CLI tool with 5+ useful functions (text processing, file manipulation, etc.)
**Time:** 3–5 hours | **Deliverables:** Published GitHub repo with README

#### Project 0.2 — Data Structures from Scratch 🟢
LinkedList, Stack, Queue, BST, HashMap with full pytest test suite
**Time:** 8–12 hours | **Deliverables:** Clean Python package

#### Project 0.3 — Algorithm Visualizer 🟡
Terminal visualizer for sorting algorithms with step-by-step animation
**Time:** 10–15 hours

#### Project 0.4 — Mac Dev Environment Script 🟢
Automated shell script that sets up a fresh Mac with all your tools
**Time:** 4–6 hours | **Deliverables:** GitHub dotfiles repo

---

### ✅ Phase 0 Checklist

```
Programming
□ Can write Python without looking things up
□ Understand list/dict/set comprehensions
□ Can write decorators and generators
□ Understand async/await
□ Can profile Python code for performance

Git & GitHub
□ Daily commits to at least one project
□ Created and merged a PR
□ Written good commit messages
□ Set up SSH keys for GitHub via ssh-keygen

macOS Terminal
□ Comfortable in iTerm2 without Finder
□ Can write zsh scripts
□ Understand ~/.zshrc and how to configure shell
□ Can use tmux to manage multiple sessions
□ Know Mac-specific commands (open, pbcopy, say)

Data Structures & Algorithms
□ Implemented 8+ data structures from scratch
□ Solved 100+ LeetCode problems
□ Can explain Big-O for any code you write
□ Understand when to use which data structure

Clean Code
□ Every project has a README
□ Every project has tests (pytest)
□ Code follows consistent style (ruff, black)
□ Type hints on all functions
```

---

# Phase 1 — Mathematics for AI

> **"You can use libraries without the math, but you cannot innovate without it."**

---

### 📊 Phase Overview

| Item | Detail |
|---|---|
| **Estimated Time** | 8–16 weeks |
| **Difficulty** | 🟡 Intermediate |
| **Prerequisite** | Phase 0 complete |
| **Outcome** | Mathematical maturity for AI research |

---

### Linear Algebra

**Core Concepts:**
```
Vectors: definition, operations, norms (L1, L2, Lp, L∞)
Matrices: operations, transpose, inverse, determinant
Matrix multiplication: geometric interpretation
Linear transformations: rotation, scaling, shear
Systems of linear equations: Gaussian elimination
Rank, null space, column space, row space
Orthogonality: dot product, projections
Eigenvalues and eigenvectors: definition, computation, interpretation
Eigendecomposition: A = VΛV⁻¹
Symmetric matrices and positive definite matrices
Singular Value Decomposition (SVD): A = UΣVᵀ
Principal Component Analysis (PCA): derivation from SVD
Matrix norms: Frobenius, spectral, nuclear
Trace and its properties
Kronecker product
Matrix calculus: gradient, Jacobian, Hessian
```

**Best Resources:**
- 📗 *Introduction to Linear Algebra* — Gilbert Strang (THE linear algebra book)
- 🎥 [3Blue1Brown Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) — MUST WATCH
- 🎥 [Gilbert Strang MIT 18.06](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/)
- 📘 *Linear Algebra Done Right* — Sheldon Axler

**Key Implementations:**
```python
import numpy as np

# 1. Gram-Schmidt orthogonalization
def gram_schmidt(vectors):
    basis = []
    for v in vectors:
        w = v.copy()
        for b in basis:
            w -= np.dot(v, b) * b
        if np.linalg.norm(w) > 1e-10:
            basis.append(w / np.linalg.norm(w))
    return np.array(basis)

# 2. Power iteration for dominant eigenvalue
def power_iteration(A, n_iterations=100):
    b = np.random.randn(A.shape[1])
    for _ in range(n_iterations):
        b = A @ b
        b = b / np.linalg.norm(b)
    eigenvalue = (A @ b) @ b
    return eigenvalue, b

# 3. PCA from scratch
def pca_from_scratch(X, n_components):
    X_centered = X - X.mean(axis=0)
    cov = X_centered.T @ X_centered / (len(X) - 1)
    eigenvalues, eigenvectors = np.linalg.eigh(cov)
    # Sort descending
    idx = eigenvalues.argsort()[::-1]
    components = eigenvectors[:, idx[:n_components]]
    return X_centered @ components

# Verify SVD identity
A = np.random.randn(4, 3)
U, s, Vt = np.linalg.svd(A, full_matrices=False)
assert np.allclose(A, U @ np.diag(s) @ Vt)
print("SVD decomposition verified ✅")
```

---

### Calculus & Optimization

**Core Concepts:**
```
Derivatives: rules (product, quotient, chain)
Partial derivatives
Gradient: ∇f and its geometric meaning
Directional derivative
Jacobian matrix
Hessian matrix
Taylor expansion (first and second order)
Gradient descent: w ← w - η∇L
Stochastic gradient descent (SGD)
Convex functions: definition and properties
Lagrange multipliers: constrained optimization
KKT conditions
Automatic differentiation: forward and reverse mode
```

**Best Resources:**
- 🎥 [3Blue1Brown Essence of Calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) — MUST WATCH
- 📗 *Calculus* — James Stewart
- 📘 *Convex Optimization* — Boyd & Vandenberghe (free PDF)
- 🎥 [MIT 18.01](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/) + [MIT 18.02](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/)

**Key Implementations:**
```python
import numpy as np

def gradient_descent(f, grad_f, x0, lr=0.01, n_steps=1000):
    x = x0.copy()
    history = [x.copy()]
    for _ in range(n_steps):
        x = x - lr * grad_f(x)
        history.append(x.copy())
    return x, history

def numerical_gradient(f, x, h=1e-5):
    """Useful for gradient checking."""
    grad = np.zeros_like(x)
    for i in range(len(x.flat)):
        x_plus, x_minus = x.copy(), x.copy()
        x_plus.flat[i] += h
        x_minus.flat[i] -= h
        grad.flat[i] = (f(x_plus) - f(x_minus)) / (2 * h)
    return grad
```

---

### Probability & Statistics

**Core Concepts:**
```
Probability axioms, conditional probability
Bayes' theorem: P(A|B) = P(B|A)P(A)/P(B)
Random variables: discrete and continuous
PMF, PDF, CDF
Expected value, variance, covariance
Common distributions:
  Bernoulli, Binomial, Poisson (discrete)
  Uniform, Normal/Gaussian, Exponential (continuous)
  Beta, Dirichlet, Gamma (ML-important)
  Multivariate Gaussian
Law of Large Numbers, Central Limit Theorem
Maximum Likelihood Estimation (MLE)
Maximum A Posteriori (MAP)
Bayesian inference: prior, likelihood, posterior
Markov chains, Monte Carlo methods
Hypothesis testing, confidence intervals
```

**Best Resources:**
- 📗 *Probability and Statistics* — DeGroot & Schervish
- 📘 *Think Bayes* — Allen Downey (free online, very practical)
- 🎥 [StatQuest with Josh Starmer](https://www.youtube.com/@statquest) — Best stats YouTube channel
- 🎥 [Harvard Stats 110](https://projects.iq.harvard.edu/stat110/home) — Prof. Blitzstein

---

### Information Theory

**Core Concepts:**
```
Entropy:            H(X) = -Σ p(x) log p(x)
Joint entropy:      H(X, Y)
Conditional entropy: H(X|Y)
Mutual information: I(X; Y) = H(X) - H(X|Y)
KL divergence:      D_KL(P||Q) = Σ p(x) log(p(x)/q(x))
Cross-entropy:      H(P, Q) = -Σ p(x) log q(x)
Jensen-Shannon divergence
```

**Why It Matters:**
- Cross-entropy loss = negative log-likelihood
- KL divergence appears in VAE loss, RLHF, distillation
- Mutual information used in representation learning

**Resources:**
- 📗 *Elements of Information Theory* — Cover & Thomas
- 🌐 [Visual Information Theory](https://colah.github.io/posts/2015-09-Visual-Information/) — Chris Olah

---

### Matrix Calculus (Critical for Deep Learning)

```
Scalar by vector: ∂y/∂x → gradient
Vector by vector: ∂y/∂x → Jacobian
Scalar by matrix: ∂y/∂X
Chain rule for matrices (backpropagation)
```

**Resources:**
- 📄 [Matrix Cookbook](https://www.math.uwaterloo.ca/~hwolkowi/matrixcookbook.pdf) — Bookmark this
- 📄 [Matrix Calculus for Deep Learning](https://explained.ai/matrix-calculus/) — Parr & Howard

---

### 🏗️ Phase 1 Projects

#### Project 1.1 — Gradient Descent Visualizer 🟢
Interactive visualization of gradient descent on 2D loss landscapes with multiple optimizers
**Time:** 8–12 hours | **Extensions:** Add SGD, Momentum, Adam

#### Project 1.2 — PCA from Scratch 🟡
Implement PCA using only NumPy, apply to image compression and visualization
**Time:** 6–10 hours

#### Project 1.3 — Bayesian Inference Simulator 🟢
Interactive Bayesian updating with different priors and coin flip experiments
**Time:** 4–6 hours

#### Project 1.4 — Linear Regression from First Principles 🟡
Derive and implement via MLE, gradient descent, and closed form — compare all three
**Time:** 6–8 hours | **Extensions:** L1/L2 regularization

#### Project 1.5 — Math Review Notebook 🟢
Jupyter notebook proving all key ML formulas numerically (ongoing throughout Phase 1)
**Time:** Ongoing

---

### ✅ Phase 1 Checklist

```
Linear Algebra
□ Can multiply matrices by hand and in NumPy
□ Understand eigendecomposition geometrically
□ Can derive PCA from SVD
□ Know when matrices are invertible and why
□ Can compute gradients using matrix calculus

Calculus
□ Can compute partial derivatives of any expression
□ Applied chain rule to compute neural network gradients by hand
□ Implemented gradient descent for a real problem
□ Understand what a convex function is and why it matters for ML

Probability & Statistics
□ Can apply Bayes' theorem to real problems
□ Know common distributions and when to use them
□ Implemented MLE for at least 2 distributions
□ Understand CLT intuitively

Information Theory
□ Can compute entropy and cross-entropy by hand
□ Understand KL divergence and why it's asymmetric
□ Know why cross-entropy is used as a classification loss
```

---

# Phase 2 — Scientific Python Ecosystem

> **"NumPy is to AI what arithmetic is to mathematics — foundational and inescapable."**

---

### 📊 Phase Overview

| Item | Detail |
|---|---|
| **Estimated Time** | 2–4 weeks |
| **Difficulty** | 🟢–🟡 |
| **Prerequisite** | Phases 0–1 |
| **Outcome** | Professional scientific computing toolkit |

---

### NumPy — The Foundation

```python
import numpy as np

# Array creation
arr = np.array([1, 2, 3], dtype=np.float32)
matrix = np.zeros((3, 4))
identity = np.eye(4)
random = np.random.randn(100, 50)

# Indexing — MASTER THIS COMPLETELY
arr[0]            # scalar
arr[1:3]          # slice
arr[[0, 2]]       # fancy indexing
arr[arr > 0]      # boolean indexing
matrix[:, 2]      # entire column
matrix[1, :]      # entire row

# Broadcasting — the most misunderstood feature
# Rule: dimensions are compatible if equal OR one of them is 1
a = np.ones((3, 1))   # shape (3, 1)
b = np.ones((1, 4))   # shape (1, 4)
c = a + b             # shape (3, 4) — broadcast both dims ✅

# Vectorized ops — NEVER use Python loops over arrays
result = A @ B                          # matrix multiply
result = np.einsum('ij,jk->ik', A, B)  # einsum (crucial for DL)
result = np.einsum('bik,bjk->bij', Q, K)  # attention scores

# Axis operations
arr.sum(axis=0)       # sum over first axis
arr.mean(axis=-1)     # mean over last axis
arr.max(axis=1, keepdims=True)  # keepdims for broadcasting

# Reshaping
arr.reshape(2, -1)    # -1 = infer this dim
arr.flatten()         # 1D copy
arr.squeeze()         # remove size-1 dims
np.expand_dims(arr, 0)  # add dim at axis 0

# Numerical stability (important!)
# BAD:
np.log(np.exp(arr))                    # can overflow for large arr
# GOOD:
from scipy.special import logsumexp
logsumexp(arr)                          # numerically stable

# Implement ML operations in NumPy:
def softmax(x):
    x = x - x.max(axis=-1, keepdims=True)  # stability trick
    exp_x = np.exp(x)
    return exp_x / exp_x.sum(axis=-1, keepdims=True)

def cross_entropy(logits, targets):
    probs = softmax(logits)
    n = targets.shape[0]
    return -np.log(probs[np.arange(n), targets] + 1e-10).mean()
```

**Resources:**
- 📗 [NumPy Official Documentation](https://numpy.org/doc/)
- 📘 [From Python to NumPy](https://www.labri.fr/perso/nrougier/from-python-to-numpy/) — Nicolas Rougier (free)

---

### Pandas — Data Manipulation

```python
import pandas as pd

# Reading data
df = pd.read_csv('data.csv')
df = pd.read_parquet('data.parquet')
df = pd.read_json('data.json')

# Exploration
df.head(10)
df.info()
df.describe()
df.dtypes
df.isnull().sum()

# Selection
df['column']              # Series
df[['col1', 'col2']]      # DataFrame
df.loc[0:5, 'col']        # label-based
df.iloc[0:5, 0:3]         # position-based
df.query("age > 25 and city == 'Mumbai'")

# Data cleaning
df.dropna(subset=['important_col'])
df.fillna(df.median(numeric_only=True))
df.drop_duplicates(subset=['id'])
df['col'] = df['col'].astype(float)

# GroupBy (essential for EDA)
df.groupby('category')['value'].agg(['mean', 'std', 'count'])
df.groupby(['a', 'b']).agg({'c': 'sum', 'd': 'nunique'})

# Merging
pd.merge(df1, df2, on='key', how='left')
pd.concat([df1, df2], axis=0, ignore_index=True)

# Apply
df['new_col'] = df['col'].apply(lambda x: x**2)

# Vectorized string ops
df['text'].str.lower().str.strip()
df['text'].str.contains('pattern', na=False)
df['text'].str.extract(r'(\d{4})')

# Time series
df['date'] = pd.to_datetime(df['date'])
df.set_index('date').resample('M').mean()
```

**Resources:**
- 📘 *Python for Data Analysis* — Wes McKinney (Pandas creator)

---

### Matplotlib & Seaborn

```python
import matplotlib.pyplot as plt
import seaborn as sns

# Publication-quality figures
plt.rcParams.update({'figure.dpi': 150, 'figure.figsize': (10, 6)})
sns.set_style("whitegrid")
sns.set_palette("husl")

fig, axes = plt.subplots(2, 3, figsize=(15, 10))

# Line plot (training curves)
axes[0, 0].plot(train_losses, label='train', color='steelblue')
axes[0, 0].plot(val_losses, label='val', color='coral', linestyle='--')
axes[0, 0].set_xlabel('Epoch')
axes[0, 0].set_ylabel('Loss')
axes[0, 0].legend()
axes[0, 0].set_title('Training Curves')

# Distribution plot
axes[0, 1].hist(predictions, bins=50, edgecolor='black', alpha=0.7)

# Heatmap (confusion matrix / correlation)
sns.heatmap(corr_matrix, annot=True, fmt='.2f', cmap='coolwarm',
            center=0, ax=axes[0, 2])

# Scatter with groups
axes[1, 0].scatter(x, y, c=labels, cmap='tab10', alpha=0.6)

# Image display
axes[1, 1].imshow(image, cmap='gray')
axes[1, 1].axis('off')

plt.tight_layout()
plt.savefig('results.pdf', bbox_inches='tight')  # PDF for papers
plt.savefig('results.png', dpi=300, bbox_inches='tight')
plt.show()
```

---

### Plotly — Interactive Visualization

```python
import plotly.express as px
import plotly.graph_objects as go

# Training curves (interactive — great for notebooks)
fig = px.line(df_metrics, x='epoch', y=['train_loss', 'val_loss'],
              title='Training Progress')
fig.show()

# 3D embedding visualization (UMAP/t-SNE results)
fig = px.scatter_3d(df_embed, x='x', y='y', z='z',
                    color='label', hover_data=['text'])
fig.show()

# Export for reports
fig.write_html('interactive_results.html')
fig.write_image('static_results.png')  # pip install kaleido
```

---

### Polars — Fast DataFrames

```python
import polars as pl

# Polars: 10-50x faster than Pandas on large datasets
df = pl.read_csv('large_file.csv')
df = pl.read_parquet('data.parquet')

# Lazy evaluation — build query, execute once
result = (
    pl.scan_csv('huge_file.csv')  # doesn't read file yet
    .filter(pl.col('age') > 25)
    .group_by('category')
    .agg(pl.col('value').mean().alias('avg_value'))
    .sort('avg_value', descending=True)
    .limit(10)
    .collect()  # execute the entire query
)

# Expressions are composable and readable
df.with_columns([
    (pl.col('a') + pl.col('b')).alias('sum_ab'),
    pl.col('name').str.to_uppercase().alias('name_upper'),
    pl.col('date').str.to_date().alias('parsed_date'),
])
```

---

### 🏗️ Phase 2 Projects

#### Project 2.1 — Full EDA Dashboard 🟢
Complete exploratory analysis on a Kaggle dataset with 20+ visualizations, documented insights
**Time:** 8–12 hours

#### Project 2.2 — NumPy Neural Network Ops 🟡
Implement all DL primitives (linear, relu, softmax, cross-entropy, backprop) in NumPy with einsum
**Time:** 10–15 hours

#### Project 2.3 — Data Pipeline Builder 🟡
ETL pipeline using Pandas/Polars: raw data → cleaned → analysed, with quality metrics report
**Time:** 8–12 hours

---

### ✅ Phase 2 Checklist

```
□ Understand NumPy broadcasting rules completely
□ Can reshape tensors for any operation
□ Know when to use einsum vs matmul vs dot
□ Can clean and analyse a dataset end-to-end with Pandas
□ Can create publication-quality plots in Matplotlib
□ Can build interactive visualizations with Plotly
□ Understand Polars lazy evaluation
□ Can profile NumPy code and remove bottlenecks
```
---

# Phase 3 — Classical Machine Learning

> **"Understand classical ML deeply. It will make you a better deep learning researcher."**

---

### 📊 Phase Overview

| Item | Detail |
|---|---|
| **Estimated Time** | 6–10 weeks |
| **Difficulty** | 🟡 Intermediate |
| **Prerequisite** | Phases 0–2 |
| **Outcome** | ML Engineer ready for real-world problems |
| **Hardware** | Mac CPU is sufficient ✅ |

---

### The ML Framework

```
Data → Features → Model → Predictions → Evaluation → Iteration

Key questions before any ML project:
1. What is your loss function? (what are you minimizing?)
2. What is your model class? (linear, tree, neural?)
3. How are you preventing overfitting? (regularization, early stopping)
4. How are you evaluating generalization? (cross-validation, test set)
5. What is your baseline? (always start with the simplest model)

Bias-Variance Tradeoff:
Total Error = Bias² + Variance + Irreducible Noise

High Bias (Underfitting):    Too simple — fails on train AND test
High Variance (Overfitting): Memorizes train — fails on test
Sweet spot:                  Right model complexity + regularization
```

---

### Linear Models

```python
import numpy as np
from sklearn.linear_model import (
    LinearRegression, Ridge, Lasso, ElasticNet,
    LogisticRegression, SGDClassifier
)

# Linear Regression
# Normal equation: θ = (XᵀX)⁻¹Xᵀy
# Gradient descent: θ ← θ - α∇L(θ)
# Loss: MSE = (1/n) Σ(ŷ - y)²
# Ridge (L2): MSE + λ||θ||²
# Lasso (L1): MSE + λ|θ|  ← feature selection

model = Ridge(alpha=1.0)
model.fit(X_train, y_train)
preds = model.predict(X_test)

# Logistic Regression
# σ(z) = 1/(1+e^(-z))
# Loss: Binary Cross-Entropy = -[y log(ŷ) + (1-y) log(1-ŷ)]
model = LogisticRegression(C=1.0, max_iter=1000)
```

---

### Tree-Based Methods

```python
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import (
    RandomForestClassifier, RandomForestRegressor,
    GradientBoostingClassifier, AdaBoostClassifier
)
import xgboost as xgb
import lightgbm as lgb
import catboost as cb

# Decision Trees
# Splitting criteria: Gini impurity or Entropy (classification), MSE (regression)
tree = DecisionTreeClassifier(max_depth=5, min_samples_leaf=10)

# Random Forest: ensemble of decorrelated trees
# Two randomness sources: 1) bootstrap samples, 2) random feature subsets
rf = RandomForestClassifier(
    n_estimators=300,      # more = better, diminishing returns
    max_features='sqrt',   # features per split (sqrt for classification)
    max_depth=None,        # let trees grow deep
    n_jobs=-1,             # use all CPU cores (-1 = all)
    random_state=42
)

# Gradient Boosting: sequential ensemble correcting previous errors
# Modern (much faster) implementations:
lgb_model = lgb.LGBMClassifier(
    n_estimators=500,
    learning_rate=0.05,
    num_leaves=31,         # controls complexity (31 = default)
    subsample=0.8,         # stochastic boosting
    colsample_bytree=0.8,
    n_jobs=-1,
    random_state=42
)

xgb_model = xgb.XGBClassifier(
    n_estimators=500,
    learning_rate=0.05,
    max_depth=6,
    subsample=0.8,
    colsample_bytree=0.8,
    tree_method='hist',    # histogram-based (fast on Mac CPU)
    n_jobs=-1,
    random_state=42
)

cb_model = cb.CatBoostClassifier(
    iterations=500,
    learning_rate=0.05,
    depth=6,
    verbose=100            # CatBoost handles categoricals natively
)
```

---

### Clustering

```python
from sklearn.cluster import KMeans, DBSCAN, AgglomerativeClustering
from sklearn.mixture import GaussianMixture
from scipy.cluster.hierarchy import dendrogram, linkage
from sklearn.metrics import silhouette_score

# K-Means: minimize within-cluster sum of squares
kmeans = KMeans(n_clusters=5, n_init='auto', random_state=42)
labels = kmeans.fit_predict(X)

# Choose k: Elbow method
inertias = [KMeans(n_clusters=k, n_init='auto').fit(X).inertia_ for k in range(2, 15)]
# Silhouette score
score = silhouette_score(X, labels)

# DBSCAN: density-based, finds arbitrary shapes, handles noise
db = DBSCAN(eps=0.5, min_samples=5)
labels = db.fit_predict(X)  # -1 = noise points

# Gaussian Mixture Models: soft probabilistic cluster assignment
gmm = GaussianMixture(n_components=5, covariance_type='full')
probs = gmm.fit_predict(X)   # hard assignment
probs = gmm.predict_proba(X) # soft probabilities
```

---

### Feature Engineering

**The Most Underrated Skill in ML:**

```python
from sklearn.preprocessing import (
    StandardScaler, MinMaxScaler, RobustScaler,
    PowerTransformer, QuantileTransformer,
    LabelEncoder, OrdinalEncoder, OneHotEncoder
)
from sklearn.impute import SimpleImputer, KNNImputer
from sklearn.feature_selection import (
    SelectKBest, mutual_info_classif, RFE, RFECV
)
from sklearn.pipeline import Pipeline
import pandas as pd

# Numerical transformations
scaler = StandardScaler()  # z-score: (x - μ) / σ
scaler = RobustScaler()    # robust to outliers: (x - median) / IQR
power = PowerTransformer(method='yeo-johnson')  # make distribution normal

# Categorical encoding
ohe = OneHotEncoder(sparse_output=False, handle_unknown='ignore')
# For high-cardinality: pip install category_encoders
from category_encoders import TargetEncoder, MEstimateEncoder
te = TargetEncoder(smoothing=10)

# Missing values
imp = SimpleImputer(strategy='median')       # for numerics
imp = KNNImputer(n_neighbors=5)             # smarter imputation
imp = SimpleImputer(strategy='most_frequent')  # for categoricals

# Feature interactions
from sklearn.preprocessing import PolynomialFeatures
poly = PolynomialFeatures(degree=2, include_bias=False, interaction_only=True)

# CRITICAL: always use a Pipeline to prevent data leakage
pipe = Pipeline([
    ('imputer', SimpleImputer(strategy='median')),
    ('scaler', StandardScaler()),
    ('model', lgb.LGBMClassifier())
])
pipe.fit(X_train, y_train)  # all transforms fit on train only ✅
pipe.predict(X_test)         # transforms applied to test ✅
```

---

### Model Evaluation

```python
from sklearn.model_selection import (
    StratifiedKFold, KFold, cross_val_score,
    GridSearchCV, RandomizedSearchCV
)
from sklearn.metrics import (
    accuracy_score, precision_score, recall_score, f1_score,
    roc_auc_score, average_precision_score,
    confusion_matrix, classification_report,
    roc_curve, precision_recall_curve,
    mean_squared_error, mean_absolute_error, r2_score
)
import optuna

# Cross-validation (ALWAYS use this, never just train/test split)
cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
scores = cross_val_score(model, X, y, cv=cv, scoring='roc_auc', n_jobs=-1)
print(f"AUC: {scores.mean():.4f} ± {scores.std():.4f}")

# Hyperparameter tuning with Optuna (Bayesian, much better than GridSearch)
def objective(trial):
    params = {
        'num_leaves': trial.suggest_int('num_leaves', 20, 100),
        'learning_rate': trial.suggest_float('learning_rate', 1e-4, 0.3, log=True),
        'n_estimators': trial.suggest_int('n_estimators', 100, 1000),
        'subsample': trial.suggest_float('subsample', 0.5, 1.0),
    }
    model = lgb.LGBMClassifier(**params, n_jobs=-1)
    return cross_val_score(model, X, y, cv=cv, scoring='roc_auc').mean()

study = optuna.create_study(direction='maximize')
study.optimize(objective, n_trials=100, n_jobs=4)
print(f"Best AUC: {study.best_value:.4f}")
print(f"Best params: {study.best_params}")

# Evaluation concepts
print(classification_report(y_test, y_pred))
cm = confusion_matrix(y_test, y_pred)
# Precision = TP / (TP + FP) — "of my positives, how many are correct?"
# Recall    = TP / (TP + FN) — "of all positives, how many did I find?"
# F1 = 2 * (P * R) / (P + R)   — harmonic mean
# AUC-ROC: ranking quality across all thresholds
# PR-AUC: better for imbalanced datasets
```

---

### Explainable AI

```python
import shap

# SHAP — gold standard for ML interpretability
explainer = shap.TreeExplainer(lgb_model)
shap_values = explainer.shap_values(X_test)

# Global feature importance
shap.summary_plot(shap_values, X_test, feature_names=feature_names)
shap.bar_plot(shap_values.abs().mean(0))

# Local explanation (one prediction)
shap.waterfall_plot(explainer(X_test)[0])
shap.force_plot(explainer.expected_value, shap_values[0], X_test.iloc[0])

# Partial Dependence Plots
from sklearn.inspection import PartialDependenceDisplay
PartialDependenceDisplay.from_estimator(model, X_train, features=[0, 1, (0, 1)])
```

---

### 🏗️ Phase 3 Projects

#### Project 3.1 — Titanic Survival Prediction 🟢
Full ML pipeline: EDA → FE → Pipeline → Ensemble → Kaggle submission
**Time:** 12–20 hours | **Target:** Top 10% on Kaggle

#### Project 3.2 — House Price Regression 🟢
Feature engineering-heavy regression on Ames Housing dataset
**Time:** 12–20 hours | **Target:** RMSLE < 0.12

#### Project 3.3 — ML Library from Scratch 🔴
Implement LinearRegression, LogisticRegression, DecisionTree, RandomForest, KMeans in NumPy with sklearn-compatible API
**Time:** 30–50 hours

#### Project 3.4 — Credit Card Fraud Detection 🟡
Imbalanced classification. SMOTE, class weights, optimize PR-AUC
**Time:** 15–25 hours

#### Project 3.5 — Churn Prediction + Business Dashboard 🟡
Predict churn + SHAP explanations + Streamlit dashboard for business stakeholders
**Time:** 20–30 hours

#### Project 3.6 — Active Kaggle Competition 🔴
Enter a running tabular competition and target top 20%
**Time:** 40–80 hours

---

### ✅ Phase 3 Checklist
```
□ Can explain bias-variance tradeoff with examples
□ Know when to use linear models vs trees vs neural nets
□ Understand gradient boosting intuitively
□ Implemented 5+ algorithms from scratch with NumPy
□ Built end-to-end sklearn Pipelines (no data leakage)
□ Used Optuna for hyperparameter tuning
□ Have used SHAP for model explanations
□ Submitted to at least 1 Kaggle competition
```

---

# Phase 4 — Deep Learning

> **"Deep learning is function composition, calculus, and computation. Not magic."**

---

### 📊 Phase Overview

| Item | Detail |
|---|---|
| **Estimated Time** | 8–12 weeks |
| **Difficulty** | 🔴 Advanced |
| **Prerequisite** | Phases 0–3 |
| **Outcome** | Build neural networks for any task |
| **Hardware** | Mac MPS handles this phase well ✅ |

---

### Neural Networks from First Principles

```python
import numpy as np

# A single neuron: y = activation(w · x + b)

# Activation functions
def relu(x):    return np.maximum(0, x)
def sigmoid(x): return 1 / (1 + np.exp(-x))
def tanh(x):    return np.tanh(x)
def gelu(x):
    from scipy.special import erf
    return x * 0.5 * (1 + erf(x / np.sqrt(2)))

# Backpropagation through linear layer:
# Forward:  Z = XW + b,  A = relu(Z)
# Backward: dL/dW = Xᵀ dL/dZ
#           dL/dX = dL/dZ Wᵀ
#           dL/db = sum(dL/dZ, axis=0)

class NeuralNetwork:
    def __init__(self, layer_sizes):
        self.params = {}
        self.grads = {}
        for i in range(1, len(layer_sizes)):
            n_in, n_out = layer_sizes[i-1], layer_sizes[i]
            # He initialization for ReLU
            self.params[f'W{i}'] = np.random.randn(n_in, n_out) * np.sqrt(2/n_in)
            self.params[f'b{i}'] = np.zeros(n_out)

    def forward(self, X):
        self.cache = {'A0': X}
        A = X
        n_layers = len(self.params) // 2
        for i in range(1, n_layers + 1):
            Z = A @ self.params[f'W{i}'] + self.params[f'b{i}']
            self.cache[f'Z{i}'] = Z
            A = relu(Z) if i < n_layers else Z  # no activation on final layer
            self.cache[f'A{i}'] = A
        return A

    def backward(self, y_true):
        n = y_true.shape[0]
        n_layers = len(self.params) // 2
        A_last = self.cache[f'A{n_layers}']
        dA = 2 * (A_last - y_true) / n   # MSE gradient

        for i in range(n_layers, 0, -1):
            A_prev = self.cache[f'A{i-1}']
            Z = self.cache[f'Z{i}']
            W = self.params[f'W{i}']
            dZ = dA * (Z > 0) if i < n_layers else dA   # ReLU grad
            self.grads[f'dW{i}'] = A_prev.T @ dZ
            self.grads[f'db{i}'] = dZ.sum(axis=0)
            dA = dZ @ W.T

    def update(self, lr=0.01):
        for key in self.params:
            self.params[key] -= lr * self.grads[f'd{key}']
```

---

### PyTorch on Mac (MPS)

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
from torch.utils.data import Dataset, DataLoader

# ===== Mac Device Setup =====
def get_device():
    if torch.cuda.is_available():
        return torch.device('cuda')
    elif torch.backends.mps.is_available():
        return torch.device('mps')
    return torch.device('cpu')

device = get_device()
print(f"Training on: {device}")

# ===== MPS-aware tensor creation =====
x = torch.randn(3, 4, device=device, requires_grad=True)
y = (x ** 2).sum()
y.backward()
print(x.grad)

# ===== Module API =====
class MLP(nn.Module):
    def __init__(self, n_in, hidden, n_out, dropout=0.1):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(n_in, hidden),
            nn.GELU(),
            nn.Dropout(dropout),
            nn.Linear(hidden, hidden),
            nn.GELU(),
            nn.Dropout(dropout),
            nn.Linear(hidden, n_out)
        )

    def forward(self, x):
        return self.net(x)

# ===== Custom Dataset =====
class MyDataset(Dataset):
    def __init__(self, X, y):
        self.X = torch.FloatTensor(X)
        self.y = torch.LongTensor(y)

    def __len__(self):
        return len(self.X)

    def __getitem__(self, idx):
        return self.X[idx], self.y[idx]

# ===== Training Loop (canonical pattern) =====
model = MLP(784, 512, 10).to(device)
optimizer = torch.optim.AdamW(model.parameters(), lr=3e-4, weight_decay=0.01)
scheduler = torch.optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=100)
loss_fn = nn.CrossEntropyLoss(label_smoothing=0.1)

train_loader = DataLoader(MyDataset(X_train, y_train), batch_size=64,
                          shuffle=True, num_workers=0)  # num_workers=0 on Mac MPS

for epoch in range(100):
    model.train()
    train_loss = 0
    for X_batch, y_batch in train_loader:
        X_batch = X_batch.to(device)
        y_batch = y_batch.to(device)

        optimizer.zero_grad()
        logits = model(X_batch)
        loss = loss_fn(logits, y_batch)
        loss.backward()

        # Gradient clipping (critical for stability)
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)

        optimizer.step()
        train_loss += loss.item()

    scheduler.step()

    # Validation
    model.eval()
    with torch.no_grad():
        val_preds = model(X_val.to(device))
        val_loss = loss_fn(val_preds, y_val.to(device)).item()
        val_acc = (val_preds.argmax(1) == y_val.to(device)).float().mean().item()

    if epoch % 10 == 0:
        print(f"Epoch {epoch:3d} | Train: {train_loss/len(train_loader):.4f} "
              f"| Val: {val_loss:.4f} | Acc: {val_acc:.4f}")

# Save/load
torch.save(model.state_dict(), 'model.pt')
model.load_state_dict(torch.load('model.pt', map_location=device))
```

> **Mac MPS Note:** Use `num_workers=0` in DataLoader when using MPS — multiprocessing can cause issues. Also use `float32` (not `float64`) for MPS tensors.

---

### Core Architecture Blocks

#### CNNs

```python
class ConvBlock(nn.Module):
    def __init__(self, in_ch, out_ch, kernel=3, stride=1):
        super().__init__()
        self.net = nn.Sequential(
            nn.Conv2d(in_ch, out_ch, kernel, stride, kernel//2, bias=False),
            nn.BatchNorm2d(out_ch),
            nn.ReLU(inplace=True)
        )

    def forward(self, x): return self.net(x)

class ResBlock(nn.Module):
    def __init__(self, channels, downsample=False):
        super().__init__()
        stride = 2 if downsample else 1
        out_ch = channels * 2 if downsample else channels

        self.conv1 = nn.Conv2d(channels, out_ch, 3, stride, 1, bias=False)
        self.bn1 = nn.BatchNorm2d(out_ch)
        self.conv2 = nn.Conv2d(out_ch, out_ch, 3, 1, 1, bias=False)
        self.bn2 = nn.BatchNorm2d(out_ch)
        self.relu = nn.ReLU(inplace=True)
        self.shortcut = (
            nn.Sequential(nn.Conv2d(channels, out_ch, 1, stride, bias=False),
                          nn.BatchNorm2d(out_ch))
            if downsample else nn.Identity()
        )

    def forward(self, x):
        identity = self.shortcut(x)
        out = self.relu(self.bn1(self.conv1(x)))
        out = self.bn2(self.conv2(out))
        return self.relu(out + identity)   # key: residual connection
```

#### Attention Mechanism

```python
import math

def scaled_dot_product_attention(Q, K, V, mask=None):
    """
    Q, K, V: (batch, heads, seq, d_k)
    """
    d_k = Q.shape[-1]
    scores = torch.matmul(Q, K.transpose(-2, -1)) / math.sqrt(d_k)
    if mask is not None:
        scores = scores.masked_fill(mask == 0, float('-inf'))
    weights = F.softmax(scores, dim=-1)
    return torch.matmul(weights, V), weights

class MultiHeadAttention(nn.Module):
    def __init__(self, d_model, n_heads):
        super().__init__()
        assert d_model % n_heads == 0
        self.d_k = d_model // n_heads
        self.n_heads = n_heads
        self.Wq = nn.Linear(d_model, d_model)
        self.Wk = nn.Linear(d_model, d_model)
        self.Wv = nn.Linear(d_model, d_model)
        self.Wo = nn.Linear(d_model, d_model)

    def forward(self, q, k, v, mask=None):
        B, S, D = q.shape
        H, dk = self.n_heads, self.d_k

        Q = self.Wq(q).view(B, S, H, dk).transpose(1, 2)
        K = self.Wk(k).view(B, S, H, dk).transpose(1, 2)
        V = self.Wv(v).view(B, S, H, dk).transpose(1, 2)

        out, _ = scaled_dot_product_attention(Q, K, V, mask)
        out = out.transpose(1, 2).contiguous().view(B, S, D)
        return self.Wo(out)
```

---

### Training Techniques

#### Optimizers

```python
# SGD with Nesterov Momentum
optimizer = torch.optim.SGD(model.parameters(), lr=0.1, momentum=0.9,
                            weight_decay=1e-4, nesterov=True)

# AdamW (preferred for transformers)
optimizer = torch.optim.AdamW(model.parameters(), lr=3e-4,
                              betas=(0.9, 0.999), weight_decay=0.1)

# Learning rate scheduling
# Cosine with warmup (transformer standard)
def get_cosine_schedule_with_warmup(optimizer, warmup_steps, total_steps):
    def lr_lambda(step):
        if step < warmup_steps:
            return step / warmup_steps
        progress = (step - warmup_steps) / (total_steps - warmup_steps)
        return 0.5 * (1 + math.cos(math.pi * progress))
    return torch.optim.lr_scheduler.LambdaLR(optimizer, lr_lambda)
```

#### Mixed Precision on Mac

```python
# Mac MPS supports autocast for bfloat16
# Note: MPS uses torch.float16; bfloat16 support is improving in recent PyTorch versions

with torch.autocast(device_type='mps', dtype=torch.float16):
    output = model(input)
    loss = criterion(output, target)

loss.backward()
optimizer.step()

# For CPU/MPS combined:
device_type = 'cuda' if torch.cuda.is_available() else 'cpu'  # autocast doesn't support MPS in all versions
# Check your PyTorch version: newer versions have better MPS autocast support
```

#### Experiment Tracking (W&B — works perfectly on Mac)

```python
import wandb

# Login once: wandb login
wandb.init(
    project="my-dl-project",
    name=f"run-{timestamp}",
    config={
        "model": "resnet18",
        "lr": 3e-4,
        "batch_size": 64,
        "epochs": 100,
        "device": str(device),
    }
)

for epoch in range(n_epochs):
    # ... training ...
    wandb.log({
        "epoch": epoch,
        "train_loss": train_loss,
        "val_loss": val_loss,
        "val_acc": val_acc,
        "lr": scheduler.get_last_lr()[0],
    })

wandb.finish()
```

---

### Key Papers (Phase 4)

| Paper | Year | Why Read |
|---|---|---|
| [Deep Learning](https://www.nature.com/articles/nature14539) | 2015 | LeCun, Bengio, Hinton — field overview |
| [Dropout](https://jmlr.org/papers/v15/srivastava14a.html) | 2014 | Essential regularization |
| [Batch Normalization](https://arxiv.org/abs/1502.03167) | 2015 | Critical training trick |
| [ResNet](https://arxiv.org/abs/1512.03385) | 2015 | Most cited CV paper |
| [Adam](https://arxiv.org/abs/1412.6980) | 2014 | Default optimizer |

---

### 🏗️ Phase 4 Projects

#### Project 4.1 — Neural Net from Scratch (NumPy) 🔴
Dense layers, Conv2D, BatchNorm, Adam, backprop — all in NumPy. Match sklearn on MNIST.
**Time:** 40–60 hours | **Hardware:** Mac CPU ✅

#### Project 4.2 — ResNet-18 on CIFAR-10 🔴
Build ResNet-18 in PyTorch from scratch, train on Mac MPS
**Time:** 20–30 hours | **Target:** >93% accuracy | **Hardware:** Mac MPS ✅

#### Project 4.3 — Character-Level Language Model 🔴
Train a character-level LSTM/Transformer on Shakespeare. Reference: makemore.
**Time:** 15–25 hours | **Hardware:** Mac MPS ✅

#### Project 4.4 — W&B Experiment Tracking 🟡
Set up proper experiment tracking for all Phase 4 projects
**Time:** 5–8 hours

---

### ✅ Phase 4 Checklist
```
□ Derived backpropagation by hand for a 3-layer network
□ Implemented backprop from scratch in NumPy
□ Trained ResNet on CIFAR-10 from scratch with MPS
□ Used W&B to track experiments
□ Understand vanishing/exploding gradients and fixes
□ Understand BatchNorm vs LayerNorm vs RMSNorm
□ Written a custom loss function in PyTorch
□ Set up proper learning rate warmup + cosine decay
```

---

# Phase 5 — Computer Vision

> **"Vision is the sense AI mastered first, and it taught us the most."**

---

### 📊 Phase Overview

| Item | Detail |
|---|---|
| **Estimated Time** | 6–10 weeks |
| **Difficulty** | 🔴 Advanced |
| **Prerequisite** | Phase 4 |
| **Outcome** | Build SOTA computer vision systems |
| **Hardware** | Mac MPS ✅ for training; cloud for large models |

---

### Image Processing Foundations

```bash
# Install OpenCV on Mac
pip install opencv-python
# If you need GUI features:
pip install opencv-contrib-python
```

```python
import cv2
import torchvision.transforms as T
import torchvision.transforms.v2 as Tv2
from PIL import Image
import numpy as np

# Load image (Mac paths use forward slashes, just like Linux)
img_bgr = cv2.imread('/Users/you/photos/cat.jpg')  # OpenCV: BGR
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)  # → RGB
img_pil = Image.open('/Users/you/photos/cat.jpg')   # PIL: RGB

# Transforms pipeline
transform = Tv2.Compose([
    Tv2.RandomResizedCrop(224),
    Tv2.RandomHorizontalFlip(),
    Tv2.TrivialAugmentWide(),   # automatic augmentation (SOTA)
    Tv2.ToImageTensor(),
    Tv2.ConvertImageDtype(torch.float),
    Tv2.Normalize(mean=[0.485, 0.456, 0.406],
                  std=[0.229, 0.224, 0.225])  # ImageNet stats
])
```

---

### Transfer Learning

```python
import torchvision.models as models
from torchvision.models import ResNet50_Weights, EfficientNet_V2_S_Weights

device = get_device()  # MPS on Mac

# Load pretrained model
model = models.efficientnet_v2_s(weights=EfficientNet_V2_S_Weights.IMAGENET1K_V1)
model = model.to(device)

# Option A: Feature extraction (freeze backbone)
for param in model.features.parameters():
    param.requires_grad = False
model.classifier[1] = nn.Linear(model.classifier[1].in_features, n_classes)

# Option B: Full fine-tuning with layer-wise LR (recommended)
optimizer = torch.optim.AdamW([
    {'params': model.features[:4].parameters(), 'lr': 1e-5},
    {'params': model.features[4:].parameters(), 'lr': 5e-5},
    {'params': model.classifier.parameters(), 'lr': 1e-3},
], weight_decay=0.01)
```

---

### Object Detection

```bash
# Install Ultralytics (YOLO) on Mac
pip install ultralytics
```

```python
from ultralytics import YOLO

# Load model
model = YOLO('yolo11n.pt')  # nano — fast on Mac CPU/MPS

# Inference on image (Mac path style)
results = model('/Users/you/photos/street.jpg')
for r in results:
    print(r.boxes)  # bounding boxes [x1, y1, x2, y2, conf, cls]
    r.show()        # opens in Preview on Mac

# Inference on webcam (Mac webcam works!)
results = model(source=0, stream=True)  # 0 = default Mac camera

# Fine-tuning on custom dataset
model.train(
    data='custom_dataset.yaml',
    epochs=100,
    imgsz=640,
    batch=8,           # smaller batch for Mac
    device='mps',      # Apple Silicon GPU
    workers=0,         # important for Mac MPS
)
```

---

### Vision Transformers

```python
# ViT from scratch
class ViT(nn.Module):
    def __init__(self, img_size=224, patch_size=16, n_classes=1000,
                 embed_dim=768, n_heads=12, n_layers=12, dropout=0.1):
        super().__init__()
        n_patches = (img_size // patch_size) ** 2

        # Patch embedding: flatten patches into tokens
        self.patch_embed = nn.Conv2d(3, embed_dim, patch_size, patch_size)

        # Learnable [CLS] token and positional embedding
        self.cls_token = nn.Parameter(torch.zeros(1, 1, embed_dim))
        self.pos_embed = nn.Parameter(torch.zeros(1, n_patches + 1, embed_dim))
        nn.init.trunc_normal_(self.pos_embed, std=0.02)

        self.dropout = nn.Dropout(dropout)

        encoder_layer = nn.TransformerEncoderLayer(
            d_model=embed_dim, nhead=n_heads,
            dim_feedforward=embed_dim * 4,
            dropout=dropout, batch_first=True, norm_first=True
        )
        self.transformer = nn.TransformerEncoder(encoder_layer, n_layers)
        self.norm = nn.LayerNorm(embed_dim)
        self.head = nn.Linear(embed_dim, n_classes)

    def forward(self, x):
        B = x.shape[0]
        x = self.patch_embed(x)           # (B, embed_dim, H//P, W//P)
        x = x.flatten(2).transpose(1, 2)  # (B, n_patches, embed_dim)

        cls = self.cls_token.expand(B, -1, -1)
        x = torch.cat([cls, x], dim=1)    # (B, n_patches+1, embed_dim)
        x = self.dropout(x + self.pos_embed)

        x = self.transformer(x)
        x = self.norm(x[:, 0])            # use [CLS] token
        return self.head(x)
```

---

### CLIP — Vision-Language

```bash
pip install git+https://github.com/openai/CLIP.git
```

```python
import clip
import torch
from PIL import Image

device = get_device()
model, preprocess = clip.load('ViT-B/32', device=device)

# Zero-shot image classification
image = preprocess(Image.open('photo.jpg')).unsqueeze(0).to(device)
text = clip.tokenize(["a cat", "a dog", "a bird"]).to(device)

with torch.no_grad():
    img_features = model.encode_image(image)
    txt_features = model.encode_text(text)

    logits = (img_features @ txt_features.T * model.logit_scale.exp())
    probs = logits.softmax(dim=-1)

print({label: f"{prob:.1%}" for label, prob in
       zip(["cat", "dog", "bird"], probs[0].tolist())})

# Image embedding for semantic search
img_embed = img_features / img_features.norm(dim=-1, keepdim=True)
```

---

### 🏗️ Phase 5 Projects

#### Project 5.1 — Image Classifier (Custom Dataset) 🟡
Transfer learning with EfficientNet on custom dataset scraped/collected by you
**Time:** 15–25 hours | **Hardware:** Mac MPS ✅

#### Project 5.2 — Real-time YOLO Detection 🟡
YOLO object detection on Mac webcam + video files with custom fine-tuning
**Time:** 20–30 hours | **Hardware:** Mac MPS ✅

#### Project 5.3 — ViT from Scratch 🔴
Implement Vision Transformer, train on CIFAR-10 with MPS
**Time:** 30–40 hours | **Hardware:** Mac MPS ✅

#### Project 5.4 — CLIP Image Search Engine 🔴
Semantic image search over your own photo library using CLIP + FAISS
**Time:** 20–30 hours | **Hardware:** Mac ✅ (runs on CPU/MPS)

---

# Phase 6 — Natural Language Processing

> **"Language is the operating system of human thought."**

---

### 📊 Phase Overview

| Item | Detail |
|---|---|
| **Estimated Time** | 6–10 weeks |
| **Difficulty** | 🔴 Advanced |
| **Prerequisite** | Phase 4–5 |
| **Outcome** | Build NLP systems end-to-end |
| **Hardware** | Mac MPS handles models up to ~1B params ✅ |

---

### Tokenization

```python
# Install tokenizers
# pip install transformers tokenizers sentencepiece tiktoken

from tokenizers import Tokenizer
from tokenizers.models import BPE
from tokenizers.trainers import BpeTrainer
from tokenizers.pre_tokenizers import Whitespace

# Train your own BPE tokenizer
tokenizer = Tokenizer(BPE(unk_token="[UNK]"))
tokenizer.pre_tokenizer = Whitespace()
trainer = BpeTrainer(vocab_size=30000, special_tokens=["[UNK]", "[CLS]", "[SEP]", "[PAD]", "[MASK]"])
tokenizer.train(files=["corpus.txt"], trainer=trainer)
tokenizer.save("my_tokenizer.json")

# HuggingFace pretrained tokenizers
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained('meta-llama/Llama-3.2-1B')
tokens = tokenizer.encode("Hello, world!")
print(tokens)
decoded = tokenizer.decode(tokens)
print(decoded)

# tiktoken (OpenAI's tokenizer — very fast)
import tiktoken
enc = tiktoken.get_encoding("cl100k_base")  # GPT-4 encoding
tokens = enc.encode("Hello, world!")
print(enc.decode(tokens))
```

---

### Full GPT Implementation

```python
import math
import torch
import torch.nn as nn
import torch.nn.functional as F

device = get_device()

class RMSNorm(nn.Module):
    def __init__(self, dim, eps=1e-6):
        super().__init__()
        self.eps = eps
        self.weight = nn.Parameter(torch.ones(dim))

    def forward(self, x):
        rms = x.pow(2).mean(-1, keepdim=True).add(self.eps).sqrt()
        return self.weight * (x / rms)

class SwiGLU(nn.Module):
    def __init__(self, d_model, d_ff=None):
        super().__init__()
        d_ff = d_ff or int(d_model * 8/3 / 64) * 64  # multiple of 64
        self.gate = nn.Linear(d_model, d_ff, bias=False)
        self.up   = nn.Linear(d_model, d_ff, bias=False)
        self.down = nn.Linear(d_ff, d_model, bias=False)

    def forward(self, x):
        return self.down(F.silu(self.gate(x)) * self.up(x))

class CausalSelfAttention(nn.Module):
    def __init__(self, d_model, n_heads, max_seq_len=2048, dropout=0.1):
        super().__init__()
        assert d_model % n_heads == 0
        self.n_heads = n_heads
        self.d_k = d_model // n_heads
        self.qkv = nn.Linear(d_model, 3 * d_model, bias=False)
        self.out = nn.Linear(d_model, d_model, bias=False)
        self.attn_drop = nn.Dropout(dropout)
        # Causal mask (buffered)
        mask = torch.tril(torch.ones(max_seq_len, max_seq_len))
        self.register_buffer('mask', mask.view(1, 1, max_seq_len, max_seq_len))

    def forward(self, x):
        B, T, D = x.shape
        H, dk = self.n_heads, self.d_k

        Q, K, V = self.qkv(x).split(D, dim=2)
        Q = Q.view(B, T, H, dk).transpose(1, 2)
        K = K.view(B, T, H, dk).transpose(1, 2)
        V = V.view(B, T, H, dk).transpose(1, 2)

        scores = Q @ K.transpose(-2, -1) / math.sqrt(dk)
        scores = scores.masked_fill(self.mask[:,:,:T,:T] == 0, float('-inf'))
        attn = self.attn_drop(F.softmax(scores, dim=-1))

        out = (attn @ V).transpose(1, 2).contiguous().view(B, T, D)
        return self.out(out)

class TransformerBlock(nn.Module):
    def __init__(self, d_model, n_heads, dropout=0.1):
        super().__init__()
        self.norm1 = RMSNorm(d_model)
        self.attn  = CausalSelfAttention(d_model, n_heads)
        self.norm2 = RMSNorm(d_model)
        self.ff    = SwiGLU(d_model)
        self.drop  = nn.Dropout(dropout)

    def forward(self, x):
        x = x + self.drop(self.attn(self.norm1(x)))   # pre-norm residual
        x = x + self.drop(self.ff(self.norm2(x)))
        return x

class GPT(nn.Module):
    def __init__(self, vocab_size, max_seq_len, d_model, n_heads, n_layers, dropout=0.1):
        super().__init__()
        self.token_emb = nn.Embedding(vocab_size, d_model)
        self.pos_emb   = nn.Embedding(max_seq_len, d_model)
        self.drop      = nn.Dropout(dropout)
        self.blocks    = nn.ModuleList([
            TransformerBlock(d_model, n_heads, dropout) for _ in range(n_layers)
        ])
        self.norm = RMSNorm(d_model)
        self.head = nn.Linear(d_model, vocab_size, bias=False)
        self.head.weight = self.token_emb.weight  # weight tying

        # Init weights
        self.apply(self._init_weights)

    def _init_weights(self, module):
        if isinstance(module, nn.Linear):
            nn.init.normal_(module.weight, std=0.02)
        elif isinstance(module, nn.Embedding):
            nn.init.normal_(module.weight, std=0.02)

    def forward(self, idx, targets=None):
        B, T = idx.shape
        pos = torch.arange(T, device=idx.device)
        x = self.drop(self.token_emb(idx) + self.pos_emb(pos))

        for block in self.blocks:
            x = block(x)

        x = self.norm(x)
        logits = self.head(x)

        loss = None
        if targets is not None:
            loss = F.cross_entropy(logits.view(-1, logits.size(-1)), targets.view(-1))

        return logits, loss

    @torch.no_grad()
    def generate(self, idx, max_new_tokens, temperature=1.0, top_k=40):
        self.eval()
        for _ in range(max_new_tokens):
            logits, _ = self(idx[:, -2048:])
            logits = logits[:, -1, :] / temperature
            if top_k:
                v, _ = torch.topk(logits, min(top_k, logits.size(-1)))
                logits[logits < v[:, [-1]]] = float('-inf')
            probs = F.softmax(logits, dim=-1)
            next_token = torch.multinomial(probs, 1)
            idx = torch.cat([idx, next_token], dim=1)
        return idx
```

---

### HuggingFace Ecosystem on Mac

```python
from transformers import AutoModelForCausalLM, AutoTokenizer, pipeline

# Load a small model that runs well on Mac
model_name = 'HuggingFaceTB/SmolLM2-1.7B-Instruct'  # fast on Mac MPS
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    torch_dtype=torch.float32,  # use float32 for MPS stability
    device_map='mps'            # load directly to Apple GPU
)

# Pipelines
classifier = pipeline("text-classification", device=device)
ner = pipeline("ner", grouped_entities=True, device=device)
generator = pipeline("text-generation", model=model_name, device=device)

# Fine-tuning with Trainer API
from transformers import Trainer, TrainingArguments, DataCollatorWithPadding

training_args = TrainingArguments(
    output_dir='./results',
    num_train_epochs=3,
    per_device_train_batch_size=8,  # adjust for your Mac RAM
    per_device_eval_batch_size=16,
    warmup_ratio=0.1,
    weight_decay=0.01,
    logging_dir='./logs',
    evaluation_strategy='epoch',
    save_strategy='epoch',
    load_best_model_at_end=True,
    use_mps_device=True,            # Mac-specific flag
    dataloader_num_workers=0,       # important for Mac MPS
)

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=train_dataset,
    eval_dataset=eval_dataset,
    compute_metrics=compute_metrics,
    data_collator=DataCollatorWithPadding(tokenizer),
)
trainer.train()
```

---

### 🏗️ Phase 6 Projects

#### Project 6.1 — GPT from Scratch (Karpathy-style) 🔴
Train character/subword GPT on Shakespeare/Wikipedia on Mac MPS
**Reference:** [nanoGPT](https://github.com/karpathy/nanoGPT) | **Time:** 30–40 hours | **Hardware:** Mac MPS ✅

#### Project 6.2 — Fine-tune BERT for Text Classification 🟡
Fine-tune DistilBERT or RoBERTa-base on a custom multi-class dataset on Mac
**Time:** 15–20 hours | **Hardware:** Mac MPS ✅

#### Project 6.3 — Semantic Search Engine 🟡
Sentence transformer embeddings + FAISS index over a large document collection
**Time:** 20–30 hours | **Hardware:** Mac CPU/MPS ✅

#### Project 6.4 — BPE Tokenizer from Scratch 🔴
Implement Byte-Pair Encoding in Python, verify against tiktoken
**Time:** 10–15 hours | **Hardware:** Mac CPU ✅
---

# Phase 7 — Large Language Models

> **"LLMs are the most transformative technology since the internet."**

---

### 📊 Phase Overview

| Item | Detail |
|---|---|
| **Estimated Time** | 8–12 weeks |
| **Difficulty** | 🟣 Expert |
| **Prerequisite** | Phases 0–6 |
| **Outcome** | Build, fine-tune, and deploy LLMs |
| **Hardware** | Mac for dev; Cloud GPU for training |

---

### Mac LLM Strategy

```
┌────────────────────────────────────────────────────────────────┐
│  On Mac (MPS):                                                │
│  ✅ Run inference on 1B–7B models                             │
│  ✅ Fine-tune 1B–3B models with LoRA                          │
│  ✅ Full pipeline dev and testing                             │
│  ✅ llama.cpp for quantized inference (incredibly fast!)       │
│                                                                │
│  On Cloud GPU (rent when needed):                             │
│  🚀 Fine-tune 7B–70B models with QLoRA                        │
│  🚀 Pretraining experiments                                   │
│  🚀 RLHF / DPO pipelines                                     │
│  🚀 Serving high-throughput inference                         │
└────────────────────────────────────────────────────────────────┘
```

---

### Running LLMs Locally on Mac

```bash
# Option 1: Ollama — easiest way to run LLMs on Mac (highly recommended)
brew install ollama
ollama serve                    # start server
ollama pull llama3.2            # download Llama 3.2 3B
ollama pull mistral             # Mistral 7B
ollama pull qwen2.5:7b          # Qwen2.5 7B
ollama run llama3.2             # chat in terminal

# Use from Python:
import ollama
response = ollama.chat(model='llama3.2', messages=[
    {'role': 'user', 'content': 'Explain transformers in simple terms.'}
])
print(response['message']['content'])

# Option 2: llama.cpp — fastest CPU/Metal inference on Mac
brew install llama.cpp
# Download GGUF model from HuggingFace
llama-cli -m llama-3.2-3b.Q4_K_M.gguf -p "Your prompt here" -n 200

# Option 3: MLX — Apple's ML framework, fastest on Apple Silicon
pip install mlx mlx-lm
mlx_lm.generate --model mlx-community/Llama-3.2-3B-Instruct-4bit \
                --prompt "What is attention?" --max-tokens 200
```

---

### Modern LLM Architecture (Deep Dive)

```python
# Key innovations in modern LLMs:

# 1. RoPE — Rotary Position Embedding (LLaMA, Mistral, Qwen)
class RotaryEmbedding(nn.Module):
    def __init__(self, dim, base=10000):
        super().__init__()
        inv_freq = 1.0 / (base ** (torch.arange(0, dim, 2).float() / dim))
        self.register_buffer('inv_freq', inv_freq)

    def forward(self, seq_len, device):
        t = torch.arange(seq_len, device=device).float()
        freqs = torch.outer(t, self.inv_freq)
        return torch.cat([freqs, freqs], dim=-1)  # (seq, dim)

def rotate_half(x):
    x1, x2 = x.chunk(2, dim=-1)
    return torch.cat([-x2, x1], dim=-1)

def apply_rope(x, freqs):
    cos = freqs.cos()[None, None, :, :]   # (1, 1, seq, dim)
    sin = freqs.sin()[None, None, :, :]
    return x * cos + rotate_half(x) * sin

# 2. RMSNorm (already shown above — simpler than LayerNorm)

# 3. SwiGLU FFN (already shown above)

# 4. Grouped Query Attention — GQA (LLaMA 2/3, Mistral)
# Fewer KV heads than Q heads → less memory, faster inference
class GQA(nn.Module):
    def __init__(self, d_model, n_q_heads=32, n_kv_heads=8):
        super().__init__()
        self.n_q  = n_q_heads
        self.n_kv = n_kv_heads
        self.rep  = n_q_heads // n_kv_heads  # repetition factor
        self.d_k  = d_model // n_q_heads

        self.q_proj  = nn.Linear(d_model, n_q_heads  * self.d_k, bias=False)
        self.k_proj  = nn.Linear(d_model, n_kv_heads * self.d_k, bias=False)
        self.v_proj  = nn.Linear(d_model, n_kv_heads * self.d_k, bias=False)
        self.o_proj  = nn.Linear(d_model, d_model, bias=False)

    def forward(self, x):
        B, T, D = x.shape
        Q = self.q_proj(x).view(B, T, self.n_q, self.d_k).transpose(1, 2)
        K = self.k_proj(x).view(B, T, self.n_kv, self.d_k).transpose(1, 2)
        V = self.v_proj(x).view(B, T, self.n_kv, self.d_k).transpose(1, 2)

        # Repeat KV heads to match Q heads
        K = K.repeat_interleave(self.rep, dim=1)  # (B, n_q, T, d_k)
        V = V.repeat_interleave(self.rep, dim=1)

        scores = Q @ K.transpose(-2, -1) / math.sqrt(self.d_k)
        attn = F.softmax(scores, dim=-1)
        out = (attn @ V).transpose(1, 2).contiguous().view(B, T, D)
        return self.o_proj(out)
```

---

### LoRA Fine-tuning on Mac

```bash
# Install PEFT (works on Mac MPS)
pip install peft transformers accelerate
```

```python
from peft import LoraConfig, get_peft_model, TaskType
from transformers import AutoModelForCausalLM, AutoTokenizer
import torch

device = get_device()  # MPS on Mac

# Load a small model suitable for Mac (1B–3B range for fine-tuning)
model_name = 'HuggingFaceTB/SmolLM2-1.7B'
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    torch_dtype=torch.float32,   # float32 for MPS
    device_map='auto'
)

# LoRA config — efficient fine-tuning
lora_config = LoraConfig(
    r=16,                   # rank — 8 to 64 common
    lora_alpha=32,          # scaling factor (usually 2*r)
    lora_dropout=0.1,
    target_modules=[
        'q_proj', 'k_proj', 'v_proj', 'o_proj',
        'gate_proj', 'up_proj', 'down_proj'
    ],
    task_type=TaskType.CAUSAL_LM,
    bias='none'
)

model = get_peft_model(model, lora_config)
model.print_trainable_parameters()
# trainable params: ~20M (≈1.5%) || all params: ~1.7B

# Training with SFTTrainer
from trl import SFTTrainer, SFTConfig

training_args = SFTConfig(
    output_dir='./lora-output',
    max_steps=500,
    per_device_train_batch_size=2,   # small batch for Mac
    gradient_accumulation_steps=8,   # effective batch = 16
    learning_rate=2e-4,
    warmup_ratio=0.1,
    lr_scheduler_type='cosine',
    logging_steps=10,
    save_steps=100,
    max_seq_length=512,
    fp16=False,             # don't use fp16 on MPS (use fp32)
    bf16=False,
    dataloader_num_workers=0,  # important for MPS
)

trainer = SFTTrainer(
    model=model,
    train_dataset=dataset,
    args=training_args,
    formatting_func=lambda x: f"<|user|>{x['instruction']}<|assistant|>{x['output']}",
)
trainer.train()

# Save LoRA adapter
model.save_pretrained('./lora-adapter')

# Merge LoRA back into base model (for deployment)
merged_model = model.merge_and_unload()
merged_model.save_pretrained('./merged-model')
```

---

### QLoRA on Cloud GPU

> For 7B+ models, rent a GPU (A100 or 2× A10G on RunPod/Lambda Labs ~$1/hr)

```bash
# Connect to cloud instance from Mac
ssh -i ~/.ssh/cloud_key ubuntu@IP_ADDRESS

# Or use VS Code Remote SSH (install Remote-SSH extension)
# Cmd+Shift+P → Remote-SSH: Connect to Host
```

```python
# On cloud GPU instance
from transformers import AutoModelForCausalLM, BitsAndBytesConfig
from peft import LoraConfig, get_peft_model

# 4-bit quantization (requires NVIDIA GPU with bitsandbytes)
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_compute_dtype=torch.bfloat16,
    bnb_4bit_quant_type='nf4',
    bnb_4bit_use_double_quant=True,   # further memory savings
)

# Load Llama-3.1-8B in 4-bit on A100 (~8GB VRAM used instead of ~16GB)
model = AutoModelForCausalLM.from_pretrained(
    'meta-llama/Llama-3.1-8B-Instruct',
    quantization_config=bnb_config,
    device_map='auto',
)

# Same LoRA setup as above — works identically
```

---

### RAG — Retrieval-Augmented Generation

```python
# Full RAG pipeline that runs entirely on Mac
from langchain_community.vectorstores import FAISS
from langchain_community.embeddings import HuggingFaceEmbeddings
from langchain_community.document_loaders import PyPDFLoader, DirectoryLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.llms import Ollama

# 1. Load documents (any PDF, text, markdown)
loader = DirectoryLoader('/Users/you/documents/', glob='**/*.pdf',
                         loader_cls=PyPDFLoader)
docs = loader.load()

# 2. Split into chunks
splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000, chunk_overlap=200,
    separators=["\n\n", "\n", " ", ""]
)
chunks = splitter.split_documents(docs)

# 3. Embed with a local model (no API cost!)
embeddings = HuggingFaceEmbeddings(
    model_name='sentence-transformers/all-MiniLM-L6-v2',
    model_kwargs={'device': 'mps'}  # use Apple GPU
)
vectorstore = FAISS.from_documents(chunks, embeddings)
vectorstore.save_local('./faiss_index')

# 4. Load later and query
vectorstore = FAISS.load_local('./faiss_index', embeddings,
                               allow_dangerous_deserialization=True)
retriever = vectorstore.as_retriever(search_kwargs={'k': 5})

# 5. Local LLM via Ollama (no API key needed!)
llm = Ollama(model='llama3.2')  # running locally

# 6. QA chain
from langchain.chains import RetrievalQA

chain = RetrievalQA.from_chain_type(
    llm=llm,
    retriever=retriever,
    return_source_documents=True
)

result = chain.invoke({'query': 'What are the main findings?'})
print(result['result'])
print([d.metadata['source'] for d in result['source_documents']])
```

---

### AI Agents with LangGraph

```python
from langgraph.graph import StateGraph, END
from langgraph.prebuilt import ToolNode
from langchain_community.llms import Ollama
from langchain.tools import tool
from typing import TypedDict, Annotated
import operator

# Define state
class AgentState(TypedDict):
    messages: Annotated[list, operator.add]
    next_action: str

# Define tools
@tool
def search_web(query: str) -> str:
    """Search the web for up-to-date information."""
    # Use DuckDuckGo (no API key needed)
    from duckduckgo_search import DDGS
    results = list(DDGS().text(query, max_results=3))
    return '\n'.join([r['body'] for r in results])

@tool
def run_python(code: str) -> str:
    """Execute Python code and return the output."""
    import subprocess, sys
    result = subprocess.run([sys.executable, '-c', code],
                           capture_output=True, text=True, timeout=10)
    return result.stdout or result.stderr

# LLM (local Ollama — no API cost)
llm = Ollama(model='llama3.2').bind_tools([search_web, run_python])

def agent_node(state: AgentState):
    response = llm.invoke(state['messages'])
    return {'messages': [response]}

def should_continue(state: AgentState):
    last = state['messages'][-1]
    if hasattr(last, 'tool_calls') and last.tool_calls:
        return 'tools'
    return END

# Build graph
workflow = StateGraph(AgentState)
workflow.add_node('agent', agent_node)
workflow.add_node('tools', ToolNode([search_web, run_python]))
workflow.set_entry_point('agent')
workflow.add_conditional_edges('agent', should_continue)
workflow.add_edge('tools', 'agent')
app = workflow.compile()

# Run
result = app.invoke({'messages': [
    {'role': 'user', 'content': 'What is the current version of PyTorch? Search for it.'}
]})
```

---

### LLM Inference on Mac (llama.cpp + MLX)

```bash
# llama.cpp — highly optimized C++ inference for Apple Silicon
brew install llama.cpp

# Download models from HuggingFace in GGUF format
# Quantization levels: Q4_K_M (best quality/size tradeoff)
python -c "
from huggingface_hub import hf_hub_download
hf_hub_download('bartowski/Llama-3.2-3B-Instruct-GGUF',
                'Llama-3.2-3B-Instruct-Q4_K_M.gguf',
                local_dir='./models')
"

# Inference
llama-cli -m models/Llama-3.2-3B-Instruct-Q4_K_M.gguf \
          -p "<|user|>Explain attention in 3 sentences.<|assistant|>" \
          -n 200 --threads 8

# Server mode (OpenAI-compatible API on Mac!)
llama-server -m models/Llama-3.2-3B-Instruct-Q4_K_M.gguf --port 8000
# Now use OpenAI SDK pointing to localhost:8000
```

```python
# MLX — Apple's own ML framework, optimized for Apple Silicon
# pip install mlx mlx-lm

from mlx_lm import load, generate

model, tokenizer = load('mlx-community/Llama-3.2-3B-Instruct-4bit')
response = generate(model, tokenizer,
                    prompt="Explain transformers briefly.",
                    max_tokens=200, verbose=True)
```

---

### Key Papers (Phase 7)

| Paper | Year | Significance |
|---|---|---|
| [Attention Is All You Need](https://arxiv.org/abs/1706.03762) | 2017 | The transformer — read first |
| [GPT-3](https://arxiv.org/abs/2005.14165) | 2020 | Scale changes everything |
| [InstructGPT / RLHF](https://arxiv.org/abs/2203.02155) | 2022 | Alignment breakthrough |
| [LLaMA](https://arxiv.org/abs/2302.13971) | 2023 | Open-source foundation |
| [LoRA](https://arxiv.org/abs/2106.09685) | 2021 | Efficient fine-tuning |
| [QLoRA](https://arxiv.org/abs/2305.14314) | 2023 | 4-bit fine-tuning |
| [DPO](https://arxiv.org/abs/2305.18290) | 2023 | Simpler alignment |
| [Flash Attention](https://arxiv.org/abs/2205.14135) | 2022 | Fast attention |
| [Chain-of-Thought](https://arxiv.org/abs/2201.11903) | 2022 | Reasoning via prompts |
| [Scaling Laws](https://arxiv.org/abs/2001.08361) | 2020 | Predict model performance |

---

### 🏗️ Phase 7 Projects

#### Project 7.1 — GPT from Scratch (Production Quality) 🔴
GPT with RoPE, SwiGLU, RMSNorm, GQA, KV cache. Train on FineWeb on Mac MPS.
**Reference:** nanoGPT | **Time:** 50–80 hours | **Hardware:** Mac MPS ✅

#### Project 7.2 — LoRA Fine-tuning on Mac 🟣
Fine-tune SmolLM2-1.7B with LoRA on a custom instruction dataset on Mac MPS
**Time:** 30–40 hours | **Hardware:** Mac MPS (16GB+ recommended) ✅

#### Project 7.3 — Local RAG System 🔴
Full RAG pipeline using Ollama + sentence-transformers + FAISS. Zero API cost.
**Time:** 40–60 hours | **Hardware:** Mac ✅

#### Project 7.4 — Multi-Agent Research Assistant 🟣
LangGraph agent using Ollama LLM, web search, code execution. Runs entirely locally.
**Time:** 40–60 hours | **Hardware:** Mac ✅

#### Project 7.5 — OpenAI-Compatible Local API Server 🔴
llama.cpp server + Python client. Add streaming, rate limiting, logging.
**Time:** 20–30 hours | **Hardware:** Mac ✅

---

# Phase 8 — Generative AI

> **"Generative AI is the most creative technology humanity has ever built."**

---

### 📊 Phase Overview

| Item | Detail |
|---|---|
| **Estimated Time** | 6–10 weeks |
| **Difficulty** | 🟣 Expert |
| **Prerequisite** | Phases 4–6 |
| **Hardware** | Mac for architecture; Cloud for full training |

---

### Diffusion Models

```python
# DDPM — Denoising Diffusion Probabilistic Models
# Key insight: learn to remove noise at every noise level

class DDPM:
    def __init__(self, n_steps=1000, beta_start=1e-4, beta_end=0.02, device='mps'):
        self.n_steps = n_steps
        self.device = device

        betas = torch.linspace(beta_start, beta_end, n_steps).to(device)
        alphas = 1 - betas
        self.alpha_bars = torch.cumprod(alphas, dim=0).to(device)
        self.betas = betas

    def add_noise(self, x0, t):
        """q(x_t | x_0) — forward process closed form"""
        ab = self.alpha_bars[t].view(-1, 1, 1, 1)
        eps = torch.randn_like(x0)
        # x_t = √ᾱ_t * x₀ + √(1-ᾱ_t) * ε
        return ab.sqrt() * x0 + (1 - ab).sqrt() * eps, eps

    @torch.no_grad()
    def sample(self, model, n, shape):
        x = torch.randn(n, *shape, device=self.device)
        for t in reversed(range(self.n_steps)):
            t_batch = torch.full((n,), t, device=self.device, dtype=torch.long)
            eps_pred = model(x, t_batch)
            ab = self.alpha_bars[t]
            ab_prev = self.alpha_bars[t-1] if t > 0 else torch.tensor(1.0, device=self.device)
            x0_pred = ((x - (1-ab).sqrt() * eps_pred) / ab.sqrt()).clamp(-1, 1)
            x = ab_prev.sqrt() * x0_pred + (1 - ab_prev).sqrt() * torch.randn_like(x)
        return x

# Training
ddpm = DDPM(device=str(device))
for epoch in range(n_epochs):
    for x0, _ in dataloader:
        x0 = x0.to(device)
        t = torch.randint(0, ddpm.n_steps, (x0.shape[0],), device=device)
        xt, eps = ddpm.add_noise(x0, t)
        eps_pred = unet(xt, t)
        loss = F.mse_loss(eps_pred, eps)
        loss.backward()
        optimizer.step()
        optimizer.zero_grad()
```

---

### Stable Diffusion on Mac

```bash
# Diffusers (Apple Silicon optimized)
pip install diffusers accelerate transformers

# For best Mac performance: use mps device
```

```python
from diffusers import (
    StableDiffusionXLPipeline,
    FluxPipeline,
    StableDiffusion3Pipeline,
)
import torch

device = 'mps'  # Apple Silicon

# SDXL on Mac
pipe = StableDiffusionXLPipeline.from_pretrained(
    'stabilityai/stable-diffusion-xl-base-1.0',
    torch_dtype=torch.float16,  # float16 works on MPS for diffusion
).to(device)

image = pipe(
    prompt="a photorealistic mountain lake at sunset, 8k",
    negative_prompt="blurry, low quality, cartoon",
    height=1024, width=1024,
    num_inference_steps=30,     # fewer steps = faster on Mac
    guidance_scale=7.5,
).images[0]
image.save('output.png')
image.show()  # opens in Preview on Mac

# Flux (SOTA 2024 — runs on M3 Max 64GB)
pipe = FluxPipeline.from_pretrained(
    'black-forest-labs/FLUX.1-schnell',
    torch_dtype=torch.bfloat16
).to(device)

image = pipe("a cat astronaut on the moon", num_inference_steps=4).images[0]
```

---

### Audio Generation on Mac

```bash
pip install openai-whisper TTS transformers
# ffmpeg needed for audio
brew install ffmpeg
```

```python
# Speech Recognition (Whisper — runs great on Mac)
import whisper

model = whisper.load_model('base')   # tiny/base/small/medium/large
# Load with MPS
model = model.to('mps') if torch.backends.mps.is_available() else model

result = model.transcribe('/Users/you/audio.mp3')
print(result['text'])

# Text-to-Speech (Kokoro — best open-source TTS, runs on Mac)
# pip install kokoro-onnx soundfile
from kokoro_onnx import Kokoro
import soundfile as sf

kokoro = Kokoro('kokoro-v0_19.onnx', 'voices.bin')
samples, sample_rate = kokoro.create('Hello from your Mac!', voice='af_bella')
sf.write('output.wav', samples, sample_rate)
import subprocess
subprocess.run(['afplay', 'output.wav'])  # afplay = Mac audio player

# MusicGen (runs on Mac MPS)
from audiocraft.models import MusicGen
model = MusicGen.get_pretrained('facebook/musicgen-small')
model.set_generation_params(duration=10)
wav = model.generate(['upbeat jazz piano music'])
```

---

### 🏗️ Phase 8 Projects

#### Project 8.1 — DDPM from Scratch 🔴
Implement DDPM + U-Net, train on MNIST/CIFAR-10 on Mac MPS
**Time:** 40–60 hours | **Hardware:** Mac MPS ✅

#### Project 8.2 — Stable Diffusion Art Generator 🟡
Build a Gradio UI around SDXL on Mac. Add ControlNet, img2img, inpainting.
**Time:** 20–30 hours | **Hardware:** Mac MPS (16GB+ recommended)

#### Project 8.3 — Fine-tune Diffusion Model with LoRA 🔴
DreamBooth or LoRA fine-tuning on your own photos
**Time:** 25–35 hours | **Hardware:** Cloud GPU (or Mac M3 Max 64GB)

#### Project 8.4 — Podcast Transcription + TTS Narrator 🟡
Whisper transcription + Kokoro TTS for audio book generation
**Time:** 20–25 hours | **Hardware:** Mac ✅

---

# Phase 9 — Reinforcement Learning

> **"RL is how intelligence emerges from interaction — from Atari to AlphaGo to RLHF."**

---

### 📊 Phase Overview

| Item | Detail |
|---|---|
| **Estimated Time** | 8–12 weeks |
| **Difficulty** | 🟣 Expert |
| **Prerequisite** | Phase 4 |
| **Hardware** | Mac CPU/MPS works well for most RL ✅ |

---

### Environment Setup

```bash
# Install Gymnasium and rendering dependencies on Mac
pip install gymnasium[all]
pip install stable-baselines3 shimmy

# Rendering on Mac: needs pygame or pyglet
pip install pygame
# For Atari games:
pip install gymnasium[atari] autorom
autorom --accept-license

# Verify
python -c "import gymnasium; env = gymnasium.make('CartPole-v1'); print('✅')"
```

---

### Markov Decision Processes

```
MDP: (S, A, P, R, γ)
  S: State space
  A: Action space
  P(s'|s,a): Transition probability
  R(s,a): Reward function
  γ ∈ [0,1]: Discount factor

Goal: Find policy π(a|s) that maximizes:
  G_t = r_t + γr_{t+1} + γ²r_{t+2} + ...

Bellman Equation:
  V*(s) = max_a Σ_{s'} P(s'|s,a)[R(s,a) + γV*(s')]
  Q*(s,a) = R(s,a) + γ Σ_{s'} P(s'|s,a) max_{a'} Q*(s',a')
```

---

### DQN — Deep Q-Network

```python
import gymnasium as gym
import torch
import torch.nn as nn
import torch.nn.functional as F
from collections import deque
import random
import numpy as np

device = get_device()  # MPS on Mac — RL networks are small, runs fast

class DQN(nn.Module):
    def __init__(self, n_obs, n_actions):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(n_obs, 256), nn.ReLU(),
            nn.Linear(256, 256), nn.ReLU(),
            nn.Linear(256, n_actions)
        )
    def forward(self, x): return self.net(x)

class ReplayBuffer:
    def __init__(self, capacity=100_000):
        self.buf = deque(maxlen=capacity)

    def push(self, *args): self.buf.append(args)

    def sample(self, n):
        batch = random.sample(self.buf, n)
        return [torch.FloatTensor(np.array(x)).to(device) for x in zip(*batch)]

    def __len__(self): return len(self.buf)

def train_dqn(env_name='CartPole-v1', n_episodes=600):
    env = gym.make(env_name)
    n_obs = env.observation_space.shape[0]
    n_act = env.action_space.n

    policy = DQN(n_obs, n_act).to(device)
    target = DQN(n_obs, n_act).to(device)
    target.load_state_dict(policy.state_dict())

    opt = torch.optim.Adam(policy.parameters(), lr=1e-4)
    buf = ReplayBuffer()

    eps, eps_min, eps_decay = 1.0, 0.01, 0.995
    gamma, batch_size = 0.99, 64

    for ep in range(n_episodes):
        state, _ = env.reset()
        total_r = 0

        while True:
            if random.random() < eps:
                action = env.action_space.sample()
            else:
                with torch.no_grad():
                    q = policy(torch.FloatTensor(state).to(device))
                    action = q.argmax().item()

            next_state, reward, terminated, truncated, _ = env.step(action)
            done = terminated or truncated
            buf.push(state, [action], [reward], next_state, [float(done)])
            state = next_state
            total_r += reward

            if len(buf) >= batch_size:
                states, actions, rewards, next_states, dones = buf.sample(batch_size)
                actions = actions.long()

                q_vals = policy(states).gather(1, actions)
                with torch.no_grad():
                    next_q = target(next_states).max(1)[0].unsqueeze(1)
                    target_q = rewards + gamma * next_q * (1 - dones)

                loss = F.smooth_l1_loss(q_vals, target_q)
                opt.zero_grad(); loss.backward(); opt.step()

            if done:
                break

        eps = max(eps_min, eps * eps_decay)
        if ep % 10 == 0:
            target.load_state_dict(policy.state_dict())
            print(f"Ep {ep:4d} | Reward: {total_r:6.1f} | ε: {eps:.3f}")

    env.close()

train_dqn()
```

---

### PPO — Most Widely Used RL Algorithm

```python
# Use stable-baselines3 for reliable PPO implementation
from stable_baselines3 import PPO, SAC, TD3
from stable_baselines3.common.env_util import make_vec_env
from stable_baselines3.common.callbacks import EvalCallback
import gymnasium as gym

# Vectorized environments (parallel training — great for Mac multi-core)
env = make_vec_env('LunarLander-v2', n_envs=8)  # 8 parallel envs on Mac CPU cores

model = PPO(
    'MlpPolicy', env,
    learning_rate=3e-4,
    n_steps=2048,
    batch_size=64,
    n_epochs=10,
    gamma=0.99,
    gae_lambda=0.95,
    clip_range=0.2,
    verbose=1,
    tensorboard_log='./ppo_logs'
)

# Callback for evaluation
eval_env = gym.make('LunarLander-v2')
eval_callback = EvalCallback(eval_env, eval_freq=5000, best_model_save_path='./best_model')

model.learn(total_timesteps=1_000_000, callback=eval_callback)
model.save('ppo_lunar_lander')

# Test
obs, _ = eval_env.reset()
for _ in range(1000):
    action, _ = model.predict(obs, deterministic=True)
    obs, reward, done, _, _ = eval_env.step(action)
    if done: break
```

---

### Key RL Papers

| Paper | Year | Significance |
|---|---|---|
| [DQN](https://arxiv.org/abs/1312.5602) | 2013 | Deep RL + Atari |
| [PPO](https://arxiv.org/abs/1707.06347) | 2017 | Most used RL algorithm |
| [SAC](https://arxiv.org/abs/1801.01290) | 2018 | Best for continuous control |
| [AlphaGo Zero](https://www.nature.com/articles/nature24270) | 2017 | Superhuman Go from scratch |
| [Decision Transformer](https://arxiv.org/abs/2106.01345) | 2021 | RL as sequence modeling |

---

### 🏗️ Phase 9 Projects

#### Project 9.1 — DQN on Atari 🔴
Train DQN agent on Breakout/Pong. Implement replay buffer, target network, ε-greedy
**Time:** 25–35 hours | **Hardware:** Mac CPU (Atari doesn't need GPU)

#### Project 9.2 — PPO LunarLander 🟡
Train PPO to solve LunarLander-v2 with stable-baselines3
**Time:** 10–15 hours | **Hardware:** Mac CPU ✅

#### Project 9.3 — AlphaZero-style Connect Four 🔴
MCTS + neural network policy/value for Connect Four, self-play training
**Time:** 50–80 hours | **Hardware:** Mac MPS ✅

---

# Phase 10 — MLOps & Production AI

> **"A model that doesn't run in production is an expensive research note."**

---

### 📊 Phase Overview

| Item | Detail |
|---|---|
| **Estimated Time** | 4–8 weeks |
| **Difficulty** | 🔴 Advanced |
| **Hardware** | Mac fully sufficient ✅ |

---

### Docker on Mac

```bash
# Install Docker Desktop for Mac
brew install --cask docker
open -a Docker   # start Docker Desktop

# Verify
docker run hello-world

# For Apple Silicon: Docker Desktop now runs native arm64 containers
# Use --platform linux/arm64 for Apple Silicon-native builds
# Use --platform linux/amd64 for x86_64 compatibility
```

```dockerfile
# Dockerfile for ML API (arm64 compatible)
FROM python:3.11-slim

WORKDIR /app

# System dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc build-essential && rm -rf /var/lib/apt/lists/*

# Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY src/ ./src/
COPY configs/ ./configs/

EXPOSE 8000
CMD ["python", "-m", "uvicorn", "src.api:app", "--host", "0.0.0.0", "--port", "8000"]
```

```bash
# Build (Apple Silicon — produces arm64 image)
docker build -t ml-api:latest .
docker run -p 8000:8000 ml-api:latest

# Multi-platform build (for deploying to Linux x86_64 servers)
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64 -t ml-api:latest --push .

# Docker Compose (run full stack locally)
docker compose up -d
docker compose logs -f ml-api
```

---

### FastAPI for ML Serving

```python
from fastapi import FastAPI, HTTPException, BackgroundTasks
from pydantic import BaseModel
import torch
from transformers import pipeline
import time
import uvicorn

app = FastAPI(title="ML Model API", version="1.0.0",
              description="AI model serving on Mac/Cloud")

# Global model (loaded once on startup)
model_pipeline = None

@app.on_event("startup")
async def load_model():
    global model_pipeline
    device = 'mps' if torch.backends.mps.is_available() else 'cpu'
    model_pipeline = pipeline(
        "text-classification",
        model="distilbert-base-uncased-finetuned-sst-2-english",
        device=device
    )
    print(f"Model loaded on {device}")

class PredictRequest(BaseModel):
    text: str
    class Config:
        json_schema_extra = {"example": {"text": "This is amazing!"}}

class PredictResponse(BaseModel):
    label: str
    confidence: float
    latency_ms: float

@app.post("/predict", response_model=PredictResponse)
async def predict(req: PredictRequest):
    if not model_pipeline:
        raise HTTPException(503, "Model not loaded")
    t0 = time.time()
    result = model_pipeline(req.text)[0]
    return PredictResponse(
        label=result['label'],
        confidence=round(result['score'], 4),
        latency_ms=round((time.time() - t0) * 1000, 2)
    )

@app.get("/health")
async def health():
    return {"status": "healthy", "model": "distilbert-sst2"}

if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8000, reload=True)

# Run: python api.py
# Test: curl -X POST http://localhost:8000/predict -H "Content-Type: application/json" -d '{"text": "Great!"}'
```

---

### Experiment Tracking

```python
# W&B — works perfectly on Mac, syncs to cloud
import wandb

# One-time login
# wandb login  (in terminal)

wandb.init(
    project="my-ml-project",
    config={"lr": 3e-4, "batch_size": 32, "device": str(device)}
)

for epoch in range(n_epochs):
    wandb.log({
        "train_loss": train_loss,
        "val_loss": val_loss,
        "val_acc": val_acc,
        "lr": scheduler.get_last_lr()[0],
    })

# Log model artifact
artifact = wandb.Artifact('model', type='model')
artifact.add_file('model.pt')
wandb.log_artifact(artifact)
wandb.finish()

# MLflow (open-source, local server)
import mlflow

# Start server: mlflow ui  (then open http://localhost:5000)
mlflow.set_tracking_uri('http://localhost:5000')
mlflow.set_experiment('my-experiment')

with mlflow.start_run():
    mlflow.log_params({"lr": 3e-4, "batch_size": 32})
    mlflow.log_metrics({"val_loss": 0.15, "val_acc": 0.95})
    mlflow.pytorch.log_model(model, "model")
```

---

### Gradio — AI Demos

```python
# pip install gradio
import gradio as gr
import torch
from transformers import pipeline

# Mac-friendly: use local models via Ollama
import ollama

def chat_with_llm(message, history):
    response = ollama.chat(
        model='llama3.2',
        messages=[{'role': 'user', 'content': message}]
    )
    return response['message']['content']

# Beautiful chat interface — one line!
demo = gr.ChatInterface(
    fn=chat_with_llm,
    title="🦙 Local LLaMA Chat",
    description="Running Llama 3.2 locally on your Mac",
    examples=["Tell me a joke", "Explain quantum computing"],
)

demo.launch(
    server_port=7860,
    share=False,       # True = public URL (tunneled)
    show_error=True
)
# Open http://localhost:7860 in browser
```

---

### CI/CD for ML on Mac

```yaml
# .github/workflows/ml-ci.yml
name: ML CI Pipeline

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: macos-latest    # GitHub Actions has Mac runners!
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - name: Install dependencies
        run: |
          pip install uv
          uv pip install -r requirements.txt
      - name: Lint
        run: ruff check src/ && mypy src/
      - name: Test
        run: pytest tests/ --cov=src --cov-report=xml -v
      - name: Upload coverage
        uses: codecov/codecov-action@v4

  docker-build:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v4
      - name: Build Docker image
        run: docker build -t ml-api:${{ github.sha }} .
      - name: Push to registry
        run: |
          docker tag ml-api:${{ github.sha }} ghcr.io/${{ github.repository }}:latest
          docker push ghcr.io/${{ github.repository }}:latest
```

---

# Phase 11 — AI Systems Engineering

> **"The difference between a demo and a product is 10x the engineering."**

---

### 📊 Phase Overview

| Item | Detail |
|---|---|
| **Estimated Time** | 4–8 weeks |
| **Difficulty** | 🟣 Expert |
| **Hardware** | Mac for vector DBs, search, graphs ✅; Cloud for GPU kernels |

---

### Vector Databases on Mac

```bash
pip install faiss-cpu           # FAISS CPU (no CUDA needed for Mac)
pip install chromadb            # Chroma (fully local)
pip install pinecone-client     # Pinecone (cloud, free tier)
pip install qdrant-client       # Qdrant (local or cloud)

# Run Qdrant locally with Docker
docker run -p 6333:6333 qdrant/qdrant
```

```python
import faiss
import numpy as np

# FAISS — CPU version runs well on Mac
d = 768  # dimension
n = 100_000  # vectors

# Exact search (for small-medium datasets)
index = faiss.IndexFlatIP(d)   # Inner product (cosine if normalized)
# OR: exact L2
index = faiss.IndexFlatL2(d)

# Approximate (for millions of vectors)
# IVF: partition into clusters, search only nearest clusters
index_ivf = faiss.IndexIVFFlat(faiss.IndexFlatL2(d), d, 100)
index_ivf.train(np.random.randn(10000, d).astype('float32'))

# PQ: product quantization for memory efficiency (10-50x compression)
index_pq = faiss.IndexIVFPQ(faiss.IndexFlatL2(d), d, 100, 16, 8)

# Add vectors
vectors = np.random.randn(n, d).astype('float32')
faiss.normalize_L2(vectors)   # normalize for cosine similarity
index.add(vectors)

# Search
query = np.random.randn(1, d).astype('float32')
faiss.normalize_L2(query)
distances, indices = index.search(query, k=10)

# Save/load
faiss.write_index(index, 'my_index.faiss')
index = faiss.read_index('my_index.faiss')
```

```python
# Chroma — developer-friendly, runs entirely locally on Mac
import chromadb
from chromadb.config import Settings

# Persistent local storage
client = chromadb.PersistentClient(path='/Users/you/ai_data/chroma')

collection = client.get_or_create_collection(
    name="documents",
    metadata={"hnsw:space": "cosine"}
)

# Add documents
collection.add(
    documents=["This is document 1", "This is document 2"],
    embeddings=[[0.1, 0.2, 0.3], [0.4, 0.5, 0.6]],
    ids=["doc1", "doc2"],
    metadatas=[{"source": "file1.pdf"}, {"source": "file2.pdf"}]
)

# Query
results = collection.query(
    query_embeddings=[[0.1, 0.2, 0.3]],
    n_results=5,
    where={"source": "file1.pdf"},   # metadata filter
    include=['documents', 'distances', 'metadatas']
)
```

---

### Knowledge Graphs + RAG

```bash
# Neo4j — local graph database on Mac
brew install --cask neo4j
# Or via Docker:
docker run -p 7474:7474 -p 7687:7687 \
  -e NEO4J_AUTH=neo4j/password \
  neo4j:latest

pip install neo4j graphrag
```

```python
from neo4j import GraphDatabase

driver = GraphDatabase.driver("bolt://localhost:7687",
                              auth=("neo4j", "password"))

with driver.session() as session:
    # Create nodes and relationships
    session.run("""
        CREATE (a:Person {name: 'Alice', role: 'Engineer'})
        CREATE (b:Company {name: 'TechCorp'})
        CREATE (a)-[:WORKS_AT {since: 2022}]->(b)
    """)

    # Query
    results = session.run("""
        MATCH (p:Person)-[:WORKS_AT]->(c:Company)
        WHERE c.name = 'TechCorp'
        RETURN p.name, p.role
    """)
    for record in results:
        print(record['p.name'], record['p.role'])
```

---

### LLM Inference at Scale

```bash
# vLLM — NOT available on Mac (CUDA only)
# Alternatives for Mac:

# 1. llama.cpp server (best option for Mac)
llama-server -m models/llama-3.2-3b.Q4_K_M.gguf \
             --host 0.0.0.0 --port 8000 \
             --n-gpu-layers 99          # use all Metal GPU layers
             --threads 8                # CPU threads

# 2. Ollama (easiest — OpenAI-compatible API)
ollama serve                    # starts on port 11434
# OpenAI SDK pointing to Ollama:
from openai import OpenAI
client = OpenAI(base_url='http://localhost:11434/v1', api_key='ollama')
response = client.chat.completions.create(model='llama3.2', messages=[...])

# For cloud serving: use vLLM on A100 instance
# Connect via SSH tunnel or deploy to cloud
```

---

# Phase 12 — AI Research

> **"Research is the ability to hold uncertainty long enough to generate insight."**

---

### How to Read Papers

```
1. First pass (10 minutes):
   - Title, abstract, introduction, conclusion
   - Look at all figures and tables
   - Decide: deep read or archive?

2. Second pass (1 hour):
   - Read everything except dense math proofs
   - Understand the main contribution
   - Note experimental results carefully

3. Third pass (4+ hours):
   - Verify every derivation
   - Identify assumptions and limitations
   - Could you implement this from scratch?

4. Implementation (the real test):
   - Code up the key idea
   - Reproduce one key result
   - Only then have you truly understood it
```

---

### Must-Read Paper List

```
Foundations:
□ Backpropagation (Rumelhart 1986)
□ Dropout (Srivastava 2014)
□ Batch Normalization (Ioffe 2015)
□ Adam (Kingma 2014)
□ ResNet (He 2015)

Transformers & LLMs:
□ Attention Is All You Need (Vaswani 2017)    ← read this first
□ BERT (Devlin 2018)
□ GPT-2 (Radford 2019)
□ Scaling Laws (Kaplan 2020)
□ GPT-3 (Brown 2020)
□ InstructGPT/RLHF (Ouyang 2022)
□ Chinchilla (Hoffmann 2022)
□ LLaMA (Touvron 2023)
□ LoRA (Hu 2021)
□ Flash Attention (Dao 2022)
□ Mixtral MoE (Jiang 2024)

Vision:
□ AlexNet (Krizhevsky 2012)
□ ResNet (He 2015)
□ Vision Transformer (Dosovitskiy 2020)
□ CLIP (Radford 2021)
□ DiT (Peebles 2022)

Diffusion:
□ DDPM (Ho 2020)
□ DDIM (Song 2020)
□ Latent Diffusion (Rombach 2021)
□ Classifier-Free Guidance (Ho 2022)

RL:
□ DQN (Mnih 2013)
□ PPO (Schulman 2017)
□ AlphaGo Zero (Silver 2017)
□ Decision Transformer (Chen 2021)
```

---

### Tools for Research on Mac

```bash
# Paper management
brew install --cask zotero    # best reference manager, free

# LaTeX for writing papers
brew install --cask mactex    # full LaTeX distribution for Mac (~4GB)
# Or smaller: BasicTeX + needed packages
brew install --cask basictex

# Overleaf (online, easier — use for paper writing)
# https://www.overleaf.com

# Semantic Scholar API — find related papers programmatically
pip install semanticscholar

# arxiv-sanity (run locally to filter arxiv)
# https://arxiv-sanity-lite.com (use the web version)
```

---

### Open Source Contribution

```bash
# Step 1: Fork a repository on GitHub
# Click Fork on GitHub, then:
git clone https://github.com/yourusername/transformers.git
cd transformers
git remote add upstream https://github.com/huggingface/transformers.git

# Step 2: Find good first issues
# github.com/huggingface/transformers/issues?q=is:open+label:"Good First Issue"

# Step 3: Create feature branch
git checkout -b fix/typo-in-attention-docs

# Step 4: Make change, test
pip install -e ".[dev]"    # install in editable mode
pytest tests/test_attention.py

# Step 5: Submit PR
git push origin fix/typo-in-attention-docs
# Then open PR on GitHub

# Key repositories to contribute to:
# - huggingface/transformers      (very active, welcoming)
# - karpathy/nanoGPT             (educational, simple)
# - pytorch/pytorch              (harder, high impact)
# - vllm-project/vllm            (systems-focused)
# - ggerganov/llama.cpp          (C++, Apple Silicon optimized!)
```

---

# Phase 13 — Specializations

---

## 🖼️ Computer Vision Track

**Additional Mac-Friendly Resources:**
```bash
# 3D Vision — NeRF & Gaussian Splatting on Mac
pip install nerfstudio          # works on Mac MPS!
ns-train nerfacto --data /path/to/images --viewer.no-open-viewer

# Gaussian Splatting
# https://github.com/graphdeco-inria/gaussian-splatting (CUDA only → use cloud)
# Mac alternative: splat viewer
```

**Projects:**
- NeRF 3D reconstruction of your room using iPhone photos + NeRFStudio (Mac MPS ✅)
- Real-time video analytics pipeline with YOLO + OpenCV
- Medical image analysis (chest X-ray classification)

---

## 🗣️ NLP / LLM Track

**Mac-Specific Focus:**
- All fine-tuning experiments on SmolLM2-1.7B or Qwen2.5-0.5B locally
- Scale up to 7B models on cloud when needed
- Use MLX for Apple Silicon-optimized inference

**Projects:**
- Fine-tune a coding assistant based on Qwen2.5-Coder
- Build a multilingual RAG system
- Reproduce a recent ACL/EMNLP paper

---

## 🤖 Robotics Track

```bash
# ROS 2 on Mac (limited but possible)
brew install ros-noetic  # or use Docker with ROS 2 image

# Better: use Isaac Sim on cloud, develop locally
# PyBullet physics (pure Python, Mac-friendly)
pip install pybullet
```

---

## 🔒 AI Safety Track

**Resources:**
- [AI Safety Fundamentals](https://aisafetyfundamentals.com/) — 8-week curriculum
- [Anthropic Research](https://www.anthropic.com/research) — Constitutional AI, interpretability
- [ARENA curriculum](https://arena-uk.streamlit.app/) — Mechanistic interpretability exercises

**Projects:**
- Mechanistic interpretability study of a small transformer
- Red-teaming exercise on an open-source LLM
- Reproduce an alignment paper (InstructGPT, Constitutional AI)

---

## 🎮 RL Specialization

**Mac Resources:**
- All gymnasium environments run on Mac CPU ✅
- MuJoCo physics simulation: `pip install mujoco`
- Use cloud for compute-heavy training (PPO on complex envs)

---

# Master Projects List (100+)

## 🟢 Beginner Projects (Mac CPU — all work ✅)

| # | Project | Skills | Time |
|---|---|---|---|
| 1 | Python CLI data processor | Python, argparse | 4h |
| 2 | Data structures from scratch | OOP, algorithms | 12h |
| 3 | Algorithm visualizer (terminal) | Sorting, animation | 10h |
| 4 | Mac dev setup script | Bash, Homebrew | 4h |
| 5 | Linear regression from scratch | Math, NumPy | 6h |
| 6 | Logistic regression from scratch | Calculus, NumPy | 8h |
| 7 | Visualization dashboard | Matplotlib, Plotly | 8h |
| 8 | Titanic survival predictor | sklearn, EDA | 15h |
| 9 | House price regression | Feature engineering | 15h |
| 10 | Spam email classifier | NLP basics, ML | 10h |
| 11 | Iris classifier | Classification | 6h |
| 12 | Movie recommendation (collab filter) | ML, similarity | 12h |
| 13 | MNIST digit recognizer | Neural nets, MPS | 8h |
| 14 | Gradient descent visualizer | Optimization | 10h |
| 15 | Bayesian coin flip simulator | Probability | 8h |

## 🟡 Intermediate Projects

| # | Project | Skills | Mac HW |
|---|---|---|---|
| 16 | ResNet-18 on CIFAR-10 | Deep learning, MPS | MPS ✅ |
| 17 | YOLO detection on Mac webcam | CV, transfer learning | MPS ✅ |
| 18 | Semantic segmentation (aerial) | CV, U-Net | MPS ✅ |
| 19 | LSTM time series forecasting | RNNs | MPS ✅ |
| 20 | Character-level language model | LSTM, NLP | MPS ✅ |
| 21 | BERT text classification | Transformers | MPS ✅ |
| 22 | Custom NER system | NLP, HuggingFace | MPS ✅ |
| 23 | Semantic search (sentence-transformers) | Embeddings, FAISS | CPU ✅ |
| 24 | Credit card fraud detection | Imbalanced ML | CPU ✅ |
| 25 | Churn prediction + SHAP dashboard | XAI, Streamlit | CPU ✅ |
| 26 | Image style transfer | Deep learning | MPS ✅ |
| 27 | Neural machine translation | Seq2seq | MPS ✅ |
| 28 | DQN CartPole/LunarLander | RL, gymnasium | CPU ✅ |
| 29 | Local QA system (Ollama + LangChain) | RAG, LLMs | Mac ✅ |
| 30 | Kaggle competition (top 20%) | Full ML | CPU ✅ |
| 31 | ML model REST API (FastAPI) | MLOps | Mac ✅ |
| 32 | Gradio LLM demo | UI, Ollama | Mac ✅ |
| 33 | Dockerized ML pipeline | DevOps | Mac ✅ |
| 34 | VAE for MNIST generation | Generative | MPS ✅ |
| 35 | DCGAN face generation | GANs | Cloud 🌐 |

## 🔴 Advanced Projects

| # | Project | Skills | Mac HW |
|---|---|---|---|
| 36 | GPT from scratch (RoPE+SwiGLU) | LLMs | MPS ✅ |
| 37 | LoRA fine-tune on Mac (1.7B) | PEFT | MPS ✅ |
| 38 | Full local RAG with Ollama | RAG, agents | Mac ✅ |
| 39 | Multi-agent system (LangGraph) | Agents | Mac ✅ |
| 40 | DDPM from scratch | Diffusion | MPS ✅ |
| 41 | SDXL image generation UI | Diffusion | MPS ✅ |
| 42 | ControlNet-guided generation | Conditional gen | Cloud 🌐 |
| 43 | ViT from scratch | CV, attention | MPS ✅ |
| 44 | CLIP image search over photo library | Vision-language | Mac ✅ |
| 45 | PPO RL agent (LunarLander) | RL | CPU ✅ |
| 46 | AlphaZero Connect Four | RL, MCTS | MPS ✅ |
| 47 | Whisper transcription pipeline | Audio, Whisper | MPS ✅ |
| 48 | Kokoro TTS narrator | Audio gen | Mac ✅ |
| 49 | NeRF 3D room reconstruction | 3D CV | MPS ✅ |
| 50 | llama.cpp API server | LLM serving | Mac ✅ |
| 51 | Feature store implementation | MLOps, data eng | Mac ✅ |
| 52 | A/B testing framework for ML | Statistics | Mac ✅ |
| 53 | Cloud GPU training pipeline | Distributed | Cloud 🌐 |
| 54 | Podcast search engine | NLP, audio, RAG | Mac ✅ |
| 55 | Knowledge graph + RAG (Neo4j) | Graphs, retrieval | Mac ✅ |

## 🟣 Expert Projects

| # | Project | Skills | HW |
|---|---|---|---|
| 56 | LLM pretraining (1B params) | Pretraining | Cloud 🌐 |
| 57 | RLHF pipeline from scratch | Reward modeling | Cloud 🌐 |
| 58 | DPO fine-tuning pipeline | Alignment | Cloud 🌐 |
| 59 | Custom tokenizer + LLM vocab | Tokenization | CPU ✅ |
| 60 | Mixture-of-Experts model | Architecture | Cloud 🌐 |
| 61 | Speculative decoding on Mac | Inference | Mac ✅ |
| 62 | MLX custom model port | Apple Silicon | Mac ✅ |
| 63 | Multimodal LLM (LLaVA-style) | Multimodal | Cloud 🌐 |
| 64 | Offline RL on D4RL | Offline RL | Cloud 🌐 |
| 65 | Mechanistic interpretability | AI safety | Mac ✅ |
| 66 | Adversarial robustness study | AI safety | Mac ✅ |
| 67 | MLX kernel optimization | Apple Silicon | Mac ✅ |
| 68 | Protein structure prediction | Scientific AI | Cloud 🌐 |
| 69 | Neural architecture search | AutoML | Cloud 🌐 |
| 70 | Production ML monitoring | MLOps | Mac/Cloud |

## ⚫ Research Projects

| # | Project | HW |
|---|---|---|
| 71 | Reproduce DDPM from paper | MPS ✅ |
| 72 | Reproduce CLIP from paper | Cloud 🌐 |
| 73 | Novel attention mechanism ablation | MPS/Cloud |
| 74 | New PEFT method for small models | Mac ✅ |
| 75 | Benchmark of local LLM inference on Mac | Mac ✅ |
| 76 | Training efficiency study | Cloud 🌐 |
| 77 | Submit paper to workshop | — |

## 🚀 Startup / Portfolio Projects

| # | Project | Description |
|---|---|---|
| 78 | AI writing assistant (local) | Ollama + Mac, zero API cost |
| 79 | Code review bot | LLM + GitHub Actions |
| 80 | Document intelligence platform | RAG + OCR on Mac |
| 81 | AI customer support | Agents + knowledge base |
| 82 | Medical image analysis tool | CV + DICOM on Mac |
| 83 | Personal AI tutor | LLM + spaced repetition |
| 84 | Legal document summarizer | NLP + RAG |
| 85 | Real-time object detection iOS | CoreML + YOLO |
| 86 | AI voice assistant (offline) | Whisper + Ollama + Kokoro |
| 87 | Podcast intelligence system | Whisper + NLP + search |
| 88 | GitHub repo analyzer agent | LLM + tools + vector DB |
| 89 | Language learning app (AI) | LLM + spaced repetition |
| 90 | Local photo intelligence | CLIP + FAISS + LLaVA |

---

# Master Resources

## 📚 Essential Books

| Book | Author | Level |
|---|---|---|
| *Introduction to Linear Algebra* | Gilbert Strang | Beginner |
| *Calculus* | James Stewart | Beginner |
| *Think Bayes* | Allen Downey | Beginner |
| *All of Statistics* | Wasserman | Intermediate |
| *Convex Optimization* | Boyd & Vandenberghe | Advanced |
| *Hands-On ML with Scikit-Learn & PyTorch* | Aurélien Géron | Intermediate |
| *Deep Learning* | Goodfellow, Bengio, Courville | Intermediate |
| *Dive into Deep Learning* | Zhang et al. | Intermediate |
| *Natural Language Processing with Transformers* | Tunstall et al. | Intermediate |
| *LLMs from Scratch* | Sebastian Raschka | Intermediate |
| *Reinforcement Learning: Introduction* | Sutton & Barto | All levels |
| *Clean Code* | Robert C. Martin | Beginner |
| *The Pragmatic Programmer* | Hunt & Thomas | Intermediate |

## 🎓 Best Courses

| Course | Provider | Level |
|---|---|---|
| CS229 Machine Learning | Stanford | Intermediate |
| CS231n Computer Vision | Stanford | Advanced |
| CS224N NLP with Deep Learning | Stanford | Advanced |
| CS285 Deep RL | Berkeley | Advanced |
| Practical Deep Learning | fast.ai | All levels |
| Deep Learning Specialization | DeepLearning.AI | Beginner |
| Transformers for NLP | Hugging Face | Intermediate |
| Full Stack Deep Learning | FSDL | Advanced |
| LLM Course | Maxime Labonne (GitHub) | Intermediate |

## 📺 YouTube Channels (Essential)

| Channel | Focus |
|---|---|
| 3Blue1Brown | Math visualization ⭐⭐⭐⭐⭐ |
| Andrej Karpathy | LLMs from scratch ⭐⭐⭐⭐⭐ |
| StatQuest (Josh Starmer) | Statistics/ML ⭐⭐⭐⭐⭐ |
| Yannic Kilcher | Paper explanations ⭐⭐⭐⭐⭐ |
| AI Coffee Break with Letitia | Paper walkthroughs ⭐⭐⭐⭐ |
| Two Minute Papers | Research highlights ⭐⭐⭐⭐ |
| Hugging Face | Tutorials ⭐⭐⭐⭐ |

## 📝 Key Blogs & Newsletters

| Resource | Focus |
|---|---|
| [Lil'Log (Lilian Weng)](https://lilianweng.github.io/) | Deep ML dives |
| [Distill.pub](https://distill.pub/) | Interactive ML explanations |
| [Andrej Karpathy's Blog](http://karpathy.github.io/) | DL intuition |
| [Sebastian Raschka](https://sebastianraschka.com/blog/) | Practical LLMs |
| [Ahead of AI](https://magazine.sebastianraschka.com/) | LLM newsletter |
| [Hugging Face Blog](https://huggingface.co/blog) | Model releases |
| [Anthropic Research](https://www.anthropic.com/research) | Safety + frontier |
| [MLX Blog](https://ml-explore.github.io/mlx/build/html/index.html) | Apple Silicon ML |

---

# Master Libraries Reference

## Core Scientific Stack
| Library | Install | Learn When | Mac Support |
|---|---|---|---|
| **NumPy** | `pip install numpy` | Phase 0 | ✅ Native |
| **SciPy** | `pip install scipy` | Phase 1 | ✅ Native |
| **Pandas** | `pip install pandas` | Phase 2 | ✅ Native |
| **Matplotlib** | `pip install matplotlib` | Phase 2 | ✅ Native |
| **Seaborn** | `pip install seaborn` | Phase 2 | ✅ Native |
| **Plotly** | `pip install plotly` | Phase 2 | ✅ Native |
| **Polars** | `pip install polars` | Phase 2 | ✅ Native |
| **Scikit-learn** | `pip install scikit-learn` | Phase 3 | ✅ Native |

## ML Libraries
| Library | Install | Mac Support |
|---|---|---|
| **XGBoost** | `pip install xgboost` | ✅ Apple Silicon native |
| **LightGBM** | `pip install lightgbm` | ✅ Native |
| **CatBoost** | `pip install catboost` | ✅ Native |
| **SHAP** | `pip install shap` | ✅ Native |
| **Optuna** | `pip install optuna` | ✅ Native |

## Deep Learning
| Library | Install | Mac Support |
|---|---|---|
| **PyTorch** | `pip install torch` | ✅ MPS (Metal) |
| **TorchVision** | `pip install torchvision` | ✅ MPS |
| **Lightning** | `pip install lightning` | ✅ MPS |
| **TensorFlow** | `pip install tensorflow-macos tensorflow-metal` | ✅ Metal |

## Computer Vision
| Library | Install | Mac Support |
|---|---|---|
| **OpenCV** | `pip install opencv-python` | ✅ Native |
| **Pillow** | `pip install Pillow` | ✅ Native |
| **Ultralytics** | `pip install ultralytics` | ✅ MPS |
| **timm** | `pip install timm` | ✅ MPS |
| **CLIP** | `pip install git+https://github.com/openai/CLIP` | ✅ MPS |
| **albumentations** | `pip install albumentations` | ✅ Native |
| **nerfstudio** | `pip install nerfstudio` | ✅ MPS |

## NLP & LLMs
| Library | Install | Mac Support |
|---|---|---|
| **transformers** | `pip install transformers` | ✅ MPS |
| **datasets** | `pip install datasets` | ✅ Native |
| **tokenizers** | `pip install tokenizers` | ✅ Native |
| **sentence-transformers** | `pip install sentence-transformers` | ✅ MPS |
| **tiktoken** | `pip install tiktoken` | ✅ Native |
| **accelerate** | `pip install accelerate` | ✅ MPS |
| **peft** | `pip install peft` | ✅ MPS |
| **trl** | `pip install trl` | ✅ MPS |
| **bitsandbytes** | `pip install bitsandbytes` | ❌ CUDA only → cloud |
| **mlx-lm** | `pip install mlx mlx-lm` | ✅ Apple Silicon only |
| **ollama** | `pip install ollama` + brew | ✅ Apple Silicon optimized |

## Agents & Orchestration
| Library | Install | Mac Support |
|---|---|---|
| **langchain** | `pip install langchain langchain-community` | ✅ Native |
| **langgraph** | `pip install langgraph` | ✅ Native |
| **llama-index** | `pip install llama-index` | ✅ Native |
| **duckduckgo-search** | `pip install duckduckgo-search` | ✅ Native |

## Production & MLOps
| Library | Install | Mac Support |
|---|---|---|
| **FastAPI** | `pip install fastapi uvicorn` | ✅ Native |
| **Gradio** | `pip install gradio` | ✅ Native |
| **Streamlit** | `pip install streamlit` | ✅ Native |
| **wandb** | `pip install wandb` | ✅ Native |
| **mlflow** | `pip install mlflow` | ✅ Native |
| **Docker** | `brew install --cask docker` | ✅ Mac Docker Desktop |

## AI Systems
| Library | Install | Mac Support |
|---|---|---|
| **faiss-cpu** | `pip install faiss-cpu` | ✅ Native (no GPU needed) |
| **chromadb** | `pip install chromadb` | ✅ Native |
| **qdrant-client** | `pip install qdrant-client` | ✅ Native |
| **pinecone** | `pip install pinecone-client` | ✅ Cloud |

## Generative AI
| Library | Install | Mac Support |
|---|---|---|
| **diffusers** | `pip install diffusers` | ✅ MPS |
| **whisper** | `pip install openai-whisper` | ✅ MPS |
| **kokoro-onnx** | `pip install kokoro-onnx` | ✅ Native |
| **llama.cpp** | `brew install llama.cpp` | ✅ Metal (fast!) |

## Apple Silicon Specific
| Library | Install | Purpose |
|---|---|---|
| **mlx** | `pip install mlx` | Apple's ML framework |
| **mlx-lm** | `pip install mlx-lm` | LLM inference |
| **coremltools** | `pip install coremltools` | Convert models to CoreML |
| **asitop** | `pip install asitop` | GPU/CPU monitor (like nvtop) |

---

# Career Paths

## 🎯 ML Engineer

```
Must-Haves:
✓ Phases 0-4 complete
✓ Phase 5 or 6 (specialization)
✓ Phase 10 (MLOps)
✓ 3-5 portfolio projects shipped
✓ Public GitHub with real projects

Interview Prep:
- LeetCode: 100+ medium problems (Python)
- ML fundamentals depth > breadth
- System design: ML system design
- Coding: implement ML algorithms from scratch

Mac-Specific Portfolio Edge:
- Show you can do edge AI (CoreML conversion)
- Local LLM deployment expertise
- Apple Silicon optimization (MLX)
```

## 🔬 AI Research Engineer

```
Must-Haves:
✓ Phases 0-7 complete
✓ 3+ paper reproductions
✓ 1+ novel contribution or ablation
✓ Deep expertise in one area

Differentiators:
✓ Published paper or strong preprint
✓ Open-source contribution to major repo
✓ Research internship
```

## 🚀 AI Startup Founder

```
Mac Advantage:
- Develop and demo products locally (no cloud costs during dev)
- Ship fast with Ollama + Gradio for prototypes
- CoreML = iOS/macOS app integration

Must-Haves:
✓ Phases 0-7 complete
✓ Shipped 2+ complete products
✓ Understand API costs and model hosting economics
✓ Product sense + customer interviews
```

---

## ⏱️ Final Timeline Summary

```
Year 1 (Foundation):
├── Q1: Phase 0 (Python, Git, Mac Terminal) + Phase 1 start (Math)
├── Q2: Phase 1 complete (Math) + Phase 2 (Scientific Python)
├── Q3: Phase 3 (Classical ML) + Phase 4 start (Deep Learning)
└── Q4: Phase 4 complete + Phase 5 or 6 start

Year 2 (Core AI):
├── Q1: Phase 5 (CV) or Phase 6 (NLP)
├── Q2: The other of Phase 5/6 + Phase 7 start (LLMs)
├── Q3: Phase 7 complete + Phase 10 (MLOps)
└── Q4: Phase 8 (Generative AI) or Phase 9 (RL)

Year 3 (Advanced):
├── Q1: Phase 11 (AI Systems) + remaining phases
├── Q2: Phase 12 (Research) — papers, reproduction
└── Q3-Q4: Phase 13 (Specialization) + portfolio projects

Year 4 (Frontier):
└── Continuous research, publication, open-source, career growth
```

---

## Mac-Specific Cloud GPU Workflow

```bash
# When you need a cloud GPU (Phases 7-11 training):

# 1. Set up on RunPod / Lambda Labs (UI-based, easy)
# 2. Launch instance with PyTorch image (RTX 4090 or A100)
# 3. Connect via VS Code Remote SSH:
#    Cmd+Shift+P → Remote-SSH: Add New SSH Host
#    ssh user@IP_ADDRESS
# 4. Develop locally, push to GitHub, pull on cloud
# 5. Run training, monitor with W&B (syncs automatically)
# 6. Download results / model weights with scp:
scp user@IP:/workspace/model.pt ./local_models/
# 7. Terminate instance when done (don't forget!)

# Cost estimate for Phase 7 (LLM fine-tuning):
# QLoRA 7B: ~2-4 hours on RTX 4090 = $0.60-$1.20 on Vast.ai
# Total for all cloud GPU work in roadmap: ~$50-200
```

---

## 🎯 The Most Important Advice

1. **Your Mac is enough to start.** Don't wait for better hardware — the first 6 phases are 100% doable on any Mac.
2. **Ollama is your best friend.** Run LLMs locally, free, forever. No API keys.
3. **Ship projects.** One deployed project teaches more than 10 finished notebooks.
4. **Implement before using.** Build backprop, then use autograd.
5. **Read papers weekly.** Even when confused, consistency compounds.
6. **Learn in public.** Write, share, engage. The feedback accelerates growth.
7. **Go deep on one thing.** Knowing transformers deeply > knowing everything shallowly.
8. **The math is worth it.** Every hour of linear algebra pays off 10x when reading papers.
9. **Use `num_workers=0` on MPS.** You will save hours of debugging MPS DataLoader issues.
10. **Cloud GPUs are cheap.** $20 buys you enough A100 time to fine-tune a 7B model.

---

> *"The best AI engineers I know don't have the best hardware. They have the best habits."*
>
> **Now close this document and go write some code.**

---

## 📄 License

MIT License — share freely, attribute kindly.

## 🤝 Contributing

Found an error or a better Mac-specific resource? PRs welcome.

---

*Platform: macOS (Apple Silicon & Intel) | Last updated: 2026*
*Built for developers who ship real things on their MacBooks* 🍎
