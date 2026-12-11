# 🖼️ Image Processing Pipeline — Python, NumPy, Pillow & SciPy

A Python-based image processing project that loads images and applies common image transformations and filters using NumPy, Pillow, SciPy, and Matplotlib. It demonstrates practical image manipulation with array operations and scientific image-processing functions—without using deep learning.

## 🚀 Features

- Convert RGB images to grayscale
- Adjust image brightness
- Flip images horizontally
- Rotate images 90° counter-clockwise
- Apply Gaussian blur to smooth grayscale images
- Sharpen grayscale images using a convolution kernel
- Detect edges using Sobel gradients
- Display original and processed images with Matplotlib
- Process multiple input images in one run

## 🛠️ Tech Stack

- **Python 3.10+** — project implementation
- **NumPy** — image arrays, pixel-level operations, brightness adjustment, flipping, and rotation
- **Pillow** — loading images and converting them to RGB
- **SciPy** — Gaussian filtering, convolution, and Sobel edge detection
- **Matplotlib** — displaying images and processing results

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/nikhil-kumar-210h/image-processing-pipeline.git
cd image-processing-pipeline
```

Install the project dependencies:

```bash
pip install -r requirements.txt
```

## ▶️ Usage

1. Place the input images in the `images/` directory.
2. Open `main.py` and update the image paths and corresponding names if needed.
3. Run the script:

```bash
python main.py
```

The default input list in `main.py` is:

```python
imag = ["images/indoor.jpg", "images/cow.jpg", "images/sunset.jpg"]
names = ["indoor", "cow", "sunset"]
```

Make sure each path points to an image file that exists in the `images/` directory.

## 🎨 Filters and Functions

| Function | Description |
|---|---|
| `load_image(path)` | Loads an image, converts it to RGB, and returns a NumPy array. |
| `to_grayscale(img_array)` | Converts RGB values to grayscale using the weighted formula (0.299R + 0.587G + 0.114B). |
| `adjust_brightness(img_array, factor)` | Adjusts brightness; values above 1 make the image brighter, while values below 1 make it darker. |
| `flip_horizontal(img_array)` | Flips an image horizontally. |
| `rotate_90(img_array)` | Rotates an image 90 degrees counter-clockwise. |
| `apply_blur(img, sigma)` | Converts the image to grayscale and applies a Gaussian filter; a larger sigma produces stronger smoothing. |
| `apply_sharpen(img)` | Converts the image to grayscale and applies a 3×3 sharpening kernel using convolution. |
| `apply_edges(img)` | Converts the image to grayscale, calculates horizontal and vertical Sobel gradients, and combines them into an edge magnitude image. |

## 📊 Output

For each input image, the script computes and displays the original image and its processed versions, including grayscale, brightness-adjusted, flipped, rotated, blurred, sharpened, and edge-detected results.

## 📂 Project Structure

```text
image-processing-pipeline/
│
├── images/
│   ├── indoor.jpg
│   ├── cow.jpg
│   └── sunset.jpg
├── main.py
├── requirements.txt
├── README.md
└── LICENSE
```

## 🧠 How It Works

Images are loaded as NumPy arrays with the shape `(rows, columns, 3)`, where the last dimension represents the red, green, and blue channels.

The project uses different operations for different tasks:

### Grayscale conversion

Each RGB pixel is converted to a single intensity value using a weighted combination of its red, green, and blue channels:

```python
gray = 0.299 * R + 0.587 * G + 0.114 * B
```

### Gaussian blur

The image is first converted to grayscale. SciPy's `gaussian_filter()` smooths intensity variations using a Gaussian filter. The `sigma` parameter controls the amount of smoothing.

### Sharpening

A 3×3 sharpening kernel is applied to the grayscale image using SciPy's `convolve()` function:

```text
 0  -1   0
-1   5  -1
 0  -1   0
```

### Edge detection

SciPy's `sobel()` function calculates image gradients along the horizontal and vertical axes. Their magnitudes are combined to highlight edges:

```python
magnitude = np.sqrt(gx**2 + gy**2)
```

### Other transformations

Brightness adjustment uses NumPy multiplication and clipping to keep pixel values in the 0–255 range. Horizontal flipping and 90-degree counter-clockwise rotation use NumPy array operations.

## ⚠️ Requirements

- Windows, macOS, or Linux
- Python 3.10 or newer
- Input images placed in the `images/` directory

## 🔮 Future Improvements

- Add a GUI with controls for brightness and blur
- Support live webcam filtering
- Save processed images automatically
- Add more color filters, such as sepia and negative

## 🤝 Contributing

Feel free to fork the repository, experiment with additional image-processing operations, and submit pull requests.

## 📜 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## 💡 Author

**Nikhil Kumar**
