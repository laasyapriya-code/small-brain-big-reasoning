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

| Experiment | Development Accuracy |
|---|---:|
| Experiment 1 | 54.10% (alignment not verified) |
| Experiment 2 | 53.80% |
| Experiment 3 | 52.10% |
| Experiment 4 | **77.70%** |

Experiment 4 achieved the best verified development-set result.

## Experiment 4: Best Result

The final Experiment 4 dataset contained 50,000 examples from the original training dataset. Letter-position annotations were added to coding-family explanations.

An attempt to download GSM8K for additional mathematical training examples was unsuccessful due to network connectivity issues. Therefore, GSM8K examples were not included in the final dataset.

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

## Limitations

The reported accuracy is measured on the labelled development dataset. It does not guarantee equivalent performance on the hidden test dataset.

## Acknowledgements

Developed as part of Innov-AI-thon, organised by IIT Hyderabad.
