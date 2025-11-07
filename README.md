# Traffic Automata Demo

This project implements a traffic flow prediction model that combines:
- Deterministic Finite Automata (DFA) for discrete state tracking
- Timed Automata for phase-based control suggestions
- LSTM neural network for flow prediction (with sklearn fallback when TensorFlow unavailable)

## Environment Setup

### Option 1: Quick Start (sklearn fallback)
Works with any Python 3.x version but uses RandomForest instead of LSTM:

```powershell
# Create and activate venv
python -m venv venv
. .\venv\Scripts\Activate.ps1

# Install requirements
pip install -r requirements.txt

# Train model (will use sklearn fallback)
python train.py
```

### Option 2: Full LSTM Setup (Recommended)
For LSTM support, use Python 3.10 with TensorFlow:

1. Install Python 3.10 from [python.org](https://www.python.org/downloads/) or using winget:
```powershell
winget install Python.Python.3.10
```

2. Create and activate a new environment:
```powershell
py -3.10 -m venv tf_venv
. .\tf_venv\Scripts\Activate.ps1
```

3. Install requirements with TensorFlow:
```powershell
pip install -r requirements.txt tensorflow==2.12.0
```

4. Train the LSTM model:
```powershell
python train.py
```

## Project Structure

- `app.py` - Streamlit web interface for model demo
- `train.py` - Training script for flow prediction model
- `model.py` - Model architecture (LSTM or sklearn fallback)
- `automata.py` - DFA and timed automata implementations
- `data_generator.py` - Synthetic traffic data generation

## Running the Demo

1. Train the model:
```powershell
python train.py
```

2. Launch the Streamlit interface:
```powershell
streamlit run app.py
```

## Model Details

The system combines:
1. DFA tracking traffic state (Low/Medium/High) based on flow thresholds
2. Timed automata suggesting phase extensions based on persistence
3. LSTM predicting future flow using:
   - Current flow
   - DFA state
   - Phase timing
   - Extension suggestions

When TensorFlow is unavailable, falls back to a sklearn RandomForest regressor
that flattens the time dimension but preserves the training pipeline.

## Output Files

Training produces:
- `model_out/traffic_lstm.h5` - Keras LSTM model (when TensorFlow available)
- `model_out/traffic_lstm_sklearn.joblib` - sklearn fallback model (when no TF)
- `model_out/scaler.joblib` - Feature scaling parameters
- `model_out/sim_data.csv` - Generated training data