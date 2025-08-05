SANDI can be used to extract particles from one or a batch of image(s). We recommend the user to select the 'Single image processing' page to first process one sample image and find the optimal settings for image enhancement and particle extraction before processing multiple images at once in the 'Batch processing' page. The chosen parameters for image enhancement and particle extraction can have an impact on the number, size and shape of particles detected.

## Type of image(s)
SANDI works on any image on which particles are clearly visible on a dark or clear background, provided the user knows the pixel size in µm. Required image enhancement steps are specific to each type of image and particle. SANDI v0.1.8 has been successfully tested on the following types of images:

<div align="center">
  <img src="https://github.com/user-attachments/assets/dbc4be22-10d7-421f-965a-8ce8a5d2a210" width="300" height="200"> <img src="https://github.com/user-attachments/assets/8d958287-a94f-4730-93a9-d675e29b42c1" height="200"> <img src="https://github.com/user-attachments/assets/b5cb27c8-7baf-4a6a-9e6f-9850f264b4ed" height="200">

  *Examples of images that have been successfully processed with SANDI v0.1.8.*
</div>

## Workflow
The workflow of the particle extraction is represented in the Figure below and is composed of (1) multiple options to enhance the image(s), (2) particle extraction and measurements, (3) image statistics computation and (4) outputs generation. 

<div align="center">
  <img src="https://github.com/user-attachments/assets/6eae6164-c30e-425f-ad74-471df029c3fe">

  *Workflow of the image processing for particle extraction.*
</div>

### Step 1: Importing an image 
By clicking on the 'Select image(s)' button, the user is invited to select one or multiples images to be processed. A pop-up should then appear allowing the user to insert the depth of field (in mm) and pixel size (in µm) of the image(s) to be imported. The **depth of field** is the range of distance in which particles are in focus. In this code, it is used to calculate the sampling volume, on which is based the total volume concentration and volume concentration per bin. In case the depth of field is not known by the user, we recommend ignoring the calculated particle size distribution and replacing it, instead by a particle size distribution in counts. When clicking on the 'ok' button of the pop-up, the user should see the image appearing on the main window (*only in the 'single image processing' page*) and its name, date and metadata (if available) should be written on the console below. Once the image is imported, the user has the possibility to measure a distance on the image by left-clicking and dragging a line. A double left click removes the measurement.

<div align="center">
  <img src="https://github.com/user-attachments/assets/c7e8e81f-50bb-4cf9-8978-6222288ada76" width="900"> <img src="https://github.com/user-attachments/assets/a1f6ea3d-e62d-4162-b8a1-83297d4ab45a" width="900">

  *Demonstration of the windows when importing one or multiple image(s).*
</div>

### Step 2: Image enhancement
Several steps are necessary to improve the contour detection of the particles on the image by enhancing the original image. These steps, on the left side of the page, are essential to obtain accurate size and shape measurements, they are further described in the 'Image enhancement' section of this Wiki. As previously mentioned, it is highly recommended to test the effects of different values for each of these parameters on the final contour detection before processing a batch of images as the ideal values are very specific to each type of image and particle. This can be done interactively on the 'single image processing' page, on which it is possible to cancel an enhancement operation *(at the moment only immediately after it was performed)* by clicking on the curved arrow next to the button. The 'Apply' button stays green until the enhancement operation is finished, which might take some time depending on the resolution of the image.

<div align="center">
  <img src="https://github.com/user-attachments/assets/01e310fe-569c-43d0-b3ba-dcb4e4a4c0bc" width="900"> 

  *Demonstration of the single image processing window for the image enhancement.*
</div>

The histogram of the image is automatically computed on the bottom left of the window to help the user select the optimal parameters for image enhancement. It can be expanded by clicking on the 'Expand plot' button.

<div align="center">
  <img src="https://github.com/user-attachments/assets/6b0fe700-235b-4fe8-aac2-fb4634045ccd" width="900"> 

  *Demonstration of the histogram in the single image processing window.*
</div>

In the 'Select image' drop-down above the image, the user can see the changes applied at each step of the image enhancement process.

### Step 3: Particle extraction
Once the image is enhanced, the user can *optionally* decide to erode the contours of the detected particles by a certain amount of pixels (we recommend 0-2 pixels depending on the image and particle type) and/or to fill holes insides particles. If disabled, the number of holes inside a detected particle is reported as the **Euler number** in the output CSV. 

The contours of the particles are then automatically extracted using the Otsu threshold. It creates a binary image that separates the particles from the background. As did Markussen (2016), the particles touching the border of the image are automatically discarded. Contours of every detected particle are then extracted from the image using functions from the scikit-image library in python. Upon clicking on the "extract particles" button, the user will see all the contours detected on the image on the screen and by hoving over with the cursor, the contours of the selected particle will be displayed on the bottom right side of the window, and a yellow pop-up will show the different values measured by the algorithm for that particle (see Figure below). The output metrics are further explained in the 'Particle measurements & outputs' section of this Wiki. By inspecting the results, the user can detect any abnormal value that may indicate that other settings should be used for the image enhancement. 

<div align="center">
  <img src="https://github.com/user-attachments/assets/7722fe3c-54b1-4eea-9598-7172f1ef7f53", width="900">

  *Demonstration of the extracted contours and particles measurements.*
</div>

### Step 4: Particles filtering & statistics computation
Once all particles have been extracted, the user can filter them manually or automatically. 
* To manually remove certain particles, the user can right-click on the particle (or drag a rectangle over multiple particles), and choose to discard one (or multiple) particles from the measurements. The process can be reversed by right-clicking on the image and selecting the 'restore particle(s)' option from the menu (*currently only right after the operation was done*). This option as well as the visualization of the contours are only available in the 'single image processing' page and not in the 'batch processing' page. 
* To automatically filter out some particles, the user can expend the 'Particle filtering options' window on the right side of the window and choose to implement size, aspect ratio or intensity filters.

The mean values of all particles within an image are then calculated upon clicking on the 'compute image statistics' button, as well as the D10, D50 and D90. Results should be displayed in the console at the bottom of the window. The particles are grouped into 57 bins between 1 and 19144 µm based on their equivalent spherical diameter. The first 36 bins are the same as the LISST-200x. Once the statistics have been computed, they will be displayed in the log window and the computed particle size distribution will appear in place of the image histogram. 

### Step 5: Saving outputs
The software generates two CSV files (the mean statistics and PSD of each image and one CSV containing the measurements of each particle in the image) as well as vignettes for each particle extracted showing its detected contours on the original image. It also creates a figure containing the PSD and the mean shape descriptors.

## Batch processing
The 'batch processing' page allows the user to import a set of images, to define the desired image enhancement values (left frame) and to start the processing on the entire batch by clicking on the 'process batch' button on the top right corner of the window. Three new folders (corrected images, statistics and vignettes) will automatically be created in the directory chosen by the user which will contain the output results of the processing (enhanced images, csv files, graphs, log and individual vignettes of each particle). During the processing, the console logs and details all the steps of the processing, the top graph shows the particle size distribution updated with each new image from the batch processed and the bottom right graph shows the mean shape parameters of all the particles extracted in the batch.  

<div align="center">
  <img src="https://github.com/user-attachments/assets/a0b5fb51-1a23-42a0-828b-b96edb3fb94d" width="900">

  *Demonstration of the batch processing page.*
</div>