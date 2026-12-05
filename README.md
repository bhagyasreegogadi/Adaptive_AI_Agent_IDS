# Agentic Intrusion Detection System on UNSW-NB15

This project implements an agentic intrusion detection system (IDS) that combines machine learning, deep learning, and a large language model (LLM) to classify network traffic using the UNSW-NB15 dataset.

The proposed approach uses XGBoost, CNN, LSTM, Transformer, and Qwen2.5-7B-Instruct to improve intrusion detection while reducing unnecessary LLM inference.

## 1. Methodology

The proposed system follows a two-stage detection approach:

- **Fast Path:** Four trained detectors (XGBoost, CNN, LSTM, and Transformer) analyze network traffic. When the calibrated XGBoost prediction is sufficiently confident, the flow is classified directly.
- **Agent Path:** Uncertain flows are forwarded to the Qwen2.5-7B-Instruct agent. The agent uses detector predictions, historical labeled flows, and detector reliability scores to make the final classification.

This approach reduces the computational overhead of using an LLM for every network flow.

## 2. File Description

| File or Directory | Description |
| --- | --- |
| `01_agentic_ids.py` | Trains the four detectors, calibrates predictions, and evaluates six agent variants. |
| `02_baseline_comparison.py` | Evaluates baseline methods and generates comparison tables and figures. |
| `03_zero_day_evaluation.py` | Evaluates detection performance on previously unseen attack categories. |
| `04_structural_ablation.py` | Evaluates the contribution of individual system components using saved model checkpoints. |
| `outputs/run4/` | Contains saved models, results, and figures. |
| `environment.yml` | Conda environment configuration. |
| `requirements.txt` | Python dependencies. |



## 3. Environment Setup

Clone the repository:

```bash
git clone https://github.com/bhagyasreegogadi/agentic-ids-unsw-nb15.git
cd agentic-ids-unsw-nb15
```

The environment can be configured using either Conda or a Python virtual environment.

### Option 1: Conda

```bash
conda env create -f environment.yml
conda activate unsw-agentic-ids
python -m pip check
```

### Option 2: Python Virtual Environment

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows (PowerShell):

```powershell
.venv\Scripts\Activate.ps1
```

Activate the environment on Linux or macOS:

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install -r requirements.txt
python -m pip check
```
### Hardware Requirements

The reported experiments were conducted on Kaggle using two NVIDIA T4 GPUs.

- CPU: Sufficient for regenerating comparison tables and running tests.
- GPU: Required for the practical execution of full model training and LLM inference.

Install the appropriate CUDA-compatible PyTorch version from the [PyTorch installation page](https://pytorch.org/get-started/locally/).

Verify GPU availability:

```bash
python -c "import torch; print(torch.__version__, torch.cuda.is_available(), torch.cuda.device_count())"
```

### Optional Dependencies

Install additional packages if needed:

```bash
pip install jupyterlab ipykernel
pip install pyarrow
pip install bitsandbytes
pip install black==25.1.0
```

- `jupyterlab` and `ipykernel`: Running Jupyter notebooks locally.
- `pyarrow`: Reading Parquet dataset files.
- `bitsandbytes`: Optional 4-bit LLM quantization, disabled by default.
- `black`: Python code formatting.

## 4. Dataset

This project uses the official training and testing splits of the UNSW-NB15 network intrusion detection dataset.

### Dataset Access

The dataset can be downloaded from the following sources:

- [Official UNSW-NB15 Dataset](https://research.unsw.edu.au/projects/unsw-nb15-dataset)
- [Kaggle - mrwellsdavid/unsw-nb15](https://www.kaggle.com/datasets/mrwellsdavid/unsw-nb15)
- [Kaggle - dhoogla/unswnb15](https://www.kaggle.com/datasets/dhoogla/unswnb15)
- [Hugging Face - Mireu-Lab/UNSW-NB15](https://huggingface.co/datasets/Mireu-Lab/UNSW-NB15)
- [Hugging Face - wwydmanski/UNSW-NB15](https://huggingface.co/datasets/wwydmanski/UNSW-NB15)

### Dataset Distribution

| Dataset | Number of Records |
| --- | ---: |
| Training set | 175,341 |
| Testing set | 82,332 |
| Total | 257,673 |

Place the training and testing files in the same directory. The filenames should contain `train` and `test`, respectively.

For example:

```text
UNSW-NB15/
├── UNSW_NB15_training-set.csv
└── UNSW_NB15_testing-set.csv
```

Use the official training and testing splits rather than creating a new split from the raw dataset.

## 5. Experiment Configuration

The main experimental settings are defined at the beginning of the corresponding Python scripts.

| Parameter | Value |
| --- | --- |
| Random seed | 42 |
| Validation split | 15% |
| Calibration split | 30% |
| Evaluation sample size | 2,000 |
| LLM | Qwen2.5-7B-Instruct |
| Dry run | False |

Set `DRY_RUN=False` to perform the full experiment. Setting `DRY_RUN=True` uses a mock LLM for quick testing.

## 6. Running the Experiments

Run all commands from the root directory of the repository.

### Experiment 1: Agentic Intrusion Detection

This experiment trains the detectors, calibrates their predictions, and evaluates the agentic IDS.

Windows (PowerShell):

```powershell
$env:IDS_DATA_DIR = "C:\data\UNSW-NB15"
$env:IDS_OUTPUT_DIR = Join-Path (Get-Location).Path "outputs_main_new"

