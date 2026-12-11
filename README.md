# NumPy Practical Course

[![Python](https://img.shields.io/badge/Python-3-blue.svg)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Library-013243.svg)](https://numpy.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626.svg)](https://jupyter.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C.svg)](https://matplotlib.org/)

A practical, notebook-based NumPy course covering array fundamentals, data manipulation, advanced analysis, vectorized operations, file handling, and visualization. The examples are written in Python and are organized to move from beginner concepts to real-world data-analysis workflows.

## Table of Contents

- [Course Overview](#course-overview)
- [Notebooks](#notebooks)
- [Main Topics](#main-topics)
- [Requirements](#requirements)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Learning Path](#learning-path)
- [Example](#example)
- [Contributing](#contributing)
- [Author](#author)

## Course Overview

This repository provides hands-on examples that demonstrate how NumPy arrays improve numerical computation and simplify multidimensional data operations. The notebooks progress through:

1. Creating and inspecting arrays.
2. Comparing NumPy arrays with Python lists.
3. Slicing, filtering, sorting, and modifying arrays.
4. Performing calculations across array axes.
5. Saving, loading, and visualizing numerical data.
6. Applying vector and vectorized operations to practical examples.

The repository also includes NumPy `.npy` files used for persistence and image-array examples.

## Notebooks

| Notebook | Level | Description |
| --- | --- | --- |
| [Basic.ipynb](Basic.ipynb) | Beginner | Introduces NumPy installation, array creation, array dimensions, properties, reshaping, flattening, transposing, and the performance benefits of NumPy. |
| [Intermediate.ipynb](Intermediate.ipynb) | Intermediate | Covers 1D and 2D indexing, slicing, sorting, Boolean masks, filtering, fancy indexing, `np.where()`, concatenation, stacking, deletion, and shape compatibility. |
| [advance.ipynb](advance.ipynb) | Advanced | Applies NumPy to a sample company sales dataset, including aggregation, cumulative totals, minimum/maximum/average calculations, plotting, vectors, dot products, and vectorized operations. |
| [image_metrix.ipynb](image_metrix.ipynb) | Applied | Demonstrates saving and loading `.npy` files and displaying NumPy arrays as images with Matplotlib. |

## Main Topics

### NumPy Fundamentals

- Installing and importing NumPy.
- Creating arrays from Python lists.
- Understanding vectors, matrices, and tensors.
- Comparing Python list behavior with NumPy array behavior.
- Comparing execution speed between Python lists and NumPy arrays.

### Array Creation

- `np.array()` for creating arrays.
- `np.zeros()` and `np.ones()` for initialized arrays.
- `np.full()` for arrays containing a constant value.
- `np.random.random()` for random values.
- `np.arange()` for sequences with optional steps.

### Array Properties

- Shape with `array.shape`.
- Dimensions with `array.ndim`.
- Element count with `array.size`.
- Data type with `array.dtype`.

### Reshaping and Transforming

- Changing array dimensions with `reshape()`.
- Converting multidimensional arrays into one dimension with `flatten()`.
- Switching array axes with `transpose()`.

### Indexing and Slicing

- Positive and negative indexing.
- Slicing 1D arrays with start, end, and step values.
- Selecting elements from 2D arrays with `[row, column]`.
- Selecting complete rows and columns.
- Fancy indexing with a list of indices.

### Sorting and Filtering

- Sorting 1D arrays.
- Sorting 2D arrays by rows or columns.
- Creating Boolean masks.
- Filtering even, odd, greater-than, equal-to, and less-than values.
- Conditional selection with `np.where()`.
- Conditional value replacement with `np.where(condition, value_if_true, value_if_false)`.

### Adding and Removing Data

- Element-wise array addition.
- Combining arrays with `np.concatenate()`.
- Adding rows with `np.vstack()`.
- Adding columns with `np.hstack()`.
- Removing elements with `np.delete()`.
- Comparing array shapes for compatibility.

### Aggregation and Sales Analysis

- Summing values across rows and columns with `axis`.
- Selecting a year range from a sales dataset.
- Calculating company and yearly totals.
- Finding minimum, maximum, and average sales.
- Calculating cumulative sales with `np.cumsum()`.
- Visualizing cumulative and average sales with Matplotlib.

### Vector and Matrix Operations

- Vector addition and scalar multiplication.
- Element-wise multiplication.
- Dot products with `np.dot()`.
- Applying functions to arrays with `np.vectorize()`.
- String transformations such as uppercase, lowercase, and capitalization.

### File and Image Operations

- Saving arrays with `np.save()`.
- Loading arrays with `np.load()`.
- Storing arrays as NumPy binary files.
- Displaying NumPy arrays as images with `plt.imshow()`.
- Creating a simple darkened image transformation.

## Requirements

- Python 3
- NumPy
- Matplotlib
- Jupyter Notebook or JupyterLab

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Jawad-Kourejo/numpy-notes-notebook.git
cd NUMPY
```

### 2. Create and activate a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows, activate the environment with:

```bash
.venv\Scripts\activate
```

### 3. Install the required packages

```bash
python -m pip install numpy matplotlib jupyter
```

### 4. Start Jupyter

```bash
jupyter notebook
```

Open the notebooks in the following order:

1. `Basic.ipynb`
2. `Intermediate.ipynb`
3. `advance.ipynb`
4. `image_metrix.ipynb`

## Project Structure

```text
NUMPY/
├── Basic.ipynb
├── Intermediate.ipynb
├── advance.ipynb
├── image_metrix.ipynb
├── README.md
└── files/
    ├── numpy-logo.npy
    ├── random-number.npy
    ├── simple-number.npy
    └── zeros-list.npy
```

## Learning Path

### Beginner

Start with `Basic.ipynb` to learn how arrays are created and how their shape, dimensions, size, and data types work.

### Intermediate

Continue with `Intermediate.ipynb` to practice indexing, slicing, filtering, sorting, combining, and deleting array data.

### Advanced

Use `advance.ipynb` to calculate totals and summary statistics, understand axis-based operations, create plots, and work with vectors.

### Applied NumPy

Finish with `image_metrix.ipynb` to save and load NumPy arrays and convert numerical array data into visual output.

## Example

```python
import numpy as np

sales = np.array([120, 150, 175, 210])

print("Total:", np.sum(sales))
print("Average:", np.mean(sales))
print("Maximum:", np.max(sales))
print("Cumulative:", np.cumsum(sales))
```

## Contributing

Contributions are welcome. You can improve existing examples, correct notebook explanations, add exercises, or add new NumPy demonstrations.

Before submitting a change:

1. Test the notebook code.
2. Keep examples beginner-friendly and focused.
3. Use clear variable names and comments.
4. Ensure the notebook runs from top to bottom without errors.

## Author

**Jawad Hussain Kourejo**
