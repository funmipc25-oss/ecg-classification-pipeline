# ecg-classification-pipeline
ECG preprocessing, feature extraction and baseline classifier (MSc project)
linkedin: https://www.linkedin.com/in/funmi-amusa/
 Project Summary
This project demonstrates a reproducible **ECG signal-processing and classification pipeline** developed as part of my MSc Health Technology coursework.  
It includes **preprocessing**, **feature extraction**, and a **baseline machine-learning model** to classify ECG signals into normal and abnormal patterns.

Tools & Libraries
- **Python** (pandas, NumPy, SciPy, scikit-learn, matplotlib)
- **Jupyter Notebook**
- **Git / GitHub**
- **Power BI** (for optional data visualisation)

Key Steps
1. **Preprocessing:** Bandpass filter (0.5–40 Hz), notch filter (50 Hz), epoching and artefact rejection  
2. **Feature extraction:** RMS, spectral entropy, band-power features (delta–beta)  
3. **Model training:** Baseline Random Forest classifier with stratified 5-fold cross-validation  
4. **Evaluation:** Accuracy, precision, recall, and visualisation of confusion matrix  
