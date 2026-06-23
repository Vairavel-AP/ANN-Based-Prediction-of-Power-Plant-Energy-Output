# Artificial Neural Network — Power Plant Energy Output Prediction

A regression-based Artificial Neural Network (ANN) built with TensorFlow/Keras to predict the **net hourly electrical energy output (PE)** of a Combined Cycle Power Plant (CCPP) based on ambient sensor readings.

---

## Project Structure

```
Final Folder/
├── ANN_Architecture.png          # Diagram of the neural network architecture
├── Dataset/
│   └── Folds5x2_pp.xlsx          # Combined Cycle Power Plant dataset (9,568 samples)
└── Codes/
    ├── artificial_neural_network.py       # Standalone Python script
    └── artificial_neural_network.ipynb    # Google Colab / Jupyter notebook
```

---

## Dataset

**File:** `Folds5x2_pp.xlsx`  
**Source:** Combined Cycle Power Plant (CCPP) dataset  
**Samples:** 9,568 rows  
**Features:**

| Column | Description                        | Unit |
|--------|------------------------------------|------|
| `AT`   | Ambient Temperature                | °C   |
| `V`    | Exhaust Vacuum                     | cm Hg |
| `AP`   | Ambient Pressure                   | millibar |
| `RH`   | Relative Humidity                  | %    |
| `PE`   | Net Electrical Energy Output (target) | MW |

The model uses `AT`, `V`, `AP`, and `RH` as input features to predict `PE`.

---

## Model Architecture

A fully connected feedforward neural network with the following structure:

```
Input Layer  →  4 features (AT, V, AP, RH)
Hidden Layer 1  →  6 neurons, ReLU activation
Hidden Layer 2  →  6 neurons, ReLU activation
Output Layer    →  1 neuron (linear, regression output)
```

See `ANN_Architecture.png` for a visual diagram.

---

## Workflow

### 1. Data Preprocessing
- Load dataset from `Folds5x2_pp.xlsx`
- Split features (`X`) and target (`y`)
- Train/test split: **80% training / 20% test** (`random_state=0`)

### 2. Building the ANN
- Initialize a `Sequential` model using `tf.keras`
- Add two hidden layers (6 units each, ReLU activation)
- Add a linear output layer for regression

### 3. Training
- **Optimizer:** Adam
- **Loss function:** Mean Squared Error (MSE)
- **Batch size:** 32
- **Epochs:** 100

### 4. Evaluation
- Predictions are generated on the test set and printed side-by-side with actual values for comparison.

---

## Requirements

```
numpy
pandas
tensorflow >= 2.x
scikit-learn
openpyxl        # for reading .xlsx files
```

