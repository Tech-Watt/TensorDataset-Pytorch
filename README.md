# TensorDataset PyTorch

This repository contains a beginner-friendly PyTorch notebook that demonstrates how to use `TensorDataset` and `DataLoader` for working with tensor-based datasets.

The notebook starts with a small manual tensor example, then moves into a real CSV dataset for rice classification.

## Project Structure

| File | Description |
| --- | --- |
| `tensorDataset.ipynb` | Main notebook explaining `TensorDataset`, `DataLoader`, and CSV-to-tensor workflows. |
| `riceClassification.csv` | Rice classification dataset used in the notebook. |
| `requirements.txt` | Python dependencies for the project. |

## What This Project Covers

- Creating PyTorch tensors
- Pairing feature tensors with label tensors
- Wrapping tensors with `TensorDataset`
- Iterating over a dataset
- Batching data with `DataLoader`
- Loading CSV data with pandas
- Preparing tabular data for PyTorch workflows

## Dataset

The repository includes `riceClassification.csv`, a tabular dataset with rice grain measurements.

Columns include:

- `Area`
- `MajorAxisLength`
- `MinorAxisLength`
- `Eccentricity`
- `ConvexArea`
- `EquivDiameter`
- `Extent`
- `Perimeter`
- `Roundness`
- `AspectRation`
- `Class`

The `Class` column is the target label.

## Requirements

Install the required packages:

```bash
pip install -r requirements.txt
```

The project uses:

```text
torch
pandas
```

If you want to run the notebook locally, also install Jupyter:

```bash
pip install notebook
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/Tech-Watt/TensorDataset-Pytorch.git
cd TensorDataset-Pytorch
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

Activate it on macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
pip install notebook
```

Open the notebook:

```bash
jupyter notebook tensorDataset.ipynb
```

## Basic TensorDataset Example

The notebook shows how to pair feature tensors and labels:

```python
features = torch.tensor([
    [1.0, 2.0],
    [3.0, 4.0],
    [5.0, 6.0]
])

labels = torch.tensor([0, 1, 0])
dataset = TensorDataset(features, labels)
```

Then it creates a `DataLoader`:

```python
loader = DataLoader(dataset, batch_size=1)
```

This lets you iterate through batches:

```python
for batch_features, batch_labels in loader:
    print("Batch features:", batch_features)
    print("Batch labels:", batch_labels)
```

## CSV Workflow

The notebook loads the rice classification dataset:

```python
df = pd.read_csv("riceClassification.csv")
```

From there, the data can be converted into tensors and used with PyTorch training workflows.

## Notes

- `TensorDataset` is useful when your features and labels are already tensors.
- `DataLoader` adds batching, shuffling, and easier iteration.
- For larger datasets, consider creating a custom `Dataset` class.
- This notebook is focused on learning data preparation, not model training.

## Author

Created by [Tech Watt](https://github.com/Tech-Watt).
