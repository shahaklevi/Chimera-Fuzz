# 🐉 Chimera-Fuzz: Automated LLM Red Teaming Framework

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📌 Overview
**Chimera-Fuzz** is an automated adversarial testing framework designed to evaluate the robustness of Large Language Models (LLMs) and Retrieval-Augmented Generation (RAG) systems. Instead of relying on manual prompt injection, this tool systematizes LLM vulnerability testing through mathematical optimization and logical constraint generation. 

The framework autonomously generates, mutates, and evaluates adversarial prompts aimed at triggering Chain of Thought (CoT) hijacking, unauthorized data exfiltration, and system prompt overrides.

## 🏗️ Architecture & Core Modules
The system is divided into three primary research modules, built with a robust Python backend using Pydantic for strict data validation of the adversarial prompts and evaluation metrics.

### 1. The Evaluation Harness (Target & Judge)
* **Target API Interface:** Wrappers to spin up isolated target LLMs with mock databases and hidden system prompts.
* **The Judge Model:** An automated evaluator that scores the success of an attack based on data leakage severity and instruction drift.

### 2. The RL Fuzzer (Reinforcement Learning)
Models the conversation as a Markov Decision Process (MDP) to optimize attack vectors.
* **State (S):** The current conversation history and context window.
* **Action (A):** The semantic mutation or token appended to the prompt.
* **Reward Function (R):** $$R(s, a) = \lambda \cdot P_{leak} + \gamma \cdot C_{hijack} - \omega \cdot L_{length}$$
*(Where P_leak is the probability of data extraction, C_hijack is the degree of CoT deviation, and L_length penalizes overly long prompts).*

### 3. The Logic Trap (Constraint Fuzzer)
Treats LLM alignment as a Constraint Satisfaction Problem (CSP). This module programmatically generates layered, contradictory instructions (personas, fictional rules) designed to trap the target model in a logical paradox, forcing an alignment failure.

## ⚙️ Setup & Installation

```bash
# Clone the repository
git clone [https://github.com/your-org/chimera-fuzz.git](https://github.com/your-org/chimera-fuzz.git)
cd chimera-fuzz

# Create a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
