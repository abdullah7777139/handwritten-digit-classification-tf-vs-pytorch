# Handwritten Digit Classification: TensorFlow vs PyTorch

A deep learning project comparing CNNs built from scratch in TensorFlow/Keras and PyTorch with EfficientNetB0 transfer learning and fine-tuning on the EMNIST Digits dataset.

## Project Overview

This project investigates three questions:

1. How do CNNs built from scratch in TensorFlow/Keras and PyTorch compare on handwritten digit classification?
2. Can transfer learning with EfficientNetB0 outperform a CNN trained from scratch on this dataset?
3. How do fine-tuning learning rates affect model performance?

The project includes data preparation, controlled experiments, model evaluation, and error analysis. Both frameworks are evaluated using the same dataset split and classification metrics.

## Dataset

The project uses the **EMNIST Digits** dataset, a collection of handwritten digit images covering 10 classes (digits 0–9).

- **Training set:** 240,000 images
- **Test set:** 40,000 images
- **Training/validation split:** 216,000 training images and 24,000 validation images
- **Number of classes:** 10
- **Validation split seed:** 42

The images are loaded and oriented during preprocessing to ensure that the digits are displayed correctly.

Dataset reference:

Cohen, G., Afshar, S., Tapson, J., & van Schaik, A. (2017). *EMNIST: an extension of MNIST to handwritten letters.* [arXiv:1702.05373](https://arxiv.org/abs/1702.05373)

## Experiments

### 1. CNN from Scratch

CNN models were developed independently in TensorFlow/Keras and PyTorch. Each framework included 20 experiment configurations to investigate model and training choices.

### 2. EfficientNetB0 Transfer Learning

EfficientNetB0 pretrained on ImageNet was adapted for digit classification. The experiments progressed from using the pretrained model with frozen feature layers to fine-tuning the network.

### 3. Fine-Tuning Learning Rates

Two learning rates were compared in the final EfficientNetB0 experiments:

- `1e-5`
- `1e-4`

The final comparison uses validation performance for model selection.

## Final Results

The following table reports the final recorded results for the main model configurations.

| Model | Validation Accuracy | Test Accuracy | Test Errors |
|---|---:|---:|---:|
| CNN — PyTorch | 99.66% | 99.62% | 152 |
| CNN — TensorFlow/Keras | 99.64% | 99.64% | 144 |
| EfficientNetB0 — Fine-tuned, LR `1e-4` | 99.41% | 99.45% | 220 |
| EfficientNetB0 — Fine-tuned, LR `1e-5` | 99.21% | 99.29% | 284 |

**Best recorded test accuracy:** TensorFlow/Keras CNN at **99.64%**.

The CNNs trained from scratch performed slightly better than the final EfficientNetB0 fine-tuning configurations. In this task, transfer learning did not provide a performance advantage over the scratch-trained CNNs.

The two EfficientNetB0 learning rates also produced different results, with `1e-4` outperforming `1e-5` in the final recorded comparison.

These results represent the recorded runs rather than a multi-seed statistical comparison.

## Visual Results

The following figures show the experiment results and final PyTorch CNN confusion matrix.

### TensorFlow/Keras Experiments

![TensorFlow experiments 1–10](figures/tf_experiments_1_10.png)

![TensorFlow experiments 11–20](figures/tf_experiments_11_20.png)

### PyTorch Experiments

![PyTorch experiments 1–10](figures/pytorch_experiments_1_10.png)

![PyTorch experiments 11–20](figures/pytorch_experiments_11_20.png)

### Confusion Matrix

![PyTorch CNN confusion matrix](figures/confusion_matrix_pytorch_cnn.png)

> Ensure these five image files exist in the repository under the `figures/` directory. The image filenames and capitalization must match the links above.

## Repository Structure

The project is organized into six notebooks:

| Notebook | Purpose |
|---|---|
| `Notebook 01` | Dataset loading, preprocessing, orientation checks, and data preparation |
| `Notebook 02` | TensorFlow/Keras CNN experiments |
| `Notebook 03` | PyTorch CNN experiments |
| `Notebook 04` | EfficientNetB0 transfer learning and initial fine-tuning experiments |
| `Notebook 05` | Further EfficientNetB0 fine-tuning experiments |
| `Notebook 06` | Final comparison, model selection, and error analysis |

The exact filenames may include additional numbering or descriptive text. Open the notebooks in order to follow the workflow.

## Evaluation

The project uses validation accuracy to compare configurations and select models during the final workflow. Test accuracy and test error counts are reported for the final recorded models.

The confusion matrix and error analysis help identify misclassified digits and provide insight into the remaining classification errors.

## Important Methodological Note

During an earlier run of Notebook 06, test accuracy was used to select a model for error analysis. This was corrected in the final run so that model selection used validation accuracy.

However, because test results had already been inspected during development, the test set was not completely untouched throughout the entire project. The reported test metrics should therefore be interpreted with this limitation in mind, rather than as a fully independent final evaluation.

The experiments were conducted with a limited number of runs and a single validation split. No multi-seed statistical analysis was performed, and the results may vary across runs.

## Computational Notes

- The experiments were run on a CPU-based environment.
- Notebook 05 took approximately **9 hours** in the recorded run.
- Training time depends on the hardware, library versions, and experiment configuration.
- EfficientNetB0 fine-tuning can be computationally expensive, particularly on a CPU.

## Requirements

Install the packages listed in `requirements.txt` in a compatible Python environment.

```bash
pip install -r requirements.txt
```

The exact package versions and hardware-specific installation requirements should be taken from the included `requirements.txt` and verified against the environment used to run the notebooks. A CPU-only PyTorch installation may require a platform-specific installation command.

## AI Assistance Disclosure

AI tools were used to assist with selected code, code review, debugging, documentation, and README refinement. This included assistance with a PyTorch training function and code for reviewing, preparing, and analyzing images.

The project’s experiments, result interpretation, and final documentation should be understood in the context of this assistance. AI-generated suggestions were reviewed and incorporated as part of the project workflow.

## Conclusion

This project compares scratch-trained CNNs in TensorFlow/Keras and PyTorch with EfficientNetB0 transfer learning and fine-tuning for handwritten digit classification.

In the final recorded results, both scratch-trained CNNs achieved higher test accuracy than the fine-tuned EfficientNetB0 configurations. The experiments also demonstrate how learning-rate choices can affect fine-tuning performance and why validation-based model selection and transparent evaluation practices matter.

The project provided practical experience in deep learning workflows, framework comparison, transfer learning, fine-tuning, model evaluation, and error analysis.