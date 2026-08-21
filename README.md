# edge-detection-opencv

## Name: Chintala Aman Monty
## Reg No: 212224040054

## Aim

To perform edge detection using Sobel, Roberts, Prewitt, Laplacian, and Canny edge detectors.

---

## Software Required

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (cv2)  
- NumPy  
- Matplotlib  

---

## ⚙️ Algorithm

### Step 1:
Import all the necessary modules for the program.

### Step 2:
Load an image using `cv2.imread()`.

### Step 3:
Convert the image to grayscale.

### Step 4:
Apply **Sobel operator** using OpenCV to detect edges.

### Step 5:
Apply **Prewitt operator** using custom kernels.

### Step 6:
Apply **Roberts operator** using custom kernels.

### Step 7:
Apply **Laplacian operator** using OpenCV.

### Step 8:
Apply **Canny edge detector** using OpenCV.

### Step 9:
Display all edge-detected images for comparison.

---

## Output

###  Original
```
import cv2
import numpy as np
import matplotlib.pyplot as plt

image = cv2.imread('joel_photo.jpeg') 
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title('Original Image')
plt.axis('off')
```
<img width="388" height="510" alt="Screenshot 2026-08-21 135102" src="https://github.com/user-attachments/assets/86fc53db-45c8-47ea-8eeb-9406420ae6bf" />

###  Sobel Edge Detector
```
sobel_x = cv2.Sobel(gray_image, cv2.CV_64F, 1, 0, ksize=5)  
sobel_y = cv2.Sobel(gray_image, cv2.CV_64F, 0, 1, ksize=5)  
sobel_combined = cv2.magnitude(sobel_x, sobel_y)  
plt.imshow(sobel_combined, cmap='gray')
plt.title('Sobel Edge Detection')
plt.axis('off')
```
<img width="411" height="508" alt="Screenshot 2026-08-21 135107" src="https://github.com/user-attachments/assets/4247bacc-bd4f-41cd-ba80-355da617fbb3" />


###  Laplacian Edge Detector
```
Laplacian = cv2.Laplacian(gray_image, cv2.CV_64F)
plt.imshow(laplacian, cmap='gray')
plt.title('Laplacian Edge Detection')
plt.axis('off')
```
<img width="401" height="505" alt="Screenshot 2026-08-21 135112" src="https://github.com/user-attachments/assets/b91cd2db-2f53-4223-b55a-d2af34d1b88d" />
 

###  Canny Edge Detector
```
Canny_edges = cv2.Canny(gray_image, 50, 150)
plt.imshow(canny_edges, cmap='gray')
plt.title('Canny Edge Detection')
plt.axis('off')
```
<img width="385" height="498" alt="Screenshot 2026-08-21 135118" src="https://github.com/user-attachments/assets/3fc14d20-2a9f-476a-aa4f-692d8b85fe13" />


###  Prewitt Edge Detector
```
image = cv2.imread("joel_photo.jpeg")

gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
prewitt_x = np.array([[1, 0, -1],
                      [1, 0, -1],
                      [1, 0, -1]])

prewitt_y = np.array([[1, 1, 1],
                      [0, 0, 0],
                      [-1, -1, -1]])

prewitt_x_edge = cv2.filter2D(gray, -1, prewitt_x)
prewitt_y_edge = cv2.filter2D(gray, -1, prewitt_y)
prewitt = cv2.magnitude(prewitt_x_edge.astype(np.float32),
                        prewitt_y_edge.astype(np.float32))

plt.imshow(canny_edges, cmap='gray')
plt.title('Prewitt Edge Detection')
plt.axis('off')
```
<img width="393" height="505" alt="Screenshot 2026-08-21 135124" src="https://github.com/user-attachments/assets/874effb8-9ec2-4963-9a05-a6b6c801c8c1" />

## Roberts Edge Detector

```
roberts_x = np.array([[1, 0],
                      [0,-1]], dtype=np.float32)

roberts_y = np.array([[0, 1],
                      [-1,0]], dtype=np.float32)

roberts_dx = cv2.filter2D(gray, -1, roberts_x)
roberts_dy = cv2.filter2D(gray, -1, roberts_y)
roberts = cv2.magnitude(np.float32(roberts_dx), np.float32(roberts_dy))
plt.imshow(roberts, cmap='gray')
plt.title("Roberts Edge Detection")
plt.axis("off")
```

<img width="394" height="508" alt="Screenshot 2026-08-21 135131" src="https://github.com/user-attachments/assets/3c62479f-f3ac-4913-b4f3-fcb1838ed2e4" />


## Result

Thus, edges are successfully detected using Sobel, Prewitt, Roberts, Laplacian, and Canny edge detection techniques. Each method highlights edges differently based on gradient and intensity variations, improving feature extraction and analysis.