Remove-Item Env:IDS_CACHE_DIR -ErrorAction SilentlyContinue

python experiments/01_agentic_ids.py
```

Linux/macOS (Bash):

```bash
export IDS_DATA_DIR="/path/to/UNSW-NB15"
export IDS_OUTPUT_DIR="$PWD/outputs_main_new"

unset IDS_CACHE_DIR

python experiments/01_agentic_ids.py
```

### Experiment 2: Baseline Comparison

This experiment uses the outputs of Experiment 1 to evaluate baseline methods and generate performance comparisons.

Windows (PowerShell):

```powershell
$env:IDS_NB1_OUTPUT_DIR = Join-Path (Get-Location).Path "outputs_main_new"
$env:IDS_OUTPUT_DIR = Join-Path (Get-Location).Path "outputs_baseline_new"

python experiments/02_baseline_comparison.py
```

Linux/macOS (Bash):

```bash
export IDS_NB1_OUTPUT_DIR="$PWD/outputs_main_new"
export IDS_OUTPUT_DIR="$PWD/outputs_baseline_new"

python experiments/02_baseline_comparison.py
```

### Experiment 3: Zero-Day Evaluation

This experiment evaluates the ability of the system to detect attack categories excluded from training. It can be executed independently of Experiment 1.

Windows (PowerShell):

```powershell
$env:IDS_DATA_DIR = "C:\data\UNSW-NB15"
$env:IDS_OUTPUT_DIR = Join-Path (Get-Location).Path "outputs_zeroday_new"

python experiments/03_zero_day_evaluation.py
```

Linux/macOS (Bash):

```bash
export IDS_DATA_DIR="/path/to/UNSW-NB15"
export IDS_OUTPUT_DIR="$PWD/outputs_zeroday_new"

python experiments/03_zero_day_evaluation.py
```

### Experiment 4: Structural Ablation 

This experiment evaluates the contribution of individual components of the proposed architecture using saved model checkpoints from Experiment 1.

Windows (PowerShell):

```powershell
$env:IDS_NB1_OUTPUT_DIR = Join-Path (Get-Location).Path "outputs_main_new"
$env:IDS_OUTPUT_DIR = Join-Path (Get-Location).Path "outputs_ablation_new"

python experiments/04_structural_ablation.py
```

Linux/macOS (Bash):

```bash
export IDS_NB1_OUTPUT_DIR="$PWD/outputs_main_new"
export IDS_OUTPUT_DIR="$PWD/outputs_ablation_new"

python experiments/04_structural_ablation.py
```

## 7. Reproducing Results Without Retraining

The archived Run 4 predictions can be used to regenerate the baseline comparison tables and figures without downloading the dataset, retraining the detectors, or running LLM inference.

This process can be performed on a CPU.

Windows (PowerShell):

```powershell
$env:IDS_NB1_OUTPUT_DIR = (Resolve-Path .\outputs\run4\main_experiment).Path
$env:IDS_OUTPUT_DIR = Join-Path (Get-Location).Path "outputs_nb2_new"

python experiments/02_baseline_comparison.py
```

Linux/macOS (Bash):

```bash
IDS_NB1_OUTPUT_DIR="$PWD/outputs/run4/main_experiment" \
IDS_OUTPUT_DIR="$PWD/outputs_nb2_new" \
python experiments/02_baseline_comparison.py
```

This regenerates the comparison results using archived predictions rather than independently reproducing model training and inference.


## 8. Experimental Outputs

All archived results from Run 4 are available in:

```text
outputs/run4/
```

### Main Experiment Outputs

Experiment 1 generates the following directories:

| Directory | Description |
| --- | --- |
| `models/` | Trained model checkpoints. |
| `results/` | Predictions and evaluation results. |
| `traces/` | LLM agent responses and tool-call records. |

### Baseline Comparison Outputs

Experiment 2 generates the following tables in CSV and LaTeX formats:

- `main_comparison`
- `significance_vs_proposed`
- `ablation`
- `efficiency_and_decisions`
- `per_category_accuracy`

The following figures are also generated:

- `f1_fpr_comparison.png`
- `f1_vs_detector_calls.png`
- `override_analysis.png`

### Evaluation Metrics

The experimental results include:

- Accuracy
- F1 score
- False positive rate (FPR)
- Per-category detection accuracy
- Detector usage
- Agent routing and override analysis
- Statistical significance comparisons
- Computational efficiency

## References

- [UNSW-NB15 Dataset](https://research.unsw.edu.au/projects/unsw-nb15-dataset)
- [Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct)
- [XGBoost Documentation](https://xgboost.readthedocs.io/)
- [PyTorch Documentation](https://pytorch.org/docs/stable/)
- [LangGraph](https://github.com/langchain-ai/langgraph)
