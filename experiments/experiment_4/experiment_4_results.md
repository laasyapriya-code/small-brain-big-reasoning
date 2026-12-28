# Experiment 4 – Results

## Model and training
- Base model: Qwen3-1.7B
- Fine-tuning: LoRA
- Training examples: 50,000
- Training steps: 3,125
- Training loss: 0.1961
  
## Development evaluation
Overall accuracy: **77.70%**
| Question family | Accuracy |
|---|---:|
| Arithmetic | 86.4% |
| Blood Relations | 93.6% |
| Calendar | 67.2% |
| Coding | 58.4% |
| Direction | 100.0% |
| Scheduling | 66.4% |
| Seating | 64.0% |
| Series | 85.6% |

## Conclusion
Experiment 4 achieved the best verified development accuracy among the experiments evaluated using correctly aligned labelled development data.
These results are from the development set and do not guarantee hidden-test performance.
