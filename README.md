# A Comprehensive Study on Digital Image Restoration and Robust Segmentation

This is the final project for my Digital Image Processing (DIP) course. The goal of this study was to design, implement, and evaluate a complete DIP pipeline, with a focus on solving the challenges of segmenting high-texture natural scenes.

The project demonstrates a full pipeline, from acquisition and noise simulation to advanced segmentation using morphological refinement.

### **Final Report (PDF)**

You can read the full academic-style report here:
* **[View the Full Report (IPA (1).pdf)](./IPA (1).pdf)**

### **Final Pipeline Visualization**

This image shows the complete 6-stage pipeline, from the original image to the final, refined feature extraction.

![Final Pipeline](./Pipeline.png)

---

### **Core Pipeline Features**

This project systematically implements and evaluates the 7 core tasks of a DIP pipeline:

1.  **Image Acquisition:** Justification of a challenging, high-texture landscape scene.
2.  **Noise Simulation:** Implementation of Gaussian (additive) and Salt-and-Pepper (impulse) noise.
3.  **Preprocessing:** Grayscale conversion and Histogram Equalization to enhance contrast.
4.  **Noise Filtering:** A quantitative and qualitative comparison of Linear (Gaussian) vs. Non-Linear (Median) filters.
    * **Result:** The Median filter was proven superior for impulse noise (PSNR: 34.50 dB, SSIM: 0.966).
5.  **Comparative Segmentation:** A critical analysis showing the failure of Otsu's method on a uni-modal histogram and the fragmentation problem of Canny edge detection (which produced 154 contours).
6.  **Morphological Refinement (The Solution):** This is the key to the project. **Morphological Closing** (Dilation followed by Erosion) was used to solve the fragmentation, converting the 154 fragmented contours into **7 solid object masks**.
7.  **Feature Extraction:** Image moments (Area, Centroid) were extracted from the new, refined masks to successfully identify the main objects in the scene.

### **How to Run**

1.  You can view the full code and its output in the Jupyter Notebook:
    * **[View the Notebook (IPA.ipynb)](./IPA.ipynb)**
2.  To run it yourself, you will need Python and the following libraries:
    * `opencv-python`
    * `numpy`
    * `matplotlib`
    * `scikit-image`
    * `scipy`
