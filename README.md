# Ex.No:9-IMPLEMENTATION OF EROSION AND DILATION

### Developed By : Naveenkumar M
### Register Number : 212224230182

### AIM : 
To implement morphological image processing operations such as Erosion and Dilation using Python and OpenCV.

### PROCEDURE :
1. Open Jupyter Notebook and import the required libraries: OpenCV, NumPy, and Matplotlib.
2. Create a blank image using NumPy.
3. Add text to the image using the cv2.putText() function.
4. Display the input image using Matplotlib.
5. Create a 3×3 square kernel using NumPy.
6. Apply Erosion using the cv2.erode() function to shrink the text.
7. Display the eroded image.
8. Apply Dilation using the cv2.dilate() function to expand the text.
9. Display the dilated image and compare the results.

### PROGRAM :
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)
# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Naveen', (150, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('on')
# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)
# Apply erosion (shrinking effect)
eroded_image = cv2.erode(image, kernel, iterations=1)
# Display the eroded image
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Eroded Image")
plt.axis('on')
# Apply dilation (expanding effect)
dilated_image = cv2.dilate(image, kernel, iterations=1)
# Display the dilated image
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Dilated Image")
plt.axis('on')
```
### OUTPUT :
### Input image with text
<img width="389" height="410" alt="c6ae4074-7d17-4d0b-b9de-fcd406665068" src="https://github.com/user-attachments/assets/01f984af-ad64-4f2f-89e4-ab90104d27d7" />


### Eroded Image
<img width="389" height="410" alt="1b509135-c85f-46b4-8b57-ff96bb10bfae" src="https://github.com/user-attachments/assets/b6f1228d-710c-42ec-ac35-869d4532011e" />


### Dilated Image
<img width="389" height="410" alt="28075190-c747-4642-90bb-33f11a9f58ff" src="https://github.com/user-attachments/assets/5f0a4be4-d5e4-4456-b61c-cb95dfd91453" />


### RESULT :
Thus, the morphological image processing operations Erosion and Dilation were successfully implemented using Python and OpenCV, and the output images were displayed.
