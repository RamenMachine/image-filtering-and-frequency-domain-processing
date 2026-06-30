# Image Filtering & Frequency-Domain Processing

Spatial and frequency-domain image filtering implemented from scratch on classic computer-vision test images (Barbara, boat) and MNIST digit preprocessing.

## What I Built
Two lab assignments: Lab 1 covers 1D discrete-time signals and moving-average filters; Lab 2 implements 2D convolution-based spatial filters (box, Sobel, edge detection) and FFT-based frequency-domain filtering on grayscale images.

## What I Learned
- 2D convolution from scratch: sliding-kernel dot products, padding modes (zero/reflect)
- Spatial vs frequency-domain equivalence: convolution theorem (circular convolution = pointwise multiply in DFT)
- Sobel operator for edge detection; relationship between first-derivative filters and edge magnitude
- How image resolution quartering via strided sampling is equivalent to a low-pass filter + downsample

## Skills & Tools Used
`Python` `NumPy` `Matplotlib` `OpenCV` `signal-processing` `image-processing` `FFT`

## Key Visualizations
- Original → grayscale → edge-magnitude pipeline for Barbara and boat images
- Frequency spectrum (log-magnitude DFT) before and after low-pass filtering

## Results
- Sobel edge detector correctly highlights structural edges in Barbara image
- FFT low-pass filter removes high-frequency noise while preserving image structure

## Real-World Applicability
Image filtering is the foundation of computer vision preprocessing pipelines, medical imaging (denoising MRI/CT scans), and convolutional neural network receptive field design.

## How to Run
```bash
pip install -r requirements.txt
python lab1.py   # signal filtering lab
python lab2.py   # image filtering lab
```
