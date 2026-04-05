# HDMIBabelfish

**Real-Time Japanese-to-English Translation for Console Games on Edge Devices**

> **Pattern Recognition Lab — Friedrich-Alexander-Universität Erlangen-Nürnberg (FAU)**
> [PRLab-FAU](https://lme.tf.fau.de/)

---

> **📄 Paper:** This work has been accepted at **[IEEE ICME 2026](https://2026.ieeeicme.org/)** (July 2026).

---

## What is HDMIBabelfish?

HDMIBabelfish is a latency-aware, fully on-device pipeline that captures live HDMI video from a game console, detects Japanese on-screen text, translates it to English using a fine-tuned neural machine translation model and renders English subtitle overlays in real time all without any cloud connection.

The system runs entirely on an **NVIDIA Jetson Orin NX** (and also on a standard desktop PC with an RTX GPU). It achieves **33.5 FPS** with a mean per-frame latency of **14.9 ms** on Jetson Orin NX.

---

## Supported Modes

The pipeline has three entry points depending on your input source:

| Mode | Script | Input Source |
|------|--------|--------------|
| **Nintendo Switch** | `pipeline/jetson_nintendo.py` | Live HDMI via HD60 S+ capture card |
| **PlayStation 3** | `pipeline/jetson_ps3.py` | Live HDMI via HD60 S+ capture card |
| **Video File** | `pipeline/jetson_video.py` | Pre-recorded `.mp4` / `.mov` video file |

---

## Repository Structure

```
HDMIBabelfish/
│
├── pipeline/                                    # ★ Main runnable code
│   ├── jetson_nintendo.py                       # Mode 1: Nintendo Switch (live HDMI)
│   ├── jetson_ps3.py                            # Mode 2: PlayStation 3 (live HDMI)
│   ├── jetson_video.py                          # Mode 3: Pre-recorded video file
│   └── models/
│       ├── tracking/
│       │   └── sort.py                          # SORT multi-object tracker
│       ├── object_detection/
│       │   └── yolo11n_text_detection.pt        # Fine-tuned YOLOv11-nano
│       └── translation/
│           └── marian_opus_ja_en_finetuned/     # Fine-tuned MarianMT model
│
├── docker_setup/                                # Docker environment setup
│   ├── setup_environment.sh
│   ├── install_nintendo_dependencies.sh
│   └── requirements_all.txt
│
├── training/
│   ├── detection/                               
│   │   ├── scratch/
│   │   │   ├── YOLOv8/
│   │   │   └── YOLOv11_nano/
│   │   └── transfer_learning/
│   │       ├── YOLOv5/
│   │       ├── YOLOv8/
│   │       └── YOLOv11/                         # Final model
│   └── translation/
│       └── finetune_Marian_OPUS.py              # Fine-tuning on JESC corpus                       
│
├── LICENSE
└── README.md
```

---

## Hardware Requirements

### Option A — NVIDIA Jetson Orin NX (Reference Platform)
- NVIDIA Jetson Orin NX (8 GB or 16 GB)
- Elgato HD60 S+ HDMI capture card (or equivalent)
- HDMI cable from console to capture card
- Docker (JetPack 5.x or 6.x)

### Option B — Desktop PC
- NVIDIA RTX-class GPU (8 GB+ VRAM recommended)
- HDMI capture card (for live modes) or video file (for video mode)
- Linux (Ubuntu 20.04 / 22.04)

---

## Quick Start

### 1. Clone the repo

```bash
git clone https://github.com/PRLab-FAU/HDMIBabelfish.git
cd HDMIBabelfish
```

### 2. Set up the Docker environment

```bash
cd docker_setup
bash setup_environment.sh
```

### 3. Download the models

Download the pre-trained models from HuggingFace and place them in `pipeline/models/`:

| Model | HuggingFace |
|-------|-------------|
| YOLOv11-nano (JRPG fine-tuned) | [ThreeSwordAI/yolo11n-jrpg-text-detection](https://drive.google.com/file/d/1Dip_Njjoj46qSsz8q_wpHWvbBrkbyKZJ/view?usp=sharing) |
| Marian OPUS ja→en (fine-tuned) | [ThreeSwordAI/marian-opus-ja-en-jesc-finetuned](https://drive.google.com/file/d/1Yfh6UDd2Vi5Vbhk01_ftuo0uPapCIH_5/view?usp=sharing) |

---

## Running the Pipeline

### Mode 1 — Nintendo Switch (Live HDMI)

```bash
python pipeline/jetson_nintendo.py
```

### Mode 2 — PlayStation 3 (Live HDMI)

```bash
python pipeline/jetson_ps3.py
```

### Mode 3 — Video File

```bash
python pipeline/jetson_video.py
```

---

## Authors

**Mahfuzur Rahman Chowdhury** and **Andreas Maier**
Pattern Recognition Lab (PRLab), Friedrich-Alexander-Universität Erlangen-Nürnberg (FAU), Germany
`{mahfuzur.rahman.chowdhury, andreas.maier}@fau.de`

---

## License

This project is released under the [MIT License](LICENSE).

---

## Acknowledgements

- [SORT](https://github.com/abewley/sort) — Simple Online and Realtime Tracking
- [Ultralytics YOLO](https://github.com/ultralytics/ultralytics)
- [Helsinki-NLP / MarianMT OPUS](https://huggingface.co/Helsinki-NLP)
- [JESC Corpus](https://nlp.stanford.edu/projects/jesc/) — Japanese-English Subtitle Corpus
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) 
- [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)