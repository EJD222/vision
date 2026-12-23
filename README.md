<a id="readme-top"></a>

[![Stargazers][stars-shield]][stars-url]
[![Forks][forks-shield]][forks-url]
[![Issues][issues-shield]][issues-url]

<div align="center">
  <h1>VISION 👀</h1>
  <p>
    Visually Intelligent System for Identifying Objects in Nature
    <br />
    <br />
    <a href="https://vision-web.streamlit.app">View Demo</a>
    &middot;
    <a href="https://github.com/EJD222/vision/issues">Report Bug</a>
  </p>
</div>

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#project-structure">Project Structure</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

## About The Project

VISION is a web app that detects multiple objects in images, videos and a live camera feed, using YOLOv5 and Streamlit.

It was our final project for CCS40 (BSIT, Year 2) at Angeles University Foundation, by Daguio, Diaz and Tabual.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

[![Python][python-shield]][python-url]
[![Streamlit][streamlit-shield]][streamlit-url]
[![PyTorch][pytorch-shield]][pytorch-url]
[![YOLOv5][yolo-shield]][yolo-url]
[![OpenCV][opencv-shield]][opencv-url]

| Area | Tools |
|---|---|
| Language | Python 3.9 |
| Web app | Streamlit |
| Object detection | Ultralytics YOLOv5 with the pretrained `yolov5s` model (COCO) |
| Deep learning | PyTorch, torchvision |
| Image and video processing | OpenCV, Pillow |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

### Prerequisites

- Git
- Python 3.9
- A webcam, only for live detection

### Installation

1. Clone the repo
   ```sh
   git clone https://github.com/EJD222/vision.git
   cd vision
   ```
2. Create and activate a virtual environment
   ```sh
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS or Linux
   source .venv/bin/activate
   ```
3. Install the dependencies
   ```sh
   pip install -r yolov5/requirements.txt streamlit "numpy<2"
   ```
4. Run the app from the repository root, because it loads `data/` and `weights/` from there
   ```sh
   streamlit run yolov5/vision.py
   ```

This 2023 code predates PyTorch 2.6 and NumPy 2. `yolov5/requirements.txt` limits PyTorch and `setuptools`, and step 3 limits NumPy.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Usage

1. Choose **Image**, **Video** or **Live Feed** detection in the sidebar.
2. Upload a file, or use the sample provided. Live feed needs the app running locally.
3. Optionally pick which of the 80 COCO classes to detect and set the minimum confidence score.
4. Click **Detect**. Annotated results are saved with text labels.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Project Structure

```
vision/
├── data/        sample images and video
├── weights/     pretrained yolov5s model
└── yolov5/      YOLOv5 source
    └── vision.py    the Streamlit app
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## License

The `yolov5/` folder is Ultralytics YOLOv5, distributed under the GNU GPL v3.0. See [`yolov5/LICENSE`](yolov5/LICENSE).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contact

EL-J Diaz: [@EJD222](https://github.com/EJD222)

Project link: [https://github.com/EJD222/vision](https://github.com/EJD222/vision)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Acknowledgments

- [Ultralytics YOLOv5](https://github.com/ultralytics/yolov5), which the app in `yolov5/vision.py` is built on
- [Streamlit](https://streamlit.io)
- [Best-README-Template](https://github.com/othneildrew/Best-README-Template)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

[stars-shield]: https://img.shields.io/github/stars/EJD222/vision.svg?style=for-the-badge
[stars-url]: https://github.com/EJD222/vision/stargazers
[forks-shield]: https://img.shields.io/github/forks/EJD222/vision.svg?style=for-the-badge
[forks-url]: https://github.com/EJD222/vision/network/members
[issues-shield]: https://img.shields.io/github/issues/EJD222/vision.svg?style=for-the-badge
[issues-url]: https://github.com/EJD222/vision/issues
[python-shield]: https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white
[python-url]: https://www.python.org
[streamlit-shield]: https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white
[streamlit-url]: https://streamlit.io
[pytorch-shield]: https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white
[pytorch-url]: https://pytorch.org
[yolo-shield]: https://img.shields.io/badge/YOLOv5-111F68?style=for-the-badge&logo=yolo&logoColor=white
[yolo-url]: https://github.com/ultralytics/yolov5
[opencv-shield]: https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white
[opencv-url]: https://opencv.org
