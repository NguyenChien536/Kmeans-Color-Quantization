# K-means Color Quantization

<p align="center">
  <strong>A small desktop application that reduces an image's color palette using K-means clustering.</strong><br>
  Load an image, choose the number of representative colors, preview the result and save the quantized image.
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="NumPy" src="https://img.shields.io/badge/NumPy-Vectorized%20Math-013243?style=flat-square&logo=numpy">
  <img alt="Pillow" src="https://img.shields.io/badge/Pillow-Image%20Processing-6D8B74?style=flat-square">
  <img alt="Tkinter" src="https://img.shields.io/badge/Tkinter-Desktop%20GUI-4B6EAF?style=flat-square">
</p>

## What it does

Color quantization replaces the original colors of an image with a smaller set of representative colors. This project treats each RGB pixel as a point in a three-dimensional color space and uses K-means to group similar pixels.

## Visual pipeline

![K-means color quantization pipeline](assets/architecture.svg)

The repository includes a sample image at `assets/image.jpg`, which can be opened in the desktop application:

<p align="center">
  <img src="assets/image.jpg" alt="Sample image asset included in the repository" width="68%">
</p>

*The image above is the input asset shipped with the repository, not a generated before/after result.*

## Features

- Browse and load an image through a Tkinter desktop interface.
- Convert the image into RGB pixel data using Pillow and NumPy.
- Choose the target number of color clusters.
- Assign each pixel to its nearest centroid.
- Update cluster centroids iteratively until convergence or the iteration limit.
- Preview the original and quantized image in the GUI.
- Save the quantized result as an image file.
- Use a fixed random seed for repeatable centroid initialization.

## How K-means is used

For every pixel (x_i), the algorithm assigns it to the nearest centroid:

```text
label(x_i) = argmin_j distance(x_i, centroid_j)
```

Each centroid is then updated to the mean RGB value of the pixels assigned to its cluster. The process repeats until the centroid movement falls below the configured tolerance or the maximum number of iterations is reached.

The implementation is in `src/kmeans_clustering.py`. It uses NumPy broadcasting for pixel-to-centroid distance calculations.

## Tech stack

| Library / Tool | Responsibility |
|---|---|
| Python | Application logic |
| NumPy | RGB arrays, vectorized distance calculation and centroid updates |
| Pillow | Image loading, RGB conversion, preview image creation and saving |
| Tkinter | Native desktop GUI |

## Getting started

### Prerequisites

- Python 3
- NumPy
- Pillow
- Tkinter (normally included with standard Python distributions; Linux users may need the OS package)

### Install dependencies

```bash
python -m pip install numpy pillow
```

### Run

From the repository root:

```bash
python src/main.py
```

1. Click **Browse Image** and select an image.
2. Enter the number of colors/clusters.
3. Click **Quantize Image**.
4. Review the quantized preview.
5. Click **Save Quantized Image** to export the result.

## Repository structure

```text
.
├── assets/
│   ├── architecture.svg
│   └── image.jpg
├── docs/
│   └── (project documentation and diagrams)
├── src/
│   ├── main.py
│   ├── gui.py
│   ├── image_processor.py
│   └── kmeans_clustering.py
└── README.md
```

## Implementation notes

- The default cluster count is 8, with a maximum of 100 iterations and a convergence tolerance of (10^{-4}).
- Centroids are initialized by sampling existing pixels without replacement.
- A fixed NumPy random seed is used for repeatability.
- The current implementation is intended as a learning/demo project. Very large images may require substantial memory because the distance matrix is calculated for all pixels and centroids at once.
- Empty clusters and invalid cluster counts should be considered when extending the implementation.

## Possible extensions

- Add input validation for cluster counts and unsupported image files.
- Handle empty clusters explicitly.
- Compare K-means with median cut or octree quantization.
- Add a before/after side-by-side comparison and palette preview.
- Benchmark runtime and visual quality across different image sizes and cluster counts.

## Author

**Nguyen Dinh Chien** · [GitHub](https://github.com/NguyenChien536)
