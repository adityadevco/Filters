# Filters

An augmented reality project that generates an interactive portal in the camera feed using real-time hand tracking. Through a natural gesture, the user can switch between 8 distinct visual filters rendered live inside the portal.

---

## Features

- Real-time hand tracking via MediaPipe Hands.
- Perspective portal dynamically built from the index finger and thumb tips of both hands.
- Eight visual filters applied exclusively within the portal area.
- Filter switching via gesture: bringing the hands together triggers a transition to the next filter in the sequence.
- Hysteresis system to prevent accidental switching caused by tracking jitter or imprecision.

## Included filters

| Filter | Description |
|--------|-------------|
| `filtro_grid` | Grid overlay on the original image |
| `filtro_1` | Duotone segmented by luminosity thresholds |
| `filtro_2` | Black and white halftone dot pattern |
| `filtro_3` | Chromatic aberration with RGB channel separation |
| `filtro_5` | Thermal camera simulation via colormap |
| `filtro_6` | Vintage sepia style with vignette and grain |
| `filtro_blanco` | Frosted glass effect over the image |
| `filtro_rosa` | Pink-magenta duotone halftone |

## Installation

Clone the repository:

```bash
git clone https://github.com/adityadevco/Filters.git
cd Filters
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it:

```bash
venv\Scripts\activate      # Windows
source venv/bin/activate   # macOS / Linux
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Usage

```bash
python main.py
```

With the camera active, raise both hands with your index finger and thumb extended: the portal is automatically generated between them. Bring them together to "close" and advance to the next filter in the list. Press **`q`** with the window active to end execution.

## Project structure

```
Filters/
├── main.py             Entry point: capture loop and filter cycling
├── hand_tracking.py    Detection of extended fingers from landmarks
├── geometry.py         Portal geometry and closing-gesture detection
├── filters.py          Definition of the eight available filters
├── requirements.txt
└── README.md
```

## Extending the project

To add a new filter, simply define a function in `filters.py` that receives a crop in BGR format (`numpy.ndarray`) and returns a crop of the same size:

```python
def filtro_nuevo(roi: np.ndarray) -> np.ndarray:
    return roi
```

Then add it to the `FILTROS` list at the end of the file. The filter cycle automatically adjusts to the number of elements in that list.

## Tech stack

- Python 3.10
- OpenCV
- MediaPipe
- NumPy

## License

This project is distributed under the MIT license.
