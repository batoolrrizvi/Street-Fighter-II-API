# GameBot AI – Street Fighter II

This repository contains the code and assets for the **GameBot AI project (Spring 2025)**. The GameBot uses a trained **Random Forest model** to play *Street Fighter II Turbo (SNES)* through the **BizHawk (EmuHawk) emulator**.

This README provides instructions for setting up the environment, training the model, running the GameBot, and evaluating its performance.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Environment Setup](#environment-setup)
3. [Training the Model](#training-the-model)
4. [Running the GameBot](#running-the-gamebot)
5. [Evaluating Model Performance](#evaluating-model-performance)

## Prerequisites

Before getting started, ensure you have the following:

- **Operating System:** Windows 10 or later (64-bit)
- **Python:** Version 3.9 or later
- **BizHawk / EmuHawk:** Emulator for SNES games
- **Street Fighter II Turbo (U).smc:** ROM file placed in both the `single-player` and `two-players` directories

## Environment Setup

### 1. Install Python

Download and install Python 3.9 or later from [python.org](https://www.python.org/downloads/).

Make sure to enable **Add Python to PATH** during installation.

### 2. Clone the Repository

Open a terminal and run:

```bash
git clone <your-repo-url>
cd gamebot-competition-master/PythonAPI
```

### 3. Create a Virtual Environment

Creating a virtual environment is recommended to keep project dependencies isolated.

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install the required project dependencies:

```bash
pip install -r requirements.txt
```

## Training the Model

**Script:** `PythonAPI/train_model.py`

Before training, ensure that `training_data.csv` is present in the `PythonAPI` directory.

Run the training script:

```bash
python train_model.py
```

The script performs the following steps:

1. Loads the training dataset from `training_data.csv`.
2. Encodes `fight_result` into numerical values.
3. Splits the dataset into training and validation sets.
4. Scales the input features using `StandardScaler`.
5. Trains a smaller, shallower `RandomForestClassifier` wrapped in a `MultiOutputClassifier`.
6. Evaluates the model using validation accuracy.
7. Saves the trained model and scaler as:
   - `bot_model.pkl`
   - `scaler.pkl`

These files are required to run and evaluate the GameBot.

## Running the GameBot

**Script:** `PythonAPI/controller.py`

Before launching the GameBot:

- Start the BizHawk (EmuHawk) emulator.
- Load the appropriate *Street Fighter II Turbo (U).smc* ROM.
- Ensure that the game is running and ready for gameplay.
- Make sure `bot_model.pkl` and `scaler.pkl` are available in the `PythonAPI` directory.

### 1. Single-Player Mode (Bot vs. CPU)

1. Open the `single-player` directory in the emulator.
2. Load the ROM using **File → Open ROM**.
3. Open a terminal in the `PythonAPI` directory.
4. Run:

```bash
python controller.py 1
```

The GameBot will connect to the emulator and play against the CPU.

### 2. Two-Player Mode (Bot vs. Bot)

1. Open the `two-players` directory in the emulator.
2. Load the ROM and launch **VS Battle**.
3. Select characters for both players.
4. Open two separate terminals in the `PythonAPI` directory.

**Terminal 1 – Player 1:**
```bash
python controller.py 1
```

**Terminal 2 – Player 2:**
```bash
python controller.py 2
```

Both GameBot instances will connect to the emulator and control their respective players.

### 3. Human vs. Bot

1. Open the game in the emulator.
2. Configure your keyboard or gamepad controls for Player 2 under **Config → Controllers**.
3. Start the GameBot for Player 1:

```bash
python controller.py 1
```

The GameBot will control Player 1 while you control Player 2.

Once connected, the terminal should display:

```text
Connected to game!
```

## Evaluating Model Performance

**Script:** `PythonAPI/evaluate_model.py`

The evaluation script measures the trained model's performance using the saved model, scaler, and training dataset.

Ensure the following files are present in the `PythonAPI` directory:

- `bot_model.pkl`
- `scaler.pkl`
- `training_data.csv`

Run the evaluation script:

```bash
python evaluate_model.py
```

The script reports the following metrics:

| Metric | Description |
|---|---|
| Exact-Match Accuracy | Percentage of predictions where all 12 button outputs are correct |
| Hamming Loss | Average proportion of incorrectly predicted button outputs |
| Per-Button Accuracy | Accuracy calculated separately for each button |

These metrics provide insight into the model's overall prediction performance and its ability to reproduce individual button combinations.

---

**Note:** The trained model and scaler must be generated using `train_model.py` before running the GameBot or evaluating its performance.
