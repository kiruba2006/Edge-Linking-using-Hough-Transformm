# Edge-Linking-using-Hough-Transformm
## Aim:
To write a Python program to detect the lines using Hough Transform.

## Software Required:
Anaconda - Python 3.7

## Algorithm:
### Step1:

Import all the necessary modules for the program.
### Step2:

Load a image using imread() from cv2 module.
### Step3:

Convert the image to grayscale.
### Step4:

Using Canny operator from cv2,detect the edges of the image.
### Step5:

Using the HoughLinesP(),detect line co-ordinates for every points in the images.Using For loop,draw the lines on the found co-ordinates.Display the image.
## Program 
### Developed By:KIRUBA RC
### Reg.No:212224230125

### Input image and grayscale image
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
image = cv2.imread('Tiger.jpg')  # Replace with your image path
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title('Input Image')
plt.axis('off')
```
<img width="685" height="486" alt="image" src="https://github.com/user-attachments/assets/60bee4e4-1cb9-4694-bc1f-eeb7826c866c" />

```python
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
plt.imshow(gray_image, cmap='gray')
plt.title('Grayscale Image')
plt.axis('off')
```
<img width="684" height="479" alt="image" src="https://github.com/user-attachments/assets/e6df6a87-9e22-4bba-abd1-c1712f3f9394" />


### Canny Edge detector output
```python
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
plt.imshow(gray_image, cmap='gray')
plt.title('Grayscale Image')
plt.axis('off')
```
<img width="649" height="494" alt="image" src="https://github.com/user-attachments/assets/00e2ed5d-ecf8-4b23-b57e-f04a4aa92321" />



### Display the result of Hough transform
```python
lines = cv2.HoughLinesP(edges, rho=1, theta=np.pi/180, threshold=100, minLineLength=50, maxLineGap=10)
output_image = image.copy()

if lines is not None:
    for line in lines:
        x1, y1, x2, y2 = line[0]
        cv2.line(output_image, (x1, y1), (x2, y2), (0, 255, 0), 2)
plt.imshow(cv2.cvtColor(output_image, cv2.COLOR_BGR2RGB))
plt.title('Hough Transform - Line Detection')
plt.axis('off')

```
<img width="654" height="494" alt="image" src="https://github.com/user-attachments/assets/399c4682-f1d0-4f4c-848c-469003663c88" />


### Result:
Thus,The Python program to detect the lines using Hough Transform run successfully.
