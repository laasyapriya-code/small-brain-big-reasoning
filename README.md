# Small Brain, Big Reasoning

## Innov-AI-thon | IIT Hyderabad

A fine-tuning project focused on improving the logical and reasoning capabilities of a small language model (under 2 billion parameters) for aptitude and reasoning problems.

## Project Overview

This project explores supervised fine-tuning (SFT) of the Qwen3-1.7B language model using Low-Rank Adaptation (LoRA). The objective is to improve its ability to solve different categories of reasoning questions while working within limited computational resources.

The task covers eight problem families:

- Arithmetic
- Blood Relations
- Calendar
- Coding
- Direction
- Scheduling
- Seating Arrangement
- Series

## Model and Approach

- **Base Model:** Qwen3-1.7B
- **Fine-tuning Method:** Supervised Fine-Tuning (SFT)
- **Parameter-Efficient Fine-Tuning:** LoRA
- **Training Environment:** Kaggle GPU
- **Evaluation:** Labelled development dataset
- **Inference:** Generated answers follow the required `ANSWER: <answer>` format.

## Experiments

Four experimental iterations were conducted to study the effect of training-data selection and modifications.
In Experiment 1, the original base model achieved 36.90%, while the LoRA fine-tuned model achieved 54.10%. This represents an absolute improvement of 17.20 percentage points, or approximately 46.6% relative improvement over the baseline score.

| Experiment | Development Accuracy |
|---|---:|
| Experiment 1 | 54.10% |
| Experiment 2 | 53.80% |
| Experiment 3 | 52.10% |
| Experiment 4 | **77.70%** |

Experiment 4 achieved the best verified development-set result.

## Experiment 4: Best Result

The final Experiment 4 dataset contained 50,000 examples from the original training dataset. Letter-position annotations were added to coding-family explanations.


### Family-wise Accuracy

| Problem Family | Accuracy |
|---|---:|
| Arithmetic | 86.4% |
| Blood Relations | 93.6% |
| Calendar | 67.2% |
| Coding | 58.4% |
| Direction | 100.0% |
| Scheduling | 66.4% |
| Seating | 64.0% |
| Series | 85.6% |
| **Overall** | **77.70%** |

## Project Structure
The repository contains the source code, notebook, and experiment documentation required to understand and reproduce the work.

## Execution
The project was developed and executed in a Kaggle GPU environment. Refer to the source scripts and notebook for the training, inference, and evaluation workflow.

## Requirements and Setup

### Environment
The project was developed using Python in a Kaggle GPU environment with two NVIDIA Tesla T4 GPUs.

### Install dependencies
```bash
pip install -r requirements.txt
```
PyTorch installation should be compatible with the available GPU and CUDA environment.

### Training
The Experiment 4 training script is available at:
`experiments/experiment_4/train_exp4.py`
It uses the Qwen3-1.7B base model, the prepared Experiment 4 training dataset, and LoRA-based supervised fine-tuning.
The training dataset and base model are not included in this repository. They must be made available in the execution environment before running training.

### Inference and Evaluation
The original starter-kit scripts are available in the `starter_kit/` directory:

- `solve.py` – generates model predictions.
- `evaluate.py` – evaluates predictions against labelled data.
- `validate.py` – validates prediction files.
The labelled development dataset and trained model weights are required to reproduce the reported evaluation.

### Notebook

The complete experimental workflow and recorded results are documented in:
`notebooks/innovaithon final copy.ipynb`

## Limitations

The reported accuracy is measured on the labelled development dataset. It does not guarantee equivalent performance on the hidden test dataset.

## Acknowledgements

Developed as part of Innov-AI-thon, organised by IIT Hyderabad.
