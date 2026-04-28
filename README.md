# CardioSense AI: Low-Cost AI-Enabled Murmur Analysis Tool

## 🫀 Project Overview

CardioSense AI is an end-to-end, research-grade pipeline for the early detection of Rheumatic Heart Disease (RHD) using phonocardiogram (PCG) audio recordings. The system leverages deep learning (CNN) and explainable AI to classify heart sounds as "Normal" or "Murmur" and provides interpretable predictions for clinical use.

### Key Features
- **Unified Dataset:** Combines and cleans data from PhysioNet 2016 & 2022 heart sound datasets.
- **Audio Preprocessing:** Standardizes, filters, and normalizes PCG signals for robust model input.
- **Feature Extraction:** Converts audio into fixed-size Mel spectrograms for deep learning.
- **Leakage-Free Training:** Patient-wise data split to prevent information leakage.
- **Deep Learning Model:** CNN architecture trained with class weighting and early stopping.
- **Explainability:** S1/S2 segmentation, GradCAM visualizations, and confidence scores for each prediction.
- **Modern Web App:** Streamlit-based UI for easy interaction and visualization.

---

## 📁 Project Structure

```
├── app.py                        # Streamlit web app for murmur detection & explainability
├── implementation.ipynb          # Full data pipeline, training, and analysis notebook
├── final_training_dataset.csv    # Final dataset for model training
├── preprocessed_dataset.csv      # Cleaned audio metadata
├── unified_murmur_dataset.csv    # Unified dataset from PhysioNet 2016 & 2022
├── model/
│   └── murmur_cnn_best.keras     # Trained CNN model
├── processed_audio/              # Cleaned audio files
├── spectrograms/                 # Mel spectrogram .npy files
├── 2016/, 2022/                  # Raw PhysioNet datasets
└── RHD_detection/                # Python virtual environment
```

---

## 🚀 Pipeline Overview

1. **Dataset Collection & Organization**
   - Merges PhysioNet 2016 & 2022 datasets
   - Converts labels to Normal/Murmur
   - Removes duplicates and validation data
   - Output: `unified_murmur_dataset.csv`

2. **Audio Preprocessing**
   - Resamples to 2000 Hz, bandpass filters (20–400 Hz), normalizes
   - Removes corrupt/short files
   - Output: `processed_audio/`, `preprocessed_dataset.csv`

3. **Segmentation & Feature Extraction**
   - Splits audio into 3s segments
   - Converts to 128-band Mel spectrograms
   - Output: `spectrograms/`, `final_training_dataset.csv`

4. **Model Training**
   - Patient-wise split, class weighting
   - CNN model (Conv2D, BatchNorm, Pooling, Dense)
   - Output: `model/murmur_cnn_best.keras`

5. **Evaluation & Explainability**
   - Metrics: Accuracy, Recall, AUC
   - Confusion matrix, ROC curve
   - S1/S2 segmentation, GradCAM heatmaps

6. **Web App**
   - Upload PCG audio, visualize predictions, and explanations

---

## 🛠️ How to Run

1. **Set up Python environment**
   - Activate the virtual environment in `RHD_detection/` or create a new one
   - Install dependencies:
     ```bash
     pip install -r requirements.txt
     ```

2. **Run the Streamlit app**
   ```bash
   streamlit run app.py
   ```

3. **Explore the notebook**
   - Open `implementation.ipynb` for full pipeline, code, and analysis

---

## 📦 Dependencies
- Python 3.8+
- TensorFlow, Keras
- NumPy, Pandas
- Librosa, SoundFile
- Matplotlib, Seaborn
- Streamlit

---

## 📚 References
- [PhysioNet 2016 Challenge](https://physionet.org/content/challenge-2016/1.0.0/)
- [PhysioNet 2022 Challenge](https://physionet.org/content/challenge-2022/1.0.0/)

---

## 👩‍⚕️ Clinical Disclaimer
This tool is for research and educational purposes only. It is not intended for clinical diagnosis or patient care without validation by qualified medical professionals.
