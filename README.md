# Psyche ML TFJS

A simple TensorFlow.js pipeline to train a "Depression State" classifier from cleaned_data.csv and run a quick prediction with a manual sample.

## Prerequisites
- Node.js 18+ and npm
- Dataset file: cleaned_data.csv at the project root

## Install
```
npm install
```

## Data expectations
- Target/label column: "Depression State"
- Feature columns: all columns except ["Depression State", "Sleep", "Low Energy"]
- The trainer performs min–max normalization per feature using the training data stats and saves them to model/metadata.json

## Train
Script: `npm run train` (runs `node src/train.js`).

Environment variables (optional):
- `EPOCHS` (default 100)
- `BATCH_SIZE` (default 64)
- `PATIENCE` (default 12, early stopping on val_loss)

Windows PowerShell example (requested):
```
$env:EPOCHS=20; $env:BATCH_SIZE=64; $env:PATIENCE=8; npm run train
```

What training does
- Loads and cleans the dataset from cleaned_data.csv
- Splits into train/val/test (70/15/15)
- Trains a small dense network with early stopping and best-weight restore
- Prints metrics and a confusion matrix for the test set
- Saves the model to model/ (model.json, weights.bin) and metadata to model/metadata.json (feature names, label values, and feature min/max)

Artifacts
- `model/model.json`
- `model/weights.bin`
- `model/metadata.json`

## Predict
Script: `npm run predict` (runs `node src/predict.js`).

Current behavior
- Loads the saved model from model/
- Uses a hard-coded manual input and a simple normalization range (mins/maxs = 1..6) for the following features:
  `Appetite, Interest, Fatigue, Worthlessness, Concentration, Agitation, Suicidal Ideation, Sleep Disturbance, Aggression, Panic Attacks, Hopelessness, Restlessness`
- Prints the predicted class index and mapped label (from metadata.json)

Run:
```
npm run predict
```

Customizing prediction input
- Edit `manualInput` and `manualFeatureStats` in `src/predict.js`
- Alternatively, adapt the script to read and use `featureCols` and `featureStats` from `model/metadata.json` so prediction matches training-time normalization exactly

## Troubleshooting
- "Label column not found": ensure cleaned_data.csv has a column named `Depression State`
- "Model files not found": run training first to generate model/
- Node out-of-memory: try lowering `BATCH_SIZE` or `EPOCHS`

## Scripts
- `npm run train` – Train the model
- `npm run predict` – Run a single prediction sample

