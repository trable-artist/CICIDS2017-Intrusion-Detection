# CICIDS2017-Intrusion-Detection

## About the project

The main goal of this project was to find out how different
sample weights affect the ability of a neural network to detect
network attacks while keeping false alarms low.

I trained three versions of a Multilayer Perceptron (MLP)
using PyTorch and compared their performance on the same
test dataset.

## Dataset

I used all eight CSV files from the CICIDS2017 dataset.

After removing duplicate records and the destination port,
the dataset contained 2,499,543 network flows with 77 input
features.

The data was divided into three sets:

- Training — 70%
- Validation — 15%
- Testing — 15%

Flows with identical input features were kept in the same
set to reduce data leakage.

## Model architecture

All three models used the same architecture.

- Input layer — 77 features
- First hidden layer — 64 neurons
- Second hidden layer — 32 neurons
- Activation function — ReLU
- Dropout — 0.2
- Output layer — 2 classes (Normal and Attack)

## Training

- Optimizer — Adam
- Learning rate — 0.001
- Batch size — 256
- Loss function — Weighted Cross-Entropy
- Maximum epochs — 30
- Early stopping patience — 5 epochs

## Experiments

I changed the sample weights for PortScan and normal traffic
across the three models.

I also used different decision thresholds to study the
balance between attack detection and false alarms.

- Model A: threshold 0.50
- Model B: threshold 0.48
- Model C: threshold 0.50

## Evaluation

I evaluated each model using the following metrics:

- Accuracy
- Precision
- Recall
- F1-score
- False Positive Rate

I also compared detection rates across 11 individual attack
types. Three rare attack types were included in the overall
evaluation but excluded from the individual comparison
because of their small number of test samples.

## Results

Detailed results and conclusions are available in
[results.md](results.md).

## Technologies

- Python
- PyTorch
- NumPy
- Pandas
- Scikit-learn
- Jupyter Notebook
- NVIDIA CUDA
