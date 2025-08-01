This section explains how to use SANDI to process one or multiple image(s) containing particles. The workflow is composed of [1] multiple options to enhance the image(s), [2] particle extraction and measurements, [3] image statistics computation and [4] outputs generation. The user can select the 'Single image processing' page to process one sample image and find the optimal settings for image enhancement and particle extraction and then process multiple images at once in the 'Batch processing' page.

## Type of image(s)
SANDI works on any image on which particles are clearly visible on a dark or clear background, provided the user knows the pixel size in µm. Required image enhancement steps are specific for each type of image and particle. SANDI v0.1.6 has been successfully tested on the following types of images:

<div align="center">
  <img src="https://github.com/user-attachments/assets/dbc4be22-10d7-421f-965a-8ce8a5d2a210" width="300" height="200"> <img src="https://github.com/user-attachments/assets/8d958287-a94f-4730-93a9-d675e29b42c1" height="200"> <img src="https://github.com/user-attachments/assets/b5cb27c8-7baf-4a6a-9e6f-9850f264b4ed" height="200">

  *Examples of images that have been successfully processed with SANDI v0.1.6.*
</div>

By clicking on the 'Select image(s)' button, the user is invited to select one or multiples images to be processed. A pop-up should then appear allowing the user to insert the depth of field (in mm) and pixel size (in µm) of the image(s) to be imported. The default values are for the PCam3 developed by Herbst Environmental Science. When clicking on the 'ok' button of the pop-up, the user should see the image appearing on the main window (only in the 'single image processing' page) and its name, date and metadata should be written on the console below. Once the image is imported, the user has the possibility to measure a distance on the image by left-clicking and dragging a line. A double left click removes the measurement.

<div align="center">
  <img src="https://github.com/user-attachments/assets/30da6287-8cd2-417e-8a44-afbf396fdc3b" width="400"> <img src="https://github.com/user-attachments/assets/4bb3afd1-2387-476b-bb01-096bf16bc6ba" width="400">

  *Demonstration of the windows when importing one or multiple image(s).*
</div>

### Image enhancement
Several steps are necessary to improve the contour detection of the particles on the image by enhancing the original image. These steps, on the left side of the page, are essential to obtain accurate size and shape measurements, they are briefly introduced here but further developed in Delhaye et al. (in prep). As mentioned earlier, it is highly recommended to test the effects of different values for each of these parameters on the final contour detection before processing a batch of images as the ideal values proved to be very specific to each type of particle. This can be done interactively on the 'single image processing' page. 

#### Denoising
Using the Non-Local Means Denoising (NLMD) method from OpenCV, the denoising function of the software is designed to reduce the noise on the image. This step is recommended to improve shape indicators measurements as different factors (e.g. camera settings, environmental conditions) create noise in the image that can affect measurements. The user can manually adjust the denoising filter strength which will define the intensity of the denoising operation.

#### Histogram stretching
In this part, the user can adapt the minimum and maximum values of the image histogram (which is visible on the 'single image processing' page) in order to enhance the contrasts on the image.

#### Background illumination
The background illumination correction corresponds to the first part of to the “ImRec” function developed by Markussen (2016) and allows to homogeneize the background illumination in case some parts of the image are more illuminated than others. The size of the blocks (in mm) that are iterated over the image should be higher than the expected particle size.

#### Image reconstruction
The image reconstruction operation (corresponding to the second part of the “ImRec function of Markussen (2016)) performs morphological reconstruction on the image to enhance its features by selectively preserving or suppressing certain regions. The user can adjust the value to be substracted from the original image.

#### Resampling
The image resampling function adjusts the spatial resolution of the image to the one chosen by the user (set to 1 µm by default) by linearly interpolating the intensities of the four neighboring pixels of the selected pixel in order to find its new value. We recommend using this option to ensure all shape indicators are confined within the expected 0-1 range.  

### Particle extraction
Once these image enhancement operations are done, the contours of the particles are automatically extracted using the Otsu threshold. It creates a binary image that separates the particles from the background. As did Markussen (2016), the particles touching the border of the image are automatically discarded. Contours of every detected particle are then extracted from the image using functions from the scikit-image library in python. Upon clicking on the "extract particles" button, the user will see all the contours detected on the image on the screen and by hoving over with the cursor, the contours of the selected particle will be displayed on the bottom right side of the window, and a yellow pop-up will show the different values measured by the algorithm for that particle (see Figure below). By inspecting the results, the user can detect any abnormal value that may indicate that other settings should be used for the image enhancement. By right-clicking on a particle (or dragging a rectangle over multiple particles), the user can choose to discard one (or multiple) particles from the measurements. The process can be reversed by right-clicking on the image and selecting the 'restore particle(s)' option from the menu. This option as well as the visualization of the contours are only available in the 'single image processing' page and not in the 'batch processing' page. 

<div align="center">
  <img src="https://github.com/user-attachments/assets/7722fe3c-54b1-4eea-9598-7172f1ef7f53">

  *Figure 5. Demonstration of the extracted contours and particles measurements.*
</div>

### Particle measurements
For each extracted particle, the following measurements are computed:
* Area (in pixels and in µm)
* Equivalent spherical diameter (µm)
* Major and minor axis lengths (µm)
* Maximum Feret diameter (µm)
* Perimeter (µm)
* Euler number
* Solidity
* Form factor
* Volume (µl)
* Aspect ratio
* Sphericity
* Roundness
* Extent
* 2D fractal dimension (not yet in the executable)
* 3D fractal dimension (not yet in the executable)
* Mean pixel intensity (not yet in the executable)
* Kurtosis of the pixels intensity (not yet in the executable)
* Skewness of the pixels intensity (not yet in the exectuable)

For a more detailed explanation, the user is invited to read Delhaye et al. (in prep.).

<div align="center">
  <img src="https://github.com/user-attachments/assets/1489c22d-fb40-4d49-842a-eec280b16157" width="700">

  *Figure 6. Representation of the core particle measurements, on which the size and shape metrics are based.*
</div>

### Statistics computation
The averages of each particle measurement for each image are calculated upon clicking on the 'compute image statistics' button, as well as the D10, D50 and D90. Results should be displayed in the console at the bottom of the window. The particles are grouped into 57 bins between 1 and 19144 µm based on their equivalent spherical diameter. 

***Note**: The minimum reliable equivalent spherical diameter that can be detected with our reference camera (PCam3, 3.21 µm resolution) is of 10 µm (7 coherent pixels).*

### Outputs
The software generates two CSV files (the mean statistics and PSD of each image and one CSV containing the measurements of each particle in the image) as well as vignettes for each particle extracted showing its detected contours on the original image. It also creates a figure containing the PSD and the mean shape descriptors.

<div align="center">
  <img src="https://github.com/user-attachments/assets/d1dd74fd-48a4-4193-b514-79e2efde0d9c" height="150"> <img src="https://github.com/user-attachments/assets/20c93b11-9b5f-4fb6-86f7-dcada36d9383" height="150"> <img src="https://github.com/user-attachments/assets/ebc73f26-41cc-4805-acb0-ae8102272700" height="150">

  *Figure 7. Examples of generated vignettes.*
</div>


<div align="center">
  <img src="https://github.com/user-attachments/assets/da3e8afd-ae6d-465c-918e-f504c1039486" width="400">  
</div>

<div align="center">
  <img src="https://github.com/user-attachments/assets/293f3594-7033-4d86-ad74-f10cd9cf372a" width="250">

  *Figure 8. Output figures.*
</div>