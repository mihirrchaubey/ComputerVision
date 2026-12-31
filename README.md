# Computer Vision

These notebooks are my college lab experiments on classical image processing and computer
vision, written in Python with OpenCV and scikit-image. The outputs are saved in the notebooks, so they can be read on
GitHub without running anything.

## Experiments

| Notebook | Topic | What it covers |
|---|---|---|
| [CV_1](CV_1.ipynb) | Image basics | reflection, resizing, rotation, shearing, translation, negatives, adding and subtracting images, simple patterns, distance measures |
| [ComputerVision2](ComputerVision2.ipynb) | Morphological operations | thresholding, dilation, erosion, opening, closing, gradient, top-hat |
| [CV_3](CV_3%20%282%29.ipynb) | Texture features with GLCM | contrast, correlation, energy, homogeneity and dissimilarity on image patches, simple segmentation |
| [CV_5_1](CV_5_1.ipynb) | Image registration, part 1 | SIFT keypoints and brute-force matching |
| [CV_5.2](CV_5.2.ipynb) | Image registration, part 2 | ratio test, homography with RANSAC, perspective warp |

## What the results show

- **Distance measures:** all points within a fixed distance of a centre form a circle for
  Euclidean, a square for chessboard and a diamond for Manhattan distance.
- **Morphology:** erosion separates circles that touch each other. Opening removes the
  small specks around a fingerprint, but also breaks some of the ridges. On a head scan,
  dilation minus erosion gives the outlines.
- **Texture:** the cameraman image is split into 2500 patches of 10x10 pixels. Sky patches
  are smooth, with high homogeneity and low dissimilarity, and grass patches are rougher.
  Hand-picked limits on texture and brightness separate the two fairly well, with some
  wrong patches among the buildings.
- **Registration:** in part 1, several of the ten best matches are clearly wrong. Part 2
  keeps a match only if it is much better than the second best, then uses RANSAC to ignore
  the remaining bad ones. The first photo is then warped to line up with the front of the
  computer in the second.

## Running the notebooks

```bash
pip install notebook opencv-python scikit-image scikit-learn numpy matplotlib pandas
jupyter notebook
```

`CV_3` runs as it is, because its image comes with scikit-image. The input images for the
other notebooks are not in this repo, so put your own next to the notebooks, using the file
names in the code. `CV_5_1` opens image windows, so it needs a desktop.
