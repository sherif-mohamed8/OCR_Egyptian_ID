<div align="center">

# Egyptian ID Card OCR

**Extract structured data from a photo of an Egyptian national ID card, using YOLOv8 and EasyOCR.**

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B?logo=streamlit&logoColor=white)
![YOLOv8](https://img.shields.io/badge/Ultralytics-YOLOv8-0B23A9)
![EasyOCR](https://img.shields.io/badge/EasyOCR-Arabic-2E7D32)

<img src="assets/detection-sample.png" alt="Fields detected on an Egyptian ID card, with personal data covered" width="640">

<sub>Field detection output. Personal data is covered.</sub>

</div>

## Contents

- [Overview](#overview)
- [How it works](#how-it-works)
- [Models](#models)
- [Getting started](#getting-started)
- [Project structure](#project-structure)
- [Limitations](#limitations)
- [Privacy](#privacy)
- [Authors](#authors)
- [Acknowledgments](#acknowledgments)

## Overview

Upload a photo of the front of an Egyptian ID card to the Streamlit app, and it finds the card, locates each field, and returns:

| Field | Source |
| --- | --- |
| First name, second name, full name | Arabic OCR |
| Address | Arabic OCR |
| National ID number | Digit detection model |
| Birth date, governorate, gender | Decoded from the national ID number |

## How it works

```mermaid
flowchart LR
    A[Photo] --> B[Detect and crop card]
    B --> C[Detect fields]
    C --> D[Names and address<br>EasyOCR]
    C --> E[National ID<br>digit detection]
    E --> F[Decode birth date,<br>governorate, gender]
    D --> G[Results]
    F --> G
```

The national ID is read by a dedicated YOLO model that detects each digit, then sorts the digits from left to right. The 14-digit number is decoded as follows:

| Digits | Meaning |
| --- | --- |
| 1 | Century (`2` = 1900s, `3` = 2000s) |
| 2–7 | Birth date (`YYMMDD`) |
| 8–9 | Governorate code |
| 10–13 | Sequence number; digit 13 is odd for male, even for female |
| 14 | Check digit (not verified by the app) |

## Models

All three models are fine-tuned YOLOv8 detectors, trained at an image size of 640.

| File | Purpose | Base | Epochs | Precision | Recall | mAP50 | mAP50-95 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `detect_id_card.pt` | Find the card | YOLOv8n | 40 | 0.975 | 0.979 | 0.994 | 0.947 |
| `detect_odjects.pt` | Find the fields | YOLOv8n | 30 | 0.901 | 0.951 | 0.974 | 0.761 |
| `detect_id.pt` | Read the digits | YOLOv8s | 20 | 0.989 | 0.995 | 0.993 | 0.756 |

These are the validation metrics stored in each checkpoint at training time. They measure detection, not end-to-end text accuracy.

## Getting started

Python 3.11 is recommended.

```bash
git clone https://github.com/sherif-mohamed8/OCR_Egyptian_ID.git
cd OCR_Egyptian_ID
python -m venv venv
```

Activate the environment:

```bash
# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate
```

Install the dependencies and start the app:

```bash
pip install -r requirements.txt
streamlit run APP.py
```

Open <http://localhost:8501>, then upload a card image from the sidebar. EasyOCR downloads its Arabic model the first time the app runs.

On Linux, OpenCV also needs the system package in `packages.txt` (`libgl1`). The repository includes a dev container that installs everything for GitHub Codespaces or VS Code.

### Use it from Python

```python
from utils import detect_and_process_id_card

(first_name, second_name, full_name, national_id,
 address, birth_date, governorate, gender) = detect_and_process_id_card("card.jpg")
```

Run it from the project folder, because the model files are loaded by relative path.

## Project structure

```text
OCR_Egyptian_ID/
├── APP.py                 # Streamlit interface
├── utils.py               # Detection, OCR and national ID decoding
├── detect_id_card.pt      # Card detection model
├── detect_odjects.pt      # Field detection model
├── detect_id.pt           # Digit detection model
├── ocr2.png               # Home page banner
├── assets/                # README images
├── requirements.txt       # Python dependencies
├── packages.txt           # System dependencies
└── .devcontainer/         # Codespaces / VS Code setup
```

## Limitations

- Only the front of the card is processed.
- Birth date, governorate and gender need a readable national ID. If its 14 digits are not all detected, the app shows a warning and returns the other fields.
- The app does not verify that a card is genuine.
- OCR runs on the CPU by default. Set `gpu=True` in `utils.py` to use a CUDA GPU.

## Privacy

ID cards contain sensitive personal data. Process only cards you have permission to use.

- The app saves an annotated copy of the last processed card as `d2.jpg` in the project folder. Git ignores this file, but you should delete it after use.
- Extracted fields are printed to the console.

## Authors

Built together by:

- **Sherif Mohamed**: [GitHub](https://github.com/sherif-mohamed8) · [LinkedIn](https://www.linkedin.com/in/sherif-mohamed8) · [Email](mailto:sherif.mohamed82004@gmail.com)
- **Ahmed Noshy**: [GitHub](https://github.com/NASO7Y)

The project was first published at [NASO7Y/OCR_Egyptian_ID](https://github.com/NASO7Y/OCR_Egyptian_ID).

## Acknowledgments

- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) (AGPL-3.0)
- [EasyOCR](https://github.com/JaidedAI/EasyOCR)
- [Streamlit](https://streamlit.io/)
