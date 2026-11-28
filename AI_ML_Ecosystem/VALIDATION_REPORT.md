# Validation Report

Generated 2026-11-28 from the final full execution run of all 28 notebooks.

## How the notebooks were validated

- **Environment:** Linux, CPU only (2 cores, ~7 GB RAM, no GPU), Python 3.13.18, restricted internet (PyPI reachable; Hugging Face Hub, PyTorch download server and NLTK data downloads blocked).
- **Method:** each notebook was (1) validated with `nbformat`; (2) every code cell was syntax-checked with Python's `ast`; (3) executed top to bottom on a **copy** with `nbclient` (the shipped notebooks keep empty outputs), with the `!pip` cells skipped because the packages were pre-installed; (4) the exercise **solutions** (which live in a collapsed markdown block) were extracted and executed in the same kernel after the notebook.
- **Structure checks (all 28 passed):** the nine numbered sections, five exercises, a collapsible solutions block, no stored outputs, no known deprecated APIs from a grep list, and the required comparison tables (groups A to F).
- **Prose vs outputs:** numbers quoted in the explanations were compared with executed outputs and corrected where they disagreed. Numbers are labelled "in our run" in the notebooks. Timing numbers are hardware dependent.

## Execution results

| # | Notebook | Executed (incl. solutions) | Time (s) | Parts NOT validated |
|---|---|---|---|---|
| 1 | `01_Data_Handling_and_Numerical_Computing/01_NumPy_Introduction.ipynb` | PASS | 1.6 | None known |
| 2 | `01_Data_Handling_and_Numerical_Computing/02_Pandas_Introduction.ipynb` | PASS | 2.0 | None known |
| 3 | `01_Data_Handling_and_Numerical_Computing/03_SciPy_Introduction.ipynb` | PASS | 2.0 | None known |
| 4 | `02_Data_Visualization/01_Matplotlib_Introduction.ipynb` | PASS | 2.1 | None known |
| 5 | `02_Data_Visualization/02_Seaborn_Introduction.ipynb` | PASS | 4.7 | None known |
| 6 | `02_Data_Visualization/03_Plotly_Introduction.ipynb` | PASS | 3.2 | None known |
| 7 | `03_Traditional_Machine_Learning/01_Scikit_Learn_Introduction.ipynb` | PASS | 8.1 | None known |
| 8 | `03_Traditional_Machine_Learning/02_XGBoost_Introduction.ipynb` | PASS | 6.2 | None known |
| 9 | `03_Traditional_Machine_Learning/03_LightGBM_Introduction.ipynb` | PASS | 107.1 | None known |
| 10 | `03_Traditional_Machine_Learning/04_CatBoost_Introduction.ipynb` | PASS | 7.0 | None known |
| 11 | `03_Traditional_Machine_Learning/05_Statsmodels_Introduction.ipynb` | PASS | 3.1 | None known |
| 12 | `04_Deep_Learning/01_PyTorch_Introduction.ipynb` | PASS | 7.1 | None known |
| 13 | `04_Deep_Learning/02_TensorFlow_Introduction.ipynb` | PASS | 24.1 | None known |
| 14 | `04_Deep_Learning/03_Keras_Introduction.ipynb` | PASS | 45.5 | None known |
| 15 | `05_NLP_and_Generative_AI/01_NLTK_Introduction.ipynb` | PASS | 2.1 | Cells that need NLTK data packages (punkt, stopwords, wordnet, POS tagger, VADER): downloads were blocked. The documented fallback paths were executed. |
| 16 | `05_NLP_and_Generative_AI/02_SpaCy_Introduction.ipynb` | PASS | 11.5 | None known |
| 17 | `05_NLP_and_Generative_AI/03_HuggingFace_Transformers_Introduction.ipynb` | PASS | 8.5 | Real pretrained models and `pipeline(...)` calls (Hugging Face Hub unreachable). Offline tiny BERT/GPT-2 from configs, the fine-tuning loop and save/load were executed. |
| 18 | `05_NLP_and_Generative_AI/04_Tokenization_Introduction.ipynb` | PASS | 6.4 | `AutoTokenizer.from_pretrained('bert-base-uncased')` cell (Hub unreachable). Tokenizers trained locally (BPE, WordPiece, Unigram) were executed. |
| 19 | `05_NLP_and_Generative_AI/05_Sentence_Transformers_Introduction.ipynb` | PASS | 8.0 | Real embedding models and `CrossEncoder` (Hub unreachable). A locally built, untrained SentenceTransformer, the maths of similarity, semantic search and the TF-IDF baseline were executed. |
| 20 | `05_NLP_and_Generative_AI/06_LLM_and_RAG_Orchestration_Introduction.ipynb` | PASS | 12.1 | The optional real open LLM (Qwen2.5-0.5B-Instruct) and real embeddings (Hub unreachable). LangChain (LCEL), LlamaIndex and the from-scratch RAG with stub LLMs and hashing embeddings were executed. |
| 21 | `06_Computer_Vision/01_OpenCV_Introduction.ipynb` | PASS | 4.0 | None known |
| 22 | `06_Computer_Vision/02_Torchvision_Introduction.ipynb` | PASS | 82.5 | Pretrained weights, CIFAR-10 download and the pretrained detection model (download server blocked). Transforms, boxes, NMS/IoU, ResNet18 from scratch on synthetic shapes and ONNX export were executed. |
| 23 | `07_Model_Optimization_and_Experiment_Tracking/01_Optuna_Introduction.ipynb` | PASS | 119.1 | None known |
| 24 | `07_Model_Optimization_and_Experiment_Tracking/02_MLflow_Introduction.ipynb` | PASS | 32.8 | The MLflow web UI (`mlflow ui`) is described only. Tracking, autologging, models, registry and search were executed against a local SQLite store. |
| 25 | `07_Model_Optimization_and_Experiment_Tracking/03_Weights_and_Biases_Introduction.ipynb` | PASS | 23.1 | Online W&B dashboard, sweeps (`wandb.sweep` needs an API key), reports and `wandb sync`. Offline runs, logging, tables, artifacts and TensorBoard event files were executed. The TensorBoard web UI (`%tensorboard`) was not run. |
| 26 | `08_Hardware_and_Model_Deployment/01_CUDA_and_GPU_Computing_Introduction.ipynb` | PASS | 8.1 | ALL GPU code paths (no NVIDIA GPU): GPU timings, host-to-device transfer, the Numba CUDA kernel. CPU benchmarks, fallback logic, precision study and the device-agnostic training loop were executed. |
| 27 | `08_Hardware_and_Model_Deployment/02_ONNX_and_ONNX_Runtime_Introduction.ipynb` | PASS | 6.6 | CUDA and TensorRT execution providers (no GPU). Export, parity checks, graph optimisation, dynamic quantisation, skl2onnx and the CPU provider fallback were executed. |
| 28 | `08_Hardware_and_Model_Deployment/03_TensorRT_Introduction.ipynb` | PASS | 6.9 | ALL TensorRT code (engine building, `trtexec`, the ONNX Runtime TensorRT provider): no GPU and no TensorRT. The code is written from documentation and is UNTESTED. The CPU analogies (ONNX Runtime fusion, static int8 calibration, benchmarking) were executed. |

