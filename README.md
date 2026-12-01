# IMPLEMENTATION-OF-EROSION-AND-DILATION

##  Developed By

- **Name:** Krithika V
- **Register No:** 212225040194

## Aim

To write a Python program using OpenCV to perform morphological operations such as Erosion and Dilation on an image.

---

## Software Required

Anaconda – Python 3.7
Jupyter Notebook / VS Code
OpenCV (cv2)
NumPy
Matplotlib

---

##  Algorithm

Step 1: Import the required libraries: OpenCV, NumPy, and Matplotlib.

Step 2: Create a blank image using NumPy.

Step 3: Insert text onto the image using OpenCV's text drawing function.

Step 4: Display the original input image.

Step 5: Create a structuring element (kernel) of suitable size.

Step 6: Image Erosion
   - Apply erosion using the created kernel.
   - Remove pixels from the boundaries of foreground objects.
   - Display the eroded image.
     
Step 7: Image Dilation
   - Apply dilation using the same kernel.
   - Add pixels to the boundaries of foreground objects.
   - Display the dilated image.
     
Step 8: Compare the original, eroded, and dilated images.
   
---

## PROGRAM

```
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'UDHAYA S', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)

# Apply erosion (shrinking effect)
eroded_image = cv2.erode(image, kernel, iterations=1)

# Apply dilation (expanding effect)
dilated_image = cv2.dilate(image, kernel, iterations=1)

# Display the dilated image
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Dilated Image")
plt.axis('oN')

```

---

##  Output

![Output Image](output_3_1.png)

![Output Image](output_6_1.png)

![Output Image](output_8_1.png)


---

##  Result

Thus, the morphological operations Erosion and Dilation are successfully implemented using Python and OpenCV.
