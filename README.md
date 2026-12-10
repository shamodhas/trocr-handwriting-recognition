<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e1b4b,50:6366f1,100:a855f7&height=210&section=header&text=TrOCR%20Handwriting%20OCR&fontSize=56&fontColor=ffffff&fontAlignY=38&desc=Fine-Tuned%20Transformer%20Vision-Encoder%20Text-Decoder%20for%20Handwritten%20Recognition&descAlignY=63&descSize=16" width="100%" />

<br/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=20&duration=2500&pause=1000&color=A855F7&center=true&vCenter=true&width=750&height=42&lines=Microsoft+TrOCR+Fine-Tuning+%E2%80%A2+Vision+Transformer+%2B+RoBERTa;Handwritten+Text+%26+Medical+Prescription+Transcription+Pipeline" alt="Typing SVG" />
</a>

<br/><br/>

<p>
  <img src="https://img.shields.io/badge/MODEL-MICROSOFT_TROCR-6366f1?style=for-the-badge&labelColor=0d1117" />
  <img src="https://img.shields.io/badge/FRAMEWORK-PYTORCH_%2B_TRANSFORMERS-a855f7?style=for-the-badge&labelColor=0d1117" />
  <img src="https://img.shields.io/badge/NOTEBOOK-GOOGLE_COLAB-f59e0b?style=for-the-badge&labelColor=0d1117" />
  <img src="https://img.shields.io/badge/TASK-HANDWRITING_OCR-10b981?style=for-the-badge&labelColor=0d1117" />
</p>

<br/>

<img src="https://skillicons.dev/icons?i=py,pytorch&theme=dark" />
<br/><br/>
<img src="https://img.shields.io/badge/HuggingFace%20Transformers-21262d?style=flat-square&logo=huggingface&logoColor=FFD21E" />
<img src="https://img.shields.io/badge/Vision%20Transformer%20(ViT)-21262d?style=flat-square" />
<img src="https://img.shields.io/badge/Seq2Seq%20Beam%20Search-21262d?style=flat-square" />
<img src="https://img.shields.io/badge/PIL%20%26%20Image%20Preprocessing-21262d?style=flat-square" />

</div>

<br/>

---

## 🧠 Overview

**TrOCR Handwriting Recognition** is a deep learning OCR fine-tuning and inference pipeline built on **Microsoft's TrOCR (Transformer-based Optical Character Recognition)** architecture. By pairing a pre-trained **Vision Transformer (ViT / BEiT)** image encoder with an autoregressive **RoBERTa** text decoder, this model transcribes complex cursive handwriting and unstructured medical prescriptions without requiring legacy CNN-RNN CTC pipelines.

> **Ecosystem Integration:** This fine-tuned OCR engine serves as the core handwriting transcription component for the [`ai-smart-healthcare-prescription-verification`](https://github.com/shamodhas/ai-smart-healthcare-prescription-verification) platform.

---

## 🏗️ TrOCR Vision-to-Text Architecture

```text
  ┌───────────────────────────┐
  │   Handwritten Input Image │   [ samples/ • Cursive & Prescription Scans ]
  │   Resize & RGB Normalize  │   TrOCRProcessor Feature Extraction
  └─────────────┬─────────────┘
                │  Fixed-Size Image Patches
                ▼
  ┌───────────────────────────┐
  │   Vision Transformer (ViT)│   [ Visual Patch Encoder ]
  │   Self-Attention Layers   │   Contextual Visual Embeddings
  └─────────────┬─────────────┘
                │  Cross-Attention Keys & Values
                ▼
  ┌───────────────────────────┐
  │   RoBERTa Text Decoder    │   [ Autoregressive Sequence Generation ]
  │   Beam Search Decoding    │   Transcribed Digital Text Output
  └───────────────────────────┘
```

---

## ✨ Key Highlights

| Feature | Description |
| :--- | :--- |
| **👁️ End-to-End Transformer OCR** | Replaces traditional CNN + BiLSTM + CTC architectures with unified Vision-Language attention. |
| **🎯 Domain-Specific Fine-Tuning** | Fine-tuned via `Seq2SeqTrainer` in `TrOCR_Handwriting_FineTune.ipynb` for challenging handwritten scripts. |
| **☁️ Reproducible Colab Workflow** | Ready-to-run Google Colab notebook supporting GPU-accelerated training and inference benchmarking. |
| **🧪 Curated Visual Test Suite** | Includes benchmark handwriting samples (`samples/`) for rapid qualitative evaluation. |

---

## 📁 Repository Structure

```text
trocr-handwriting-recognition/
├── TrOCR_Handwriting_FineTune.ipynb  # Complete data prep, fine-tuning & inference notebook
├── samples/                          # Benchmark handwritten test images
│   ├── test.png
│   ├── test_image.jpeg
│   └── test_image.png
├── README.md                         # Project architecture & documentation
└── .gitignore                        # Checkpoint & environment exclusions
```

---

## 🚀 Quick Start

### 1. Run in Google Colab
Open `TrOCR_Handwriting_FineTune.ipynb` in **Google Colab**, select a **T4 GPU** runtime, and execute the cells sequentially to fine-tune or run inference on custom handwritten images.

### 2. Local Inference Setup
```bash
# 1. Clone the repository
git clone https://github.com/shamodhas/trocr-handwriting-recognition.git
cd trocr-handwriting-recognition

# 2. Install PyTorch, HuggingFace Transformers & Pillow
pip install torch torchvision transformers pillow jupyter

# 3. Launch Jupyter Notebook
jupyter notebook TrOCR_Handwriting_FineTune.ipynb
```

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e1b4b,50:6366f1,100:a855f7&height=90&section=footer" width="100%" />
  <sub>Architected &amp; fine-tuned by <a href="https://shamodha.com"><b>Shamodha Sahan</b></a></sub>
</div>