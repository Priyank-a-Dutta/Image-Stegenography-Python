# 🔐 Image Steganography Project

A comprehensive Python implementation of multiple image steganography techniques for hiding secret messages within digital images.

## 📋 Overview

This project implements and compares four different steganography methods for embedding secret messages into images:

- **LSB (Least Significant Bit)** - Modifies the least significant bit of pixel values
- **Palette-Based** - Hides data in the color palette of indexed images
- **DCT (Discrete Cosine Transform)** - Embeds data in the frequency domain
- **XOR-Based** - Simple XOR operation on pixel values

## 🚀 Features

- **Multiple Encoding Methods**: Four different steganography techniques
- **Performance Analysis**: Automatic comparison of all methods with timing metrics
- **Quality Assessment**: SSIM and PSNR metrics for image quality evaluation
- **Interactive Modes**: Both manual and automatic execution modes
- **Visual Analytics**: Comprehensive charts and graphs for method comparison

## 📦 Requirements

Install the required dependencies using pip:

```bash
pip install pillow numpy matplotlib seaborn pandas opencv-python scikit-image
```

## 🛠️ Installation

1. Clone or download this project
2. Ensure you have Python 3.7+ installed
3. Install the required packages (see above)
4. Open the `project-stegenography.ipynb` notebook in Jupyter

## 🎯 Usage

### Interactive Mode

Run the notebook and choose from two modes:

#### Manual Mode
- Select one specific steganography method
- Choose your input image and secret message
- Get detailed results for that method

#### Auto Mode
- Automatically tests all four methods
- Compares performance and quality metrics
- Generates comparative visualizations

### Example Usage

```python
# Using LSB method
encoded_path, enc_time = lsb_encode("input.png", "Secret message", "output.png")
decoded_msg, dec_time = lsb_decode("output.png")

# Evaluate image quality
ssim_val, psnr_val = evaluate_images("input.png", "output.png")
```

## 📊 Methods Comparison

| Method | Speed | Image Quality | Capacity | Security |
|--------|-------|---------------|----------|----------|
| LSB | Fast | Excellent | High | Low |
| Palette | Fastest | Good | Medium | Low |
| DCT | Medium | Very Good | High | Medium |
| XOR | Fast | Excellent | High | Very Low |

## 🔧 Technical Details

### LSB (Least Significant Bit)
- Replaces LSB of red channel pixels
- Works with RGB images
- Simple but effective
- High capacity

### Palette-Based
- Modifies color palette entries
- Works only with palette images (PNG, GIF)
- Very fast execution
- Limited to 8-bit images

### DCT (Discrete Cosine Transform)
- Embeds data in frequency domain
- Uses OpenCV for DCT operations
- Better robustness against attacks
- Works with grayscale images

### XOR-Based
- Simple XOR operation on pixels
- Easy to implement and reverse
- Fast execution
- Not secure for real applications

## 📈 Metrics

- **SSIM (Structural Similarity Index)**: Measures visual similarity (0-1, higher is better)
- **PSNR (Peak Signal-to-Noise Ratio)**: Measures image quality (higher is better, in dB)
- **Execution Time**: Performance measurement for encoding/decoding

## 🎨 Visualizations

The project automatically generates:
- Bar charts comparing SSIM and PSNR across methods
- Line charts showing encoding/decoding times
- Performance vs. quality trade-off analysis

## ⚠️ Limitations

- **Security**: These methods are for educational purposes only
- **Detection**: Simple methods can be easily detected by steganalysis tools
- **Capacity**: Limited by image size and method constraints
- **Robustness**: Sensitive to image compression and transformations

## 🔬 Educational Value

This project is designed for:
- Understanding steganography concepts
- Comparing different embedding techniques
- Learning about image quality metrics
- Performance analysis and optimization

## 📁 Project Structure

```
├── project-stegenography.ipynb  # Main notebook with all implementations
├── README.md                    # This documentation
└── input.png                   # Sample input image (user-provided)
```

## 🚨 Security Notice

⚠️ **Important**: The steganography methods implemented in this project are for educational and research purposes only. They are NOT suitable for real-world security applications as they can be easily detected and broken.

## 🤝 Contributing

Feel free to:
- Report issues or bugs
- Suggest improvements
- Add new steganography methods
- Enhance the analysis tools

## 📚 References

- Steganography fundamentals and techniques
- Digital image processing concepts
- Statistical analysis methods for image quality

---

**Happy Steganography! 🕵️‍♂️**
