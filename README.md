# Machine Learning Bootcamp — 4-Week Roadmap

A practical, beginner-first introduction to Machine Learning (ML), Deep Learning (DL), and Reinforcement Learning (RL).

> **Starting point:** No prior Python or ML experience is assumed. The course begins with programming and the mathematical tools needed to understand ML.
>
> **Important expectation:** Four weeks is enough to build a working foundation, implement several core algorithms, train neural networks, and complete a small project. It is **not** enough to become an expert in every ML/DL/RL subfield. The goal is to leave with sound fundamentals, practical experience, and a clear path for deeper study.

## Course outcomes

By the end of the bootcamp, a committed learner should be able to:

- Write basic Python programs and work comfortably in Jupyter notebooks.
- Load, inspect, clean, transform, and visualize tabular datasets.
- Explain the difference between regression, classification, clustering, and reinforcement learning.
- Build and evaluate classical ML models using `scikit-learn`.
- Explain loss functions, gradient descent, overfitting, regularization, and train/validation/test splits.
- Build and train a small neural network using PyTorch.
- Understand the basic ideas behind CNNs, sequence models, attention/Transformers, and RL.
- Complete a small end-to-end project and communicate its results honestly.

## How to use this repository

1. Read this file first. Set up Python and Jupyter before starting.
2. Complete the weeks in order. Do not skip Week 1 because later material depends on it.
3. Read/watch the linked material, then reproduce the examples yourself. Watching tutorials without coding is not completion.
4. Keep notes in your own words. For every model, be able to explain: **input → model → objective/loss → learning procedure → evaluation**.
5. Submit notebooks and a short README/report for each assignment.

## Four-week roadmap

| Week | Theme | Topics | Expected deliverable |
|---|---|---|---|
| **1** | Programming, maths and scientific Python | Python fundamentals; essential standard library; Jupyter; NumPy; pandas; Matplotlib; descriptive statistics; probability; vectors and matrices; derivatives and gradients (intro) | A clean, exploratory data-analysis notebook using a real dataset, with plots and a short written summary |
| **2** | Data science and classical ML | ML workflow; data cleaning; feature engineering; train/validation/test split; leakage; scaling and encoding; linear and logistic regression; k-NN; decision trees; random forests; SVM intuition; metrics; cross-validation; bias–variance; k-means and hierarchical clustering; PCA intuition | Compare at least 3 models on one classification or regression dataset; perform clustering on a second dataset; explain metrics and errors |
| **3** | Optimization and neural networks | Perceptron; tensors; linear layers; activations; loss functions; forward pass; backpropagation; computational graphs; gradient descent, SGD, mini-batches, momentum and Adam; initialization; regularization; dropout; batch normalization; learning-rate schedules; PyTorch training loop; MLPs; introductory CNNs | Implement linear/logistic regression or a tiny neural network from scratch with NumPy; train an MLP in PyTorch and document experiments |
| **4** | Modern DL, applications and RL | CNNs for image tasks; data augmentation and transfer learning; sequence modelling overview (RNN/LSTM); attention and Transformer intuition; embeddings; validation and generalization; model debugging; RL foundations (MDPs, states, actions, rewards, policies, value functions); Q-learning and a small DQN/PPO demonstration (guided/optional); responsible ML; capstone | End-to-end capstone with a reproducible notebook, baseline, evaluation, error analysis, and presentation |

### Suggested daily rhythm

For a 4-week intensive course, aim for **2–4 focused hours per day** outside meetings. A reasonable split is 30% learning concepts, 50% coding/practice, and 20% reviewing/debugging/writing. If learners have less time, reduce the number of algorithms rather than rushing through every topic.

### Week-by-week detail

#### Week 1 — prerequisites and tools

The complete day-wise syllabus, links, code snippets, exercises, and deliverables are in **[WEEK1.md](WEEK1.md)**. The Week 1 EDA notebook is also preparation for the final capstone, but it is not the capstone itself.

#### Week 2 — data science and classical machine learning

- **Day 1:** What is ML? Supervised vs unsupervised vs reinforcement learning; features, labels, samples; regression vs classification; the end-to-end workflow.
- **Day 2:** Dataset inspection, missing values, duplicates, outliers, categorical variables, encoding, scaling, train/validation/test split, data leakage.
- **Day 3:** Linear regression, least squares, residuals, MAE/MSE/RMSE/R²; implement simple linear regression with NumPy, then use scikit-learn.
- **Day 4:** Logistic regression, sigmoid, decision threshold, confusion matrix, precision, recall, F1, ROC-AUC; class imbalance.
- **Day 5:** k-NN, decision trees, random forests, and SVM intuition; compare models and understand hyperparameters.
- **Day 6:** Unsupervised learning: k-means, choosing/understanding k, inertia and silhouette intuition; hierarchical clustering; PCA as dimensionality reduction.
- **Day 7:** Mini-project and review. Build a reproducible pipeline; compare a baseline with improved models; explain what worked and what did not.

