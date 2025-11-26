# 🔊 Deep Audio CNN Classifier

End-to-end project for **training, deploying, and visualizing** a convolutional neural network (CNN) for audio classification.  
The model is trained from scratch in **PyTorch** and served via **FastAPI** with a modern **Next.js + React** dashboard.

Based on the excellent tutorial by [Andreas Trolle](https://www.youtube.com/watch?v=KLYfwigQPuY), adapted and extended for my own learning and portfolio.

---

## 📌 Overview

This project trains a **ResNet-style audio CNN** to classify short audio clips (e.g., dog barks, birds, ambient sounds).  
The pipeline includes:

- Converting raw audio to **Mel Spectrograms**
- Training a CNN with **residual blocks**
- Applying **data augmentation** (Mixup, time/frequency masking)
- Serving the model with **GPU-backed Modal** + **FastAPI**
- Building a **Next.js/React** dashboard to upload audio, view spectrograms, and inspect model feature maps

---

## 🧱 Features

- 🎧 **Deep Audio CNN** for environmental sound classification  
- 🧩 **ResNet-style architecture** with residual blocks  
- 🎚️ **Mel Spectrogram** preprocessing (audio → image)  
- 🔀 **Data augmentation**: Mixup, time masking, frequency masking  
- ⚡ **GPU inference with Modal** (serverless)  
- 🌐 **FastAPI** inference endpoint  
- 📊 **TensorBoard** integration for training metrics  
- 🖼️ **Feature map visualization** to see what the CNN “hears”  
- 💻 **Next.js + React** dashboard with Tailwind + shadcn UI components  

---

## 🛠️ Tech Stack

**Backend**

- Python 3.12+
- PyTorch
- Torchaudio / librosa
- FastAPI
- Modal (GPU serverless inference)
- TensorBoard

**Frontend**

- Next.js
- React
- TypeScript
- Tailwind CSS
- shadcn/ui

---

## 📂 Project Structure

```bash
audio-cnn/
│
├── main.py                 # Modal entrypoint / FastAPI app
├── model.py                # CNN architecture (ResNet-style)
├── train.py                # Training loop & data pipeline
├── requirements.txt        # Python dependencies
│
├── audio-cnn-visualisation/
│   ├── app/                # Next.js app routes
│   ├── components/         # React UI components
│   ├── public/             # Static assets
│   └── package.json
│
├── theory.excalidraw       # Architecture diagrams
├── thumbnail.png           # Project thumbnail
└── README.md
