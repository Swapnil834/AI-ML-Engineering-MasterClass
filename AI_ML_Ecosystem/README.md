# AI/ML Ecosystem: 28 Introductory Jupyter Notebooks

A beginner-friendly tour of the Python AI/ML ecosystem for **undergraduate computer-science students who know basic Python but have no machine-learning background**. Each of the 28 notebooks introduces **one library or tool**, explains what it is and why it exists, and then lets you *use it* with small, runnable examples, a mini project, exercises with hidden solutions, and a summary.

> **Honesty first.** The notebooks were written and **executed on a CPU-only Linux sandbox** (Python 3.13, no GPU, restricted internet). Everything that *could* be executed there was executed and passed. A few parts **could not** be validated there (Hugging Face model downloads, NLTK data downloads, GPU/CUDA/TensorRT, Weights & Biases online features). Those parts are clearly labelled inside the notebooks and listed in [What could not be validated](#what-could-not-be-validated). The notebooks were **not** run inside Google Colab itself. See [VALIDATION_REPORT.md](VALIDATION_REPORT.md) for the full per-notebook record.

---

## Contents

1. [How the notebooks are organised](#how-the-notebooks-are-organised)
2. [Folder structure](#folder-structure)
3. [What is in each notebook](#what-is-in-each-notebook)
4. [Installation](#installation)
5. [Opening the notebooks in Google Colab](#opening-the-notebooks-in-google-colab)
6. [Learning roadmap](#learning-roadmap)
7. [Library comparison guides](#library-comparison-guides)
8. [Principles used in these notebooks](#principles-used-in-these-notebooks)
9. [What could not be validated](#what-could-not-be-validated)
10. [Troubleshooting](#troubleshooting)

---

## How the notebooks are organised

Every notebook follows the **same nine sections**, so once you have read one you know where to find things in all of them:

| # | Section | What you get |
|---|---|---|
| 1 | **Introduction** | What the tool is, why it exists, what problem it solves, where it fits, real-world examples, an analogy |
| 2 | **Understanding Its Architecture** | A text diagram and tables showing how the pieces fit together |
| 3 | **Installation and Setup** | The `pip install` cell, plus GPU/CPU notes where relevant |
| 4 | **Core Concepts** | A glossary of the key terms |
| 5 | **Hands-on Coding** | Numbered examples: *objective -> commented code -> "what happened?" explanation* |
| 6 | **Mini Practical Project** | A 15-30 minute project with honest notes about the data and its limits |
| 7 | **Integration with Other Libraries** | How the tool connects to the rest of the ecosystem, with a small demo |
| 8 | **Practice Exercises** | 5 exercises (beginner, intermediate, application-oriented) |
| 9 | **Summary and Key Takeaways** | Key APIs, when to use / not to use the tool, and the comparison tables |

**Exercise solutions** are hidden in a collapsible `<details>` block in the last cell of every notebook, so you can try first.

---

## Folder structure

```text
AI_ML_Ecosystem/
|-- README.md
|-- VALIDATION_REPORT.md                 <- per-notebook validation record
|-- requirements.txt                     <- unpinned package list
|-- requirements-tested-versions.txt     <- exact versions used during validation
|
|-- 01_Data_Handling_and_Numerical_Computing/
|   |-- 01_NumPy_Introduction.ipynb
|   |-- 02_Pandas_Introduction.ipynb
|   `-- 03_SciPy_Introduction.ipynb
|-- 02_Data_Visualization/
|   |-- 01_Matplotlib_Introduction.ipynb
|   |-- 02_Seaborn_Introduction.ipynb
|   `-- 03_Plotly_Introduction.ipynb
|-- 03_Traditional_Machine_Learning/
|   |-- 01_Scikit_Learn_Introduction.ipynb
|   |-- 02_XGBoost_Introduction.ipynb
|   |-- 03_LightGBM_Introduction.ipynb
|   |-- 04_CatBoost_Introduction.ipynb
|   `-- 05_Statsmodels_Introduction.ipynb
|-- 04_Deep_Learning/
|   |-- 01_PyTorch_Introduction.ipynb
|   |-- 02_TensorFlow_Introduction.ipynb
|   `-- 03_Keras_Introduction.ipynb
|-- 05_NLP_and_Generative_AI/
|   |-- 01_NLTK_Introduction.ipynb
|   |-- 02_SpaCy_Introduction.ipynb
|   |-- 03_HuggingFace_Transformers_Introduction.ipynb
|   |-- 04_Tokenization_Introduction.ipynb
|   |-- 05_Sentence_Transformers_Introduction.ipynb
|   `-- 06_LLM_and_RAG_Orchestration_Introduction.ipynb
|-- 06_Computer_Vision/
|   |-- 01_OpenCV_Introduction.ipynb
|   `-- 02_Torchvision_Introduction.ipynb
|-- 07_Model_Optimization_and_Experiment_Tracking/
|   |-- 01_Optuna_Introduction.ipynb
|   |-- 02_MLflow_Introduction.ipynb
|   `-- 03_Weights_and_Biases_Introduction.ipynb
`-- 08_Hardware_and_Model_Deployment/
    |-- 01_CUDA_and_GPU_Computing_Introduction.ipynb
    |-- 02_ONNX_and_ONNX_Runtime_Introduction.ipynb
    `-- 03_TensorRT_Introduction.ipynb
```

---

## What is in each notebook

"Level" is a rough guide to difficulty. "Needs" says what is required beyond a normal CPU runtime.

### 01 Data Handling and Numerical Computing

| Notebook | Level | What you learn | Mini project |
|---|---|---|---|
| **NumPy** | Beginner | Creating arrays, indexing and slicing, views vs copies, vectorisation vs loops, broadcasting, aggregations, matrix operations, reproducible random numbers | Matrix operations and an image treated as an array |
| **Pandas** | Beginner | Series and DataFrames, inspecting, selecting and filtering, new columns, missing values, grouping, merging, sorting and saving | Analyse and clean a student-performance dataset |
| **SciPy** | Beginner-Intermediate | Probability distributions, t-test, correlation, minimisation, curve fitting, numerical integration, interpolation, linear algebra and distances | Fit a curve and test a difference |

### 02 Data Visualization

| Notebook | Level | What you learn | Mini project |
|---|---|---|---|
| **Matplotlib** | Beginner | Figures and axes, line/scatter/bar/histogram plots, styling, subplots, images and heatmaps, saving figures | Visualise student performance |
| **Seaborn** | Beginner | Histograms/KDE, box and violin plots, scatter with hue, regression lines, category counts, correlation heatmaps, pair plots | Exploratory analysis of the breast-cancer dataset |
| **Plotly** | Beginner | Interactive charts with Plotly Express, faceting and trendlines, animation, 3-D scatter, `graph_objects`, saving and sharing | Interactive explorer for world-development data |

### 03 Traditional Machine Learning

| Notebook | Level | What you learn | Mini project |
|---|---|---|---|
| **Scikit-learn** | Beginner | The fit/predict API, train/test split, regression, clustering, preprocessing and pipelines, confusion matrix, cross-validation, overfitting and tuning | Build a classification model |
| **XGBoost** | Beginner-Intermediate | Gradient-boosted trees, early stopping, learning curves, feature importance, `XGBRegressor`, missing values | Train a boosted model step by step |
| **LightGBM** | Beginner-Intermediate | Histogram-based, leaf-wise boosting; early stopping, `num_leaves`, native categorical features, feature importance | Compare scikit-learn, XGBoost and LightGBM on one task |
| **CatBoost** | Beginner-Intermediate | Native categorical (even text) columns, built-in validation and early stopping, feature importance, `CatBoostRegressor` | One dataset, four libraries |
| **Statsmodels** | Intermediate | Regression summaries with p-values and confidence intervals, the formula API, categorical variables and interactions, residual diagnostics, logistic regression and odds ratios, hypothesis tests, ARIMA forecasting | What drives diabetes progression? |

### 04 Deep Learning

| Notebook | Level | What you learn | Mini project |
|---|---|---|---|
| **PyTorch** | Beginner-Intermediate | Tensors, autograd, gradient descent by hand, `nn.Module`, loss functions and optimizers, training loops | Neural network for handwritten digits |
| **TensorFlow** | Beginner-Intermediate | Tensors, `GradientTape`, `tf.function`, `tf.data`, TensorBoard callback | Classify handwritten digits |
| **Keras** | Beginner | Keras 3 multi-backend design, Sequential/Functional/subclassing, `keras.ops`, compile/fit/evaluate, callbacks | Breast-cancer classification with callbacks |

### 05 NLP and Generative AI

| Notebook | Level | What you learn | Mini project |
|---|---|---|---|
| **NLTK** | Beginner | Tokenising, stemming, lemmatising, n-grams, stop-words, chunking, POS tagging and VADER sentiment | Tiny Naive-Bayes sentiment classifier (*needs NLTK data download*) |
| **spaCy** | Beginner-Intermediate | Pipelines and tokens, named entities, dependency parse, `Matcher`, `EntityRuler`, `nlp.pipe` | Extract facts from short news snippets |
| **Hugging Face Transformers** | Intermediate | Pipelines, model configs and parameter counts, forward pass, attention, text-generation mechanics, a fine-tuning loop, saving/loading | Fine-tune a text classifier end to end |
| **Tokenization** | Beginner-Intermediate | BPE / WordPiece / Unigram, training your own tokenizer, vocabulary size trade-offs | How vocabulary size changes tokenization |
| **Sentence Transformers** | Intermediate | Embeddings, cosine similarity, semantic search, comparison with TF-IDF | Semantic FAQ search engine |
| **LLM and RAG Orchestration** | Intermediate | LangChain (LCEL), LlamaIndex, retrieval-augmented generation, chunking | "Ask the Handbook": RAG from scratch |

### 06 Computer Vision

| Notebook | Level | What you learn | Mini project |
|---|---|---|---|
| **OpenCV** | Beginner | Images as arrays, geometry (crop/resize/rotate), colour spaces, blur/sharpen/edges, thresholding and Otsu, ORB feature matching, file and video I/O | Counting and measuring coins |
| **Torchvision** | Intermediate | Transforms v2, bounding-box-aware transforms, model architectures, IoU and NMS, datasets and DataLoaders, pretrained detection models | CNN on a synthetic shapes dataset |

### 07 Model Optimization and Experiment Tracking

| Notebook | Level | What you learn | Mini project |
|---|---|---|---|
| **Optuna** | Intermediate | Studies and trials, search-space types, TPE vs random search (a fair comparison), pruning, importance plots, storage | Tune a gradient-boosting classifier properly |
| **MLflow** | Intermediate | Tracking runs, autologging, model packaging, registry, aliases | A tracked model comparison with a registered champion |
| **Weights & Biases + TensorBoard** | Intermediate | Offline W&B runs, logging, artifacts, sweeps (explained), TensorBoard logging | Compare three learning rates |

### 08 Hardware and Model Deployment

| Notebook | Level | What you learn | Mini project |
|---|---|---|---|
| **CUDA and GPU computing** | Intermediate | Host/device, kernels, build-vs-hardware, timing GPUs correctly, mixed precision, CPU fallback | Reusable "Should I use the GPU?" benchmark report |
| **ONNX and ONNX Runtime** | Intermediate | Export, parity checks, execution providers, graph optimisation, int8 quantisation, scikit-learn export | Ship a digit classifier as an ONNX package |
| **TensorRT** | Advanced | What TensorRT does, engine build workflow, FP16/INT8, layer fusion (shown on CPU as an analogy) | "Which backend should I deploy?" report |

**Notebooks with parts that need extra resources** (all other notebooks run fully on a normal CPU runtime):

| Notebook | What is optional / needs more | What happens without it |
|---|---|---|
| NLTK | Downloads of NLTK data packages | Cells fall back or skip with a message |
| Transformers, Tokenization, Sentence Transformers, LLM/RAG | Downloading pretrained models from the Hugging Face Hub (free, no account) | Guarded cells skip; offline tiny models and locally trained components keep the notebook runnable |
| Torchvision | Pretrained weights, CIFAR-10 download | Guarded cells skip; the CNN project uses a synthetic dataset |
| CUDA, TensorRT (and ONNX Runtime GPU provider) | An NVIDIA GPU (Colab: *Runtime -> Change runtime type*) | GPU columns are skipped, CPU alternatives run |
| Weights & Biases | An account, **only** for online dashboards and sweeps | Runs in offline mode; no account needed |

---

## Installation

### Option A: Google Colab (nothing to install)

Colab already has most libraries. Each notebook starts with its own `!pip install` cell for anything missing. See [the next section](#opening-the-notebooks-in-google-colab).

### Option B: Your own computer

1. **Install a recent Python 3** (3.10 or newer should work; we executed the notebooks only with Python 3.13, so other versions are untested).
2. **Create a virtual environment** (recommended):

   ```bash
   python -m venv .venv
   source .venv/bin/activate          # Windows: .venv\Scripts\activate
   ```

3. **Install the packages.** Either everything at once (a few GB, because of PyTorch and TensorFlow):

   ```bash
   pip install -r requirements.txt
   ```

   ...or just what you need for one notebook, by running the `!pip install ...` line at the top of that notebook.

   To reproduce the *exact* environment we validated with: `pip install -r requirements-tested-versions.txt`.

4. **One-off downloads for particular notebooks:**

   ```bash
   python -m spacy download en_core_web_sm       # spaCy notebook
   ```

   The NLTK notebook downloads its own data from inside the notebook.

5. **Start Jupyter and open a notebook:**

   ```bash
   jupyter notebook
   ```

**Notes**
- No notebook needs a **paid API key** or an **account**. Models and datasets are free; scikit-learn ships its own small datasets, so most notebooks need **no downloads at all**.
- For a **GPU**, install the CUDA build of PyTorch following pytorch.org, and `onnxruntime-gpu` *instead of* `onnxruntime`. TensorRT must be installed separately (see notebook 08/03).
- On a CPU-only machine, `tensorflow-cpu` is a lighter alternative to `tensorflow`.

---

## Opening the notebooks in Google Colab

There are three ways; the first needs no GitHub account.

### 1. Upload directly (easiest)
1. Go to <https://colab.research.google.com> and sign in with a Google account.
2. Choose **File -> Upload notebook** and pick any `.ipynb` file from this collection.
3. Run the cells from top to bottom (**Runtime -> Run all**, or Shift+Enter cell by cell).

### 2. Via Google Drive
Unzip the collection, upload the folder to Google Drive, double-click a notebook, and choose **Open with -> Google Colaboratory**.

### 3. Via GitHub (enables the "Open in Colab" badges)
Every notebook begins with an **Open in Colab** badge. The badge URL contains the placeholder **`YOUR_USERNAME`**; the badges only work after you:
1. Create a **public GitHub repository** named `AI_ML_Ecosystem` and push this folder to it (branch `main`).
2. Replace `YOUR_USERNAME` in the badge links with your GitHub username. A one-line fix from the root folder:

   ```bash
   # Linux / macOS (GNU sed users: drop the empty '' after -i)
   find . -name "*.ipynb" -exec sed -i '' 's/YOUR_USERNAME/your-github-name/g' {} +
   ```

### Turning on a GPU in Colab (only needed for notebooks 08/01-08/03)
**Runtime -> Change runtime type -> Hardware accelerator -> select a GPU -> Save**, then re-run the notebook from the top. No GPU? Every notebook still runs; GPU-specific cells print a message and skip.

### Colab tips
- Free Colab sessions **reset** when idle; your notebook is kept, but variables and installed packages are not. Use **Runtime -> Restart and run all** to get a clean run.
- If a `pip install` says "restart the runtime", do that, then continue from the next cell.
- The notebooks do not read local files, so nothing needs to be uploaded.

---

## Learning roadmap

You do not have to read the notebooks in folder order. This path builds each idea on the previous one. Plan roughly **40-75 minutes per notebook** (most are about 60; the estimate is shown at the top of each notebook).

| Stage | Notebooks | Goal |
|---|---|---|
| **1. Foundations** | 01/01 NumPy -> 01/02 Pandas -> 02/01 Matplotlib | Handle numbers and tables; draw your first plots |
| **2. See your data** | 02/02 Seaborn -> 02/03 Plotly -> 01/03 SciPy | Explore data statistically and interactively |
| **3. First models** | 03/01 Scikit-learn -> 03/05 Statsmodels | Learn the fit/predict workflow and the difference between prediction and inference |
| **4. Better tabular models** | 03/02 XGBoost -> 03/03 LightGBM -> 03/04 CatBoost | Compare the boosting libraries |
| **5. Deep learning** | 04/01 PyTorch -> 04/02 TensorFlow -> 04/03 Keras | Understand tensors, autograd, training loops, and the framework vs high-level API distinction |
| **6. Language** | 05/01 NLTK -> 05/02 spaCy -> 05/04 Tokenization -> 05/03 Transformers -> 05/05 Sentence Transformers -> 05/06 LLM and RAG | From classic NLP to modern language models and retrieval |
| **7. Vision** | 06/01 OpenCV -> 06/02 Torchvision | Classical vs deep-learning vision |
| **8. Doing it properly** | 07/01 Optuna -> 07/02 MLflow -> 07/03 W&B and TensorBoard | Tune, track and compare experiments |
| **9. Deployment** | 08/01 CUDA -> 08/02 ONNX and ONNX Runtime -> 08/03 TensorRT | Use hardware and ship a model |

**Prerequisites at a glance**
- Notebooks in stages 1-2 need only basic Python.
- From stage 3 on, notebooks assume you have seen **NumPy and Pandas**.
- Stage 5 helps before stages 6-9; the **Torchvision**, **Transformers** and **ONNX** notebooks assume **PyTorch**.
- The **MLflow**, **W&B** and **Optuna** notebooks assume **scikit-learn** (and PyTorch for W&B).
- **TensorRT** assumes you have read **ONNX and ONNX Runtime** and **CUDA** first.

**A shorter path (about 10 hours)** for a first pass: NumPy, Pandas, Matplotlib, Scikit-learn, PyTorch, Transformers, MLflow, ONNX.

---

## Library comparison guides

These notebooks do not treat similar tools as interchangeable. Each one contains a comparison table, repeated in the Summary of every notebook in the group, so you can read them in any order.

| Group | Tools compared | Where |
|---|---|---|
| **A. Tabular ML** | scikit-learn, XGBoost, LightGBM, CatBoost (separate libraries, different strengths) | 03/01-03/04, with a one-dataset comparison in 03/03 and 03/04 |
| **B. Deep-learning frameworks** | PyTorch vs TensorFlow vs Keras (framework vs high-level API; Keras 3 multi-backend; `tf.keras`) | 04/01-04/03 |
| **C. NLP stack** | NLTK, spaCy, Hugging Face Tokenizers, Hugging Face Transformers, Sentence Transformers, LangChain + LlamaIndex | 05/01-05/06 |
| **D. Vision** | OpenCV (classical image processing) vs torchvision (deep-learning vision) | 06/01-06/02 |
| **E. Tracking** | Optuna (search) vs MLflow (tracking + registry) vs Weights & Biases (hosted tracking) vs TensorBoard (visualisation) | 07/01-07/03 |
| **F. Hardware stack** | CUDA, cuDNN, ONNX (format), ONNX Runtime (runtime), TensorRT (optimizer), with CPU vs GPU comparisons and CPU fallbacks | 08/01-08/03 |

---

## Principles used in these notebooks

- **No fabricated outputs.** The shipped notebooks contain **no stored outputs**: when you run a cell you see its *real* output. The explanations after each cell describe what the code *does*; where we quote a number, it is labelled "**in our run**" and comes from an actual execution. Your numbers may differ slightly (different library versions, random seeds, CPUs). Timing numbers especially depend on your hardware.
- **Honest about data.** When a dataset is synthetic or tiny, the notebook says so, and does not draw large conclusions from small samples. Mini projects point out where results are within statistical noise.
- **Expected vs actual.** Cells that could not run in our environment are labelled *"not executed in the authoring sandbox"*. If such a cell describes what you would typically see, it does so qualitatively, never as a measured result.
- **Free and offline-friendly.** No paid API keys, no accounts, no local files. Data comes from libraries (scikit-learn datasets, generated data) or free downloads. Fallbacks exist wherever a download might be blocked.
- **Modern APIs.** Notebooks use current, non-deprecated interfaces for the versions listed in `requirements-tested-versions.txt`. Fast-moving libraries (transformers, keras, mlflow, langchain) change their APIs: if something breaks, compare your version with that file.
- **CPU first.** Everything works on a CPU; GPU use is optional and always has a CPU alternative.

---

## What could not be validated

The notebooks were validated by **executing each one top to bottom** (including the exercise solutions) in a CPU-only sandbox with restricted internet access. The following parts **were not executed** and should be considered **unvalidated**; each is guarded or labelled in the notebook:

| Area | Notebooks | What was not run, and why |
|---|---|---|
| **Hugging Face Hub downloads** | 05/03, 05/04, 05/05, 05/06 | Pretrained models, `pipeline(...)` with real checkpoints, `AutoTokenizer.from_pretrained('bert-base-uncased')`, Sentence-Transformers real models and `CrossEncoder`, the optional small real LLM and real embeddings in the RAG notebook. The Hub was unreachable (HTTP 403). *Offline replacements (tiny randomly-initialised models, locally trained tokenizers, hashing embeddings, stub LLMs) were executed instead.* |
| **NLTK data** | 05/01 | Data-dependent cells (`punkt`, `stopwords`, `wordnet`, POS tagger, VADER) because the data downloads were blocked. The fallback paths were executed. |
| **Torchvision downloads** | 06/02 | Pretrained weights, CIFAR-10 download and the pretrained detector (the PyTorch download server was blocked). The synthetic-data CNN project, transforms, boxes, NMS and ONNX export were executed. |
| **GPU / CUDA / TensorRT** | 08/01, 08/02, 08/03 (plus GPU notes elsewhere) | **Every GPU measurement**, the CUDA/TensorRT execution providers, TensorRT engine building and `trtexec`: no NVIDIA GPU and no TensorRT in the sandbox. The CPU paths and fallback logic **were** executed. The TensorRT API code is written from the documentation and is **untested**. |
| **Weights & Biases online features** | 07/03 | The online dashboard, sweeps, reports and `wandb sync` (they need an account). Offline runs were executed. |
| **Web interfaces** | 07/02, 07/03 | The MLflow UI and the TensorBoard web UI are shown as instructions only; their data were verified by reading it back in Python. |
| **Google Colab itself** | all | The notebooks were run with Jupyter's execution engine (`nbclient`), not inside Colab. Colab-specific behaviour (preinstalled package versions, restart prompts, front-end rendering of interactive figures, Colab-only magics such as `%tensorboard`) was not tested. |
| **Colab badges** | all | The badge links contain the placeholder `YOUR_USERNAME` (see above). |

---

## Troubleshooting

| Problem | What to try |
|---|---|
| `ModuleNotFoundError` | Run the notebook's first `!pip install ...` cell, then restart the runtime/kernel |
| A cell says "not executed in the authoring sandbox" or skips itself | That cell needs a download, a GPU or an account; the notebook explains what you would get and continues with a fallback |
| Hugging Face / NLTK download fails | Check your internet connection or corporate proxy; the notebooks continue with offline fallbacks where possible |
| `CUDA out of memory` or CUDA errors | Reduce the batch size, or select a CPU runtime; every notebook works on a CPU |
| Results differ from the numbers quoted in the text | Small differences are normal (versions, seeds, hardware). Large differences deserve a look at the library version |
| An API error mentioning a deprecated or removed function | Compare your installed version with `requirements-tested-versions.txt` |
| Plotly charts do not appear | Re-run the cell; in some notebook front-ends you may need `pip install nbformat` and a runtime restart |
| `torch.onnx.export` or ONNX Runtime errors | Make sure `onnx`, `onnxruntime`, `onnxscript` are installed; do not install `onnxruntime` and `onnxruntime-gpu` together |

Happy learning!
