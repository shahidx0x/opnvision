# opnvision

Hands-on computer vision experiments with OpenCV, one topic per branch.
Each experiment ships runnable code, short documentation, and a mathematical
analysis that checks OpenCV's results against the underlying formulas.

## Setup

```bash
pip install -r requirements.txt
```

Tested with Python 3.14, OpenCV 4.13, NumPy 2.3.

## How the repo is organized

- Every topic lives on its own branch, named `NN-topic-name`.
- Each topic folder holds:
  - `main.py`: the experiment. Run it from the repo root.
  - `README.md`: what it does, the math behind it, and the measured results.
  - `outputs/`: images the script generates.
- When a topic is finished, its branch is merged into `main` with `--no-ff`.
  The branch stays, so each topic's history can still be browsed on its own.

## Experiments

None published yet.

## Roadmap

1. Image basics
2. Filtering: convolution, blur, sharpen, threshold, morphology
3. Edges and contours: gradients, Canny, contour moments
4. Features: ORB/SIFT keypoints, matching, homography, panorama
5. Color tracking: HSV masks on live video
6. Detection: Haar cascades, then deep-learning detectors
7. Motion: background subtraction, optical flow
8. Geometry: perspective transforms, camera calibration
