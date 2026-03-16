# SanketSpeak 🖐️🗣️

**A Raspberry Pi–Based Sign Language to Speech Translation System**

SanketSpeak is an assistive technology project designed to translate Indian Sign Language (ISL) gestures into audible speech in real-time. By leveraging deep learning at the edge, the system provides an offline, portable solution for inclusive communication in public spaces.

---

## 📢 Current Project Status: Software & Model Validation

**Current Milestone:** The AI core and model architecture are fully developed and validated.
**Hardware Integration:** Development is currently transitioning from the software environment to physical hardware. **Hardware integration (Raspberry Pi, Camera, and Speaker) is scheduled to take place in the upcoming days.**

---

## Project Overview

Sign language is a complete linguistic system, but its lack of universal understanding creates a communication barrier. SanketSpeak solves this by:

1.  **Capturing** video sequences of dynamic signs.
2.  **Processing** temporal features using a custom **Attention-based CNN-LSTM** model.
3.  **Synthesizing** speech output for the listener.

## Model Architecture

The core of SanketSpeak is a hybrid deep learning pipeline optimized for performance on resource-constrained hardware:

- **Spatial Backbone:** `MobileNetV2` (Pre-trained on ImageNet) extracts high-level spatial features from video frames.
- **Temporal Modeling:** A **Bidirectional LSTM** (BiLSTM) captures the motion and sequence of the sign.
- **Attention Mechanism:** A custom self-attention layer dynamically weights critical frames, allowing the model to focus on the "peak" of a gesture while ignoring background noise.

## Performance

The model was trained on the **INCLUDE-50** dataset and fine-tuned on custom ISL videos.

- **Training Accuracy:** 99%
- **Validation Accuracy:** 95.00%
- **Inference Speed:** Real-time (approx. 30 FPS)

## Tech Stack

- **Languages:** Python 3.9+
- **Deep Learning:** TensorFlow, Keras
- **Computer Vision:** OpenCV, MediaPipe
- **Target Hardware:** Raspberry Pi 4 (Edge Inference)
- **Audio:** pyttsx3 (Offline Text-to-Speech)

## Repository Structure

```text
├── models/               # Saved .h5 and .tflite model files
├── data_processing/      # Scripts for frame extraction and normalization
├── training/             # Jupyter notebooks/Scripts for CNN-LSTM training
├── README.md             # Project documentation
└── requirements.txt      # Python dependencies


```
