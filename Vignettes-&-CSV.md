The user can save the statistics as csv, graphs and vignettes by clicking on the 'Save statistics' and 'Save particle vignettes' buttons in the single image processing page, a window then allows the user to select the folder in which these files should be saved. In the batch processing page, three new folders (i.e. vignettes, statistics and enhanced_images) are automatically created in the directory chosen by the user; in addition to the files saved in the single image processing page, the log of the software is exported as well as the enhanced images.

#### Image/batch statistics .csv
The image_ or batch_statistics.csv file contains the name of the processed image and date of creation, D10, D50, D90, Mean [shape](Shape-metrics), [density](Density-metrics) and [size](Size-metrics) indicators for all the particles in that image as well as the total volume concentration (in µl/l) and the particle size distribution (volume concentration per bin). All the rows of the batch_statistics.csv file (created when operating on a batch) correspond to these statistics per image of the batch, it should therefore contain as many rows as there were images processed.

#### Particles statistics .csv
The particles_statistics.csv file is created for each image (both in the single image or batch processing modes) and contains the ID of each extracted particle and all derived [shape](Shape-metrics), [density](Density-metrics) and [size](Size-metrics) measurements. In addition to that, when the imported image is in color, the particles color in RGB (and in text) are added to this file.

#### Vignettes & graphs
Vignettes are optionally (for the single image processing mode) or automatically (for the batch processing mode) saved for each extracted particles. In addition to that, two graphs (one with the particle size distribution in relative volume concentration and particle count; one with the mean shape indicators) are created.

<div align="center">
  <img src="https://github.com/user-attachments/assets/d1dd74fd-48a4-4193-b514-79e2efde0d9c" height="150"> <img src="https://github.com/user-attachments/assets/20c93b11-9b5f-4fb6-86f7-dcada36d9383" height="150"> <img src="https://github.com/user-attachments/assets/ebc73f26-41cc-4805-acb0-ae8102272700" height="150">

  *Examples of generated vignettes.*
</div>

<div align="center">
  <img src="https://github.com/user-attachments/assets/da3e8afd-ae6d-465c-918e-f504c1039486" height="220"> <img src="https://github.com/user-attachments/assets/293f3594-7033-4d86-ad74-f10cd9cf372a" height="200">

  *Output figures.*
</div>

#### Log (batch processing)
The log of the processing in the software is only exported in the batch processing mode and contains everything that is written in the console of the window.