This is an OpenCV-based image processing project containing multiple demonstration programs, each showcasing different image processing techniques and algorithms. Below is the README content of this project.

---

# OpenCV200Project

This is an OpenCV-based image processing project containing multiple demonstration programs, each illustrating different image processing techniques and algorithms.

## Project Structure

- **images/**: Contains various image files used for testing and demonstration.
- **program/**: Contains multiple Python scripts, each demonstrating different image processing techniques and algorithms.

## Features

- **Image Processing**: Includes filtering, edge detection, image enhancement, etc.
- **Image Transformations**: Includes Fourier Transform, Radon Transform, etc.
- **Image Segmentation**: Includes region growing, GraphCut, etc.
- **Feature Extraction**: Includes LBP, HOG, etc.
- **Object Detection**: Includes non-maximum suppression, etc.

## Usage

1. Install OpenCV:
   ```bash
   pip install opencv-python
   ```

2. Run demonstration programs:
   ```bash
   python program/cvDemoXXX.py
   ```

## Sample Code

Below are some sample code snippets:

### Mouse Interaction
```python
def onMouseAction(event, x, y, flags, param):  # Mouse interaction (left click to select point, right click to finish)
    # Your code here
```

### Image Filtering
```python
def ideaLPF(height, width, radius=10):  # Ideal low-pass filter
    # Your code here
```

### Image Segmentation
```python
def regional_growth(img, seeds, thresh=5):
    # Your code here
```

## Contribution Guidelines

Contributions of code and documentation are welcome. Please submit a Pull Request or report an issue.

## License

This project is licensed under the MIT License. See the LICENSE file for details.