**Week 2 minimum standard:** learners should know why a model is being used, how data is split, what its metric means, and how to detect obvious overfitting or leakage. They do not need to derive every algorithm fully in one week.

#### Week 3 — optimization and deep learning foundations

- **Day 1:** Linear models as computational graphs; vectors, matrices, tensors; model parameters; loss/objective functions.
- **Day 2:** Derivatives, partial derivatives, chain rule, gradients; gradient descent; learning rate; batch, stochastic, and mini-batch updates.
- **Day 3:** Perceptron and multilayer perceptron (MLP); activations (ReLU, sigmoid, tanh, softmax); forward propagation.
- **Day 4:** Backpropagation and computational graphs; implement a tiny network or logistic regression gradient manually/with NumPy; gradient checking by finite differences.
- **Day 5:** PyTorch tensors, autograd, `nn.Module`, loss functions, optimizers, datasets and dataloaders.
- **Day 6:** Training loop; validation; overfitting; L1/L2 regularization, dropout, batch normalization, initialization, learning-rate schedules, early stopping.
- **Day 7:** Train an MLP on a tabular or small image dataset; run controlled experiments and report results.

#### Week 4 — deep learning applications, modern architectures and RL

- **Day 1:** CNNs: kernels, channels, padding, stride, pooling, feature maps; train a small image classifier.
- **Day 2:** Data augmentation, transfer learning, fine-tuning, class-wise evaluation and error analysis.
- **Day 3:** Sequential data: tokenization/embeddings; RNN and LSTM motivation; limitations of recurrent processing.
- **Day 4:** Attention and Transformer intuition: queries, keys, values, self-attention, positional information; use a pretrained model at a high level.
- **Day 5:** RL: agent/environment, state, action, reward, return, policy, value function, Markov Decision Process, exploration vs exploitation.
- **Day 6:** Tabular Q-learning; understand the Bellman update; optional guided DQN or PPO demo. RL implementation is optional if the group is behind on DL foundations.
- **Day 7:** Finalize the capstone, run the untouched test set once, perform error analysis, prepare a short presentation, and complete peer review.

## Final capstone project — required

The bootcamp ends with an **end-to-end, team or individual ML project**. The aim is not to build the most complicated model; it is to demonstrate that you can take a problem from raw data to a defensible result. Start exploring data in Week 1, choose the problem by the end of Week 2, build a baseline in Week 3, and finish the project in Week 4.

### Project format

- **Team size:** 2–4 learners (individual projects are also acceptable).
- **Scope:** one clearly defined prediction or pattern-discovery task using a public dataset.
- **Required models:** a simple baseline plus at least two meaningful model approaches. For a supervised project, compare at least one classical ML model with another model; a small neural network is encouraged if it is appropriate for the data.
- **Required analysis:** data cleaning, exploratory analysis, correct train/validation/test methodology, suitable metrics, error analysis, and limitations.
- **Compute:** choose a dataset and model that can be trained on an ordinary laptop or free notebook environment. Do not make a large Transformer or DQN mandatory.

### Choose one project track

Pick one track and get the mentor's approval before substantial modelling. These are examples, not restrictions:

| Track | Example problem | Possible methods |
|---|---|---|
| **Classification** | Predict a category from tabular or image data (e.g. species classification with Iris/Penguins, or a suitable public image dataset) | Logistic regression, k-NN, decision tree/random forest, small MLP or CNN |
| **Regression** | Predict a continuous quantity (e.g. bike rental demand using the UCI Bike Sharing dataset) | Mean/linear baseline, linear regression, random forest, gradient boosting, optional MLP |
| **Clustering / exploration** | Discover groups in a dataset when labels are absent or deliberately not used | k-means, hierarchical clustering, PCA for visualization; assess cluster quality and interpretability |
| **Text / image extension** | A small sentiment/topic or image classification task using a manageable public dataset | TF-IDF + logistic regression, or transfer learning with a small pretrained model |