**28 of 28 notebooks executed without errors.**

## Components that could not be validated (summary)

1. **Hugging Face Hub downloads** (notebooks 05/03, 05/04, 05/05, 05/06): the Hub was unreachable, so pretrained models were never loaded. Offline replacements were used to validate the code paths.
2. **NLTK data** (05/01): downloads blocked; fallback paths executed, data-dependent cells not.
3. **Torchvision downloads** (06/02): pretrained weights, CIFAR-10 and the pretrained detector were not run.
4. **GPU, CUDA, TensorRT** (08/01 to 08/03): no NVIDIA GPU. No GPU measurement exists in this project. TensorRT API code is untested.
5. **Weights & Biases online features** (07/03): need an account; offline mode validated.
6. **Web UIs** (MLflow UI, TensorBoard UI): instructions only.
7. **Google Colab itself:** notebooks were executed with `nbclient`, not inside Colab; Colab front-end rendering and Colab-only magics were not tested.
8. **Colab badges** contain the placeholder `YOUR_USERNAME` and work only after the folder is pushed to GitHub and the placeholder replaced.

## Reading the numbers in the notebooks

The notebooks ship **without stored outputs**. Where an explanation quotes a number it comes from one of the executions above (CPU, fixed random seeds where possible) and is labelled "in our run". Expect small differences on other machines or library versions. Test-set sizes in the mini projects are small (often 100 to 450 samples), so differences of a fraction of a percentage point are within statistical noise, and the notebooks say so.
