# VISION 👀

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![YOLOv5](https://img.shields.io/badge/YOLOv5-111F68?logo=yolo&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)

**Visually Intelligent System for Identifying Objects in Nature** is a web app that detects multiple objects in images, videos and a live camera feed, using YOLOv5 and Streamlit.

Final project for CCS40 (BSIT, Year 2) at Angeles University Foundation, by Daguio, Diaz and Tabual.

**Live demo:** https://vision-web.streamlit.app

## Features

- Detection on uploaded images and videos, with samples included
- Live detection from a webcam or a second camera (when run locally)
- Filter by any of the 80 COCO object classes
- Adjustable minimum confidence score
- Annotated results saved with text labels

## Tech stack

| Area | Tools |
|---|---|
| Language | Python 3.9 |
| Web app | Streamlit |
| Object detection | [Ultralytics YOLOv5](https://github.com/ultralytics/yolov5) with the pretrained `yolov5s` model (COCO) |
| Deep learning | PyTorch, torchvision |
| Image and video processing | OpenCV, Pillow |

## Getting started

```bash
git clone https://github.com/EJD222/vision.git
cd vision

python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS or Linux
source .venv/bin/activate

pip install -r yolov5/requirements.txt streamlit "numpy<2"
streamlit run yolov5/vision.py
```

Run the last command from the repository root, because the app loads `data/` and `weights/` from there.

This 2023 code predates PyTorch 2.6 and NumPy 2. `yolov5/requirements.txt` limits PyTorch and `setuptools`, and the command above limits NumPy.

## Project structure

```
vision/
├── data/        sample images and video
├── weights/     pretrained yolov5s model
└── yolov5/      YOLOv5 source
    └── vision.py    the Streamlit app
```

## Credits

The `yolov5/` folder is [Ultralytics YOLOv5](https://github.com/ultralytics/yolov5), distributed under the license in [`yolov5/LICENSE`](yolov5/LICENSE). The app in `yolov5/vision.py` is our own work on top of it.
