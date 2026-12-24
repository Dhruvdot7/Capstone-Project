# Reliability-Aware Selective Prediction Under Distribution Shift

Can a classifier tell when it is likely to be wrong? This study compares six post-hoc scores that decide whether to **accept** a prediction or **abstain**, when images are corrupted.

## Setup

- **Model:** CIFAR-style ResNet-18, trained from scratch (3 seeds: 42, 123, 2027)
- **Data:** CIFAR-10 for training, CIFAR-10-C for testing (15 corruptions × 5 severities)
- **Scores:** MSP, temperature-scaled MSP, global, nearest-class and predicted-class Mahalanobis distance, equal MSP + global distance fusion
- **Main metric:** AURC (area under the risk–coverage curve, lower is better)

## Results on CIFAR-10-C (mean of 3 seeds)

| Score | AURC | Coverage | Selective risk |
|---|---|---|---|
| **Temperature MSP** | **0.1841** | 76.45% | 26.52% |
| MSP | 0.1855 | 77.99% | 27.26% |
| Equal fusion | 0.2367 | 87.63% | 33.16% |
| Predicted-class distance | 0.3555 | 94.66% | 35.32% |
| Nearest-class distance | 0.3626 | 94.82% | 35.38% |
| Global distance | 0.3742 | 95.03% | 35.41% |

Coverage and risk use thresholds set for 90% coverage on clean data, so compare methods by AURC.

**Key findings**

- Temperature scaling cut expected calibration error by 38.54%, but improved AURC by only 0.76%.
- Feature-distance scores did not beat softmax confidence.
- Accuracy is unchanged by temperature scaling.

## Repository contents

| File | Description |
|---|---|
| `ResearchPaper.pdf` | Research paper |
| `Reliability_Under_Distribution_Shift.pdf` | Detailed research report |
| `Research_Paper_Presentation_7_Slides.pdf` | 7-slide presentation |
| `Experiment_Outputs.zip` | Result tables, configurations and training histories |

The ZIP does not include source code, model weights, datasets or per-image predictions.

## Datasets

- [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html)
- [CIFAR-10-C](https://doi.org/10.5281/zenodo.2535967)

## Limitations

One architecture, one dataset family and three seeds. The results do not establish safety for real-world deployment.

## Authors

Dhruv Gupta, Anand Singh  
Guide: Mr. Niteesh Kumar Mishra  
Department of Computer Science and Engineering, Galgotias University