Useful dataset sources: [UCI Machine Learning Repository](https://archive.ics.uci.edu/), [Kaggle Datasets](https://www.kaggle.com/datasets), [OpenML](https://www.openml.org/), and [scikit-learn toy datasets](https://scikit-learn.org/stable/datasets/toy_dataset.html). Check the dataset's license, documentation, target definition, size, and suitability before committing. Avoid datasets containing personal or sensitive information.

### Required project workflow

1. **Problem definition:** State the question, intended user/context, target (if supervised), and what success means.
2. **Dataset audit:** Cite the source; describe rows, features, target, data types, missingness, class balance (if relevant), and limitations.
3. **Exploratory data analysis:** Visualize distributions and relationships. Write observations before modelling.
4. **Data splitting:** Create train, validation, and test sets before fitting preprocessing or selecting features. Use stratification for classification when appropriate. For time-dependent data, use a time-aware split rather than random shuffling.
5. **Baseline:** Establish a simple reference (e.g. majority class, mean predictor, or linear/logistic model).
6. **Model development:** Train at least two suitable approaches. Use pipelines for preprocessing; tune only with training/validation data or cross-validation.
7. **Final evaluation:** Select the approach using validation results, then evaluate on the test set once. Report metrics appropriate to the task, not accuracy alone.
8. **Error and interpretation analysis:** Inspect misclassified examples or large residuals; identify where the model performs poorly and plausible reasons. For clustering, explain the clusters and the limits of the chosen validation measure.
9. **Conclusion:** State what worked, what did not, limitations, ethical concerns, and concrete next experiments. Do not claim real-world readiness from a small educational experiment.

### Suggested timeline

| When | Capstone milestone |
|---|---|
| **Week 1** | Complete EDA practice; learn how to inspect and visualize data. No final model required. |
| **Week 2** | Select dataset and task; submit a one-page proposal; create a clean baseline using classical ML. |
| **Week 3** | Improve the baseline; learn optimization and neural networks; run one controlled experiment with an MLP if suitable. |
| **Week 4** | Final model comparison, test evaluation, error analysis, reproducibility checks, report, and presentation. |

### GitHub submission structure

Keep the repository organized and make it possible for another student to reproduce your work:

```text
capstone-project/
├── README.md                 # Problem, dataset, results, how to run
├── requirements.txt          # Python dependencies
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_baseline.ipynb
│   └── 03_model_comparison.ipynb
├── src/                      # Reusable code, if applicable
├── reports/
│   ├── final_report.pdf      # Or final_report.md
│   └── figures/
└── .gitignore
```

Do not upload large raw datasets, credentials, private data, or huge model checkpoints. Include a download link/instructions and a small data-preparation script where possible. Ensure notebooks run from top to bottom in a fresh environment.

### Final deliverables and evaluation rubric

Each team submits: (1) GitHub repository, (2) reproducible notebooks/code, (3) concise report (approximately 3–5 pages), and (4) a 5–8 minute presentation/demo. The report must explain the problem, data, methods, model comparison, metrics, error analysis, limitations, and next steps.

| Component | Weight | What is assessed |
|---|---:|---|
| Problem framing and data understanding | 15% | Clear question, sound EDA, dataset understanding |
| Preprocessing and experimental design | 20% | Correct splits, no leakage, justified transformations |
| Modelling and comparison | 25% | Baseline, suitable models, justified choices and tuning |
| Evaluation and error analysis | 20% | Appropriate metrics, failure analysis, honest interpretation |
| Reproducibility and code quality | 10% | Clear structure, instructions, runnable code |
| Communication | 10% | Clear report and presentation; limitations acknowledged |

**What counts as a successful project:** a modest model with a correct experimental setup, meaningful comparison, and honest analysis. A high score obtained through leakage, repeated test-set tuning, or unexplained code is not a successful project.

**Optional stretch goals:** deploy a simple demo (e.g. Streamlit), add model interpretability (e.g. permutation importance), compare transfer learning, or implement a small tabular Q-learning agent. These are optional; do not sacrifice the required evaluation and report to add them.

---

## Setup: Python and Jupyter

### 1. Install Python

Install a current stable Python 3 release from [python.org](https://www.python.org/downloads/). On Windows, enable **“Add Python to PATH”** in the installer if that option is shown.

Verify installation in a terminal (Command Prompt/PowerShell on Windows):

```bash
python --version
python -m pip --version
```

If `python` is not recognized on Windows, try `py --version`. Use the same launcher (`py -m pip`) in the commands below if needed.

### 2. Create a project folder and virtual environment (recommended)

```bash
mkdir ml-bootcamp
cd ml-bootcamp
python -m venv .venv
```

Activate it:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# Windows Command Prompt
.venv\Scripts\activate.bat

# macOS / Linux
source .venv/bin/activate
```

If PowerShell blocks activation, use Command Prompt or follow Microsoft's execution-policy guidance; do not randomly change system security settings.

### 3. Install Jupyter and the Week 1 libraries

```bash
python -m pip install --upgrade pip
python -m pip install jupyterlab notebook numpy pandas matplotlib seaborn scikit-learn scipy
```

Launch JupyterLab:

```bash
jupyter lab
```

Or launch the classic Notebook interface:

```bash
jupyter notebook
```

A browser tab should open. Create a Python 3 notebook and run:

```python
import sys
print(sys.version)

import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

print("NumPy:", np.__version__)
print("pandas:", pd.__version__)
```

If the imports work, the basic setup is ready. Stop the local Jupyter server with `Ctrl+C` in the terminal when finished.

**Alternative:** If you already use Anaconda/Miniconda, create and activate a conda environment, then install the same packages using conda (prefer the `conda-forge` channel where appropriate). Do not mix several Python installations without understanding which interpreter your notebook kernel is using.

### 4. Basic GitHub workflow

- Create a GitHub account and install [Git](https://git-scm.com/downloads).
- Clone the course repository or download it.
- Keep notebooks, datasets (or download instructions), and reports organized.
- Do not commit huge datasets, API keys, passwords, virtual environments, or generated model weights unless explicitly required.
- Restart the notebook and run all cells from top to bottom before submitting. A notebook that only works because of hidden execution state is not reproducible.

Suggested project layout:

```text
project/
├── README.md
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   └── 02_model_experiments.ipynb
├── data/                 # usually keep raw data out of Git; add download instructions
├── src/                  # reusable Python code (later weeks)
└── reports/
    └── results.md
```

## Consolidated learning resources

Use the primary resource for each topic first. Supplementary resources are optional; do not attempt to finish every link.

### Week 1 — Python, maths and scientific Python

| Topic | Resource | What to study |
|---|---|---|
| Python from zero | [Harvard CS50P](https://cs50.harvard.edu/python/) | Functions, conditionals, loops, exceptions, libraries, unit tests, file I/O, regular expressions, OOP basics. Good for learners new to programming. |
| Python language reference/tutorial | [Official Python tutorial](https://docs.python.org/3/tutorial/) | Sections 3–8: basic syntax, control flow, data structures, modules, input/output, errors. Section 9 classes: introductory exposure only. |
| Standard library | [Python Standard Library](https://docs.python.org/3/library/) | `math`, `statistics`, `random`, `collections`, `pathlib`, `csv`, `json`, `datetime`; know what they do and how to look up functions. No need to read the entire library. |
| Probability and statistics | [Khan Academy — Statistics and Probability](https://www.khanacademy.org/computing/statistics-probability) | Descriptive statistics, distributions, probability rules, conditional probability, independence, random variables, expectation, variance, sampling and confidence intervals (introductory). |
| Linear algebra intuition | [3Blue1Brown — Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) | Vectors, linear combinations, span, basis, matrices as transformations, matrix multiplication, dot products, eigenvectors/eigenvalues (intuition). |
| NumPy | [NumPy absolute beginners](https://numpy.org/doc/stable/user/absolute_beginners.html), [NumPy quickstart](https://numpy.org/doc/stable/user/quickstart.html) | Arrays, shape, dtype, indexing, slicing, boolean masks, broadcasting, vectorization, axis, reductions, matrix operations, random numbers. |
| pandas | [Official getting-started tutorials](https://pandas.pydata.org/docs/getting_started/intro_tutorials/) | DataFrame/Series, read CSV, inspect, select/filter, missing values, derived columns, groupby, merge/concat, summary statistics. |
| Matplotlib | [Official quick start](https://matplotlib.org/stable/users/explain/quick_start.html), [tutorials](https://matplotlib.org/stable/tutorials/index.html) | Figure/Axes, line/scatter/bar/histogram/box plots, labels, legends, subplots, saving figures. |
| Jupyter | [Official installation](https://jupyter.org/install) | Install JupyterLab or Notebook, run cells, restart kernel, Markdown cells, save/export notebooks. |

### Week 2 — data science and classical ML

| Topic | Resource | What to study |
|---|---|---|
| ML concepts and practice | [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) | Framing, datasets, linear/logistic regression, classification, loss, gradient descent, metrics, numerical/categorical data, generalization. |
| Hands-on ML API | [scikit-learn getting started](https://scikit-learn.org/stable/getting_started.html) | Estimators, fit/predict, preprocessing, pipelines, model selection, evaluation. |
| Evaluation practice | [Google MLCC exercises](https://developers.google.com/machine-learning/crash-course/exercises) | Linear regression, gradient descent, classification, precision/recall, ROC-AUC, scaling and encoding. |
| Unsupervised learning | [scikit-learn clustering guide](https://scikit-learn.org/stable/modules/clustering.html), [PCA guide](https://scikit-learn.org/stable/modules/decomposition.html#pca) | k-means, hierarchical clustering, cluster evaluation, PCA. |
| Deeper reference | [An Introduction to Statistical Learning (free book)](https://www.statlearning.com/) | Selected chapters on regression, classification, resampling, tree methods, SVMs and unsupervised learning. Do not try to read the whole book in one week. |

### Week 3 — optimization and deep learning foundations

| Topic | Resource | What to study |
|---|---|---|
| Gradient descent and neural networks | [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course) | Loss, gradient descent, learning rate, neural networks, backpropagation and generalization modules. |
| PyTorch | [PyTorch — Learn the Basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html) | Tensors, datasets/dataloaders, transforms, model building, autograd, optimization, save/load. |
| Neural network intuition | [3Blue1Brown — Neural Networks](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) | Perceptrons, layers, gradient descent and backpropagation intuition. |
| More comprehensive DL text | [Dive into Deep Learning](https://d2l.ai/) | Selected chapters on linear neural networks, MLPs, optimization, CNNs and attention. Use as a reference, not a one-week reading target. |

### Week 4 — deep learning applications and RL

| Topic | Resource | What to study |
|---|---|---|
| CNNs and transfer learning | [PyTorch tutorials](https://docs.pytorch.org/tutorials/) | Image classification, convolution, data augmentation and transfer learning examples. |
| Attention and Transformers | [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/), [Attention Is All You Need](https://arxiv.org/abs/1706.03762) | First read the visual explanation; treat the paper as an optional guided reading. |
| RL foundations | [OpenAI Spinning Up — RL introduction](https://spinningup.openai.com/en/latest/spinningup/rl_intro.html) | MDPs, states, actions, rewards, returns, policies, value functions and Bellman equations. |
| RL algorithms | [OpenAI Spinning Up](https://spinningup.openai.com/en/latest/) | Start with introductory material; inspect VPG/PPO only after understanding the RL vocabulary. |
| RL environments | [Gymnasium documentation](https://gymnasium.farama.org/) | Environment interaction, reset/step loop, observations, actions and rewards. |

## Assessment and submission standards

Every submitted notebook/report should include:

1. **Problem statement:** What are you trying to predict, discover, or optimize?
2. **Data:** Source, number of rows/features, target definition, and any known limitations.
3. **Method:** Preprocessing, model choice, loss/objective, and important hyperparameters.
4. **Evaluation:** Appropriate metrics and a clear explanation of what they mean.
5. **Results:** Tables/plots, not just a single accuracy number.
6. **Error analysis:** A few examples of failure and plausible reasons.
7. **Conclusion:** What did you learn? What would you try next?
8. **Reproducibility:** Fixed random seed where relevant, requirements/environment notes, and instructions to rerun.

## Ground rules

- Never evaluate on the test set repeatedly while tuning. Keep it for final evaluation.
- Never fit preprocessing steps (scalers, imputers, feature selection) on the full dataset before splitting. Fit them on training data only; use pipelines where possible.
- Accuracy can be misleading, especially with imbalanced classes. Choose metrics based on the problem.
- A complicated model is not automatically better than a simple baseline.
- Do not claim a model is useful in the real world based only on a high score on one split.
- Use public datasets responsibly and respect their licenses and privacy constraints.

## After the bootcamp

Choose a direction and spend several weeks going deeper rather than collecting more algorithms:

- **Classical ML / data science:** statistical learning, feature engineering, causal reasoning, experiment design, model interpretability.
- **Deep learning:** optimization, CNNs, Transformers, representation learning, fine-tuning and deployment.
- **RL:** MDPs, dynamic programming, tabular methods, policy gradients, actor–critic, PPO and evaluation.
- **ML engineering:** software engineering, testing, data/version management, deployment, monitoring and reproducibility.

The best next step is to revisit one project, improve it systematically, and explain every modelling decision.
