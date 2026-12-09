# DIGITAL_IMAGE_PROCESSING_TECHNIQUES_EX8
# Image Thresholding Techniques Using OpenCV

# DEVELOPED BY:
## Name: Manikandan G
## Reg.no: 212225040224
## 1. Aim
To implement and compare different image thresholding techniques using Python and OpenCV to convert a grayscale image into a binary image.

## 2. Description
Image thresholding is an image processing technique used to separate objects or foreground regions from the background based on pixel intensity values.

In this experiment, different thresholding methods are applied to an input image to observe and compare their results.

## 3. Technologies Used
- Python
- OpenCV (`cv2`)
- NumPy
- Matplotlib
- Jupyter Notebook

## 4. Thresholding Techniques Used

### 1. Global Thresholding
- Uses a fixed threshold value for the entire image.
- Pixel values greater than 127 are converted to white (255).
- Pixel values less than or equal to 127 are converted to black (0).

### 2. Adaptive Mean Thresholding
- Calculates the threshold value using the mean of neighbouring pixel intensities.
- Uses different threshold values for different regions.
- Useful for images with uneven lighting.

### 3. Adaptive Gaussian Thresholding
- Calculates the threshold using a weighted sum of neighbouring pixel values.
- Nearby pixels receive more importance.
- Produces better results in certain images with varying illumination.

### 4. Otsu's Thresholding
- Automatically determines an optimal threshold value.
- Does not require manually specifying a threshold.
- Separates foreground and background based on image intensity distribution.

## 5. Steps Involved
1. Import the required libraries.
2. Load the input image using OpenCV.
3. Convert the original image into grayscale.
4. Apply global thresholding.
5. Apply adaptive mean and adaptive Gaussian thresholding.
6. Apply Otsu's thresholding.
7. Display and compare the results of all thresholding techniques.

## 6. How to Run the Program

### Install Required Libraries
```bash
pip install opencv-python numpy matplotlib
```

### Run the Notebook
1. Open Jupyter Notebook.
2. Load the experiment notebook.
3. Place the input image `rukku.jpg` in the specified location.
4. Update the image path in the code if required.
5. Run all cells to view the outputs.

# PROGRAM(PYTHON):
## CODE:
~~~
# Step 1: Import required libraries
import cv2
import numpy as np
import matplotlib.pyplot as plt

~~~
## CODE:
~~~
# Step 2: Load the input image using OpenCV
image = cv2.imread(r"C:\Users\acer\Downloads\rukku.jpg")

if image is None:
    raise FileNotFoundError("rukku.jpg was not found. Place image.jpg in the same folder as this notebook.")
~~~
## CODE:
~~~
# Step 3: Convert the input image to grayscale
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

plt.figure(figsize=(6,5))
plt.imshow(gray, cmap='gray')
plt.title('Grayscale Image')
plt.axis('off')
plt.show()

~~~
## OUTPUT:
<img width="505" height="537" alt="Screenshot 2026-12-09 165838" src="https://github.com/user-attachments/assets/eef9f9af-b290-448d-88e3-fc9f27e5535e" />

## CODE:
~~~
# Step 4: Global Thresholding
threshold_value = 127
_, global_threshold = cv2.threshold(
    gray,
    threshold_value,
    255,
    cv2.THRESH_BINARY
)

plt.figure(figsize=(6,5))
plt.imshow(global_threshold, cmap='gray')
plt.title('Global Thresholding')
plt.axis('off')
plt.show()

~~~
## OUTPUT:
<img width="537" height="532" alt="Screenshot 2026-12-09 165903" src="https://github.com/user-attachments/assets/ea34d52c-30f1-42b1-bcc3-d0ff701ae2c6" />

## CODE:
~~~
# Adaptive Gaussian Thresholding
adaptive_gaussian = cv2.adaptiveThreshold(
    gray,
    255,
    cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY,
    11,
    2
)

plt.figure(figsize=(12,5))

plt.subplot(1,2,1)
adaptive_mean = cv2.adaptiveThreshold(
    gray,
    255,
    cv2.ADAPTIVE_THRESH_MEAN_C,
    cv2.THRESH_BINARY,
    11,
    2
)
plt.imshow(adaptive_mean, cmap='gray')
plt.title('Adaptive Mean Thresholding')
plt.axis('off')

plt.subplot(1,2,2)
plt.imshow(adaptive_gaussian, cmap='gray')
plt.title('Adaptive Gaussian Thresholding')
plt.axis('off')

plt.tight_layout()
plt.show()
~~~
## OUTPUT:
<img width="1192" height="556" alt="image" src="https://github.com/user-attachments/assets/3a8c0b52-33c4-4c3c-9f90-9498378e4352" />
## CODE:
~~~
# Step 6: Otsu's Thresholding
otsu_threshold_value, otsu_threshold = cv2.threshold(
    gray,
    0,
    255,
    cv2.THRESH_BINARY + cv2.THRESH_OTSU
)

print("Otsu's Optimal Threshold Value:", otsu_threshold_value)

plt.figure(figsize=(6,5))
plt.imshow(otsu_threshold, cmap='gray')
plt.title("Otsu's Thresholding")
plt.axis('off')
plt.show()

~~~
## OUTPUT:
<img width="477" height="521" alt="Screenshot 2026-12-09 170002" src="https://github.com/user-attachments/assets/b971e043-e21b-4c90-86d8-d71c3dca9ab1" />

## CODE:
~~~
# Step 7: Compare all thresholding methods
plt.figure(figsize=(15,10))

plt.subplot(2,3,1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title('Original Image')
plt.axis('off')

plt.subplot(2,3,2)
plt.imshow(gray, cmap='gray')
plt.title('Grayscale Image')
plt.axis('off')

plt.subplot(2,3,3)
plt.imshow(global_threshold, cmap='gray')
plt.title('Global Thresholding')
plt.axis('off')

plt.subplot(2,3,4)
plt.imshow(adaptive_mean, cmap='gray')
plt.title('Adaptive Mean Thresholding')
plt.axis('off')

plt.subplot(2,3,5)
plt.imshow(adaptive_gaussian, cmap='gray')
plt.title('Adaptive Gaussian Thresholding')
plt.axis('off')

plt.subplot(2,3,6)
plt.imshow(otsu_threshold, cmap='gray')
plt.title("Otsu's Thresholding")
plt.axis('off')

plt.tight_layout()
plt.show()
## OUTPUT:
<img width="1237" height="852" alt="image" src="https://github.com/user-attachments/assets/d1d08b1f-e037-4a62-8c9d-caab19b1f16b" />

## 7. Expected Output
The experiment displays:
- Original image
- Grayscale image
- Global thresholding result
- Adaptive mean thresholding result
- Adaptive Gaussian thresholding result
- Otsu's thresholding result

All results are displayed for visual comparison.

## 8. Applications
- Document image processing
- Object detection
- Image segmentation
- Medical image processing
- Background separation
- Character recognition (OCR)

## 9. Conclusion
Different image thresholding techniques were successfully implemented using OpenCV. The experiment demonstrates how global, adaptive mean, adaptive Gaussian and Otsu's thresholding methods convert grayscale images into binary images. Their results can be compared to understand which technique is suitable for different lighting and image conditions.
