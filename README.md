# World Models: Interactive Exploration of Latent Imagination in AI

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=flat&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An interactive, educational implementation and conceptual exploration of **World Models**, inspired by the seminal research by David Ha and Jürgen Schmidhuber. This project details how artificial agents can construct a compressed internal representation of their environment, simulate future realities through "latent imagination," and make optimal decisions.

---

## 👥 Team Members

Our project was built and documented by a dedicated team of 6 members:

| Name | Role | Contribution Focus |
| :--- | :--- | :--- |
| **[H J Varsha]** | **Project Lead & Architecture Designer** | Project coordination, notebook structuring, VAE-RNN-Controller integration. |
| **[Karthik H G]** | **Vision Model (V) Engineer** | Variational Autoencoder (VAE) implementation and latent space analysis. |
| **[Maanya R Pavanje]** | **Memory Model (M) Engineer** | Recurrent Neural Network (RNN/LSTM) setup and next-state prediction tuning. |
| **[Manne Chinmayeeshree ]** | **Controller (C) Optimizer** | Action selection policy and reinforcement learning integration. |
| **[Rakesh Ravi Kavale]** | **Interactive UI & Sim Developer** | Designing IPyWidgets widgets and markdown animations inside notebooks. |
| **[Hidayath C S]** | **Documentation & QA Lead** | Code profiling, writing setup guidelines, repository management. |


---

## 📖 Project Description

Unlike traditional reinforcement learning agents that react directly to high-dimensional raw environments (e.g., thousands of raw pixels), a **World Model** simulates reality internally. By creating a compressed cognitive map of the world, the agent can "dream" or "imagine" potential futures to plan its actions without needing to interact continuously with the expensive or risky physical environment.

The system is split into three main components:

1. **V (Vision Model - Variational Autoencoder)**: Compresses raw, high-dimensional observations (like $64 \times 64$ images) into a highly efficient, low-dimensional latent vector ($z$).
2. **M (Memory Model - Recurrent Neural Network)**: Combines the current latent representation ($z_t$) and action ($a_t$) to predict the future latent state ($z_{t+1}$). It acts as the predictive engine of the world.
3. **C (Controller)**: A lightweight, simple neural network that maps the latent state ($z_t$) and memory hidden state ($h_t$) to the optimal action ($a_t$) that maximizes cumulative rewards.

### Core Architecture Flow

```mermaid
graph TD
    Env[External Environment] -->|Raw Observation/Pixels| V[Vision Model: VAE]
    V -->|Latent Representation: z| M[Memory Model: RNN/LSTM]
    M -->|Predicted Future State| C[Controller]
    C -->|Determined Action: a| Env
    M -.->|Imagined Simulation| V
```

---

## 🚀 Setup & Execution Steps

Follow these steps to run the interactive notebooks on your local machine:

### 1. Prerequisites
Make sure you have **Python 3.8+** and **pip** installed.

### 2. Clone the Repository
```bash
git clone https://github.com/hjvarsha2-png/Live_project_World_Model.git
cd Live_project_World_Model
```

### 3. Install Dependencies
Install the required packages, including Jupyter, scientific libraries, and interactive widget components:
```bash
pip install numpy matplotlib jupyter ipywidgets
```

### 4. Enable Jupyter Widgets (Optional/Recommended)
If you are using Jupyter Notebook classic (version < 7), you may need to enable widgets extension:
```bash
jupyter nbextension enable --py widgetsnbextension
```

### 5. Launch the Notebook
Run the Jupyter notebook interface:
```bash
jupyter notebook
```
From the browser page that opens, open either **`WorldModels.ipynb`** (interactive tutorial) or **`LatestWorldModels.ipynb`** (advanced model code).

---

## ✨ Key Features

* **Interactive Latent Simulation**: Real-time interactive state predictions inside the notebook using Jupyter widgets (`ipywidgets`).
* **Clean Architectural Breakdown**: Separated sections for **Vision (V)**, **Memory (M)**, and **Controller (C)** with mathematical intuitions.
* **Modern Cognitive Concepts**: Insightful comparisons showing how World Models differ from standard Language Models (State $\rightarrow$ Next State vs. Word $\rightarrow$ Next Word).
* **Self-Contained Notebooks**: Fully documented step-by-step walkthroughs containing explanations, code blocks, and visualization utilities.
* **Optimized Git Setup**: Pre-configured `.gitignore` to prevent bulky notebook checkpoints and temporary system logs from cluttering your repository.

---

## 🛠️ Technologies Used

* **Python**: Core programming language.
* **Jupyter Notebook**: Interactive computational environment.
* **IPyWidgets**: Interactive user interface sliders and text areas.
* **Markdown & Mermaid**: Clear system documentation and architectural rendering.
