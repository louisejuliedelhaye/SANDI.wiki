The background illumination correction corresponds to the first part of to the “ImRec” function developed by Markussen (2016) and allows to homogenize the background illumination in case the illumination of the image is uneven. The **size of the blocks (in mm)** that are iterated over the image, which is chosen by the user, should be higher than the expected particle size, a larger block size detects larger lighting variations.

#### How does the background illumination correction work?
1. A square kernel (block of x*x pixels) is created by converting the user input size in pixels.
2. The background of the image is estimated using erosion or dilation operations (if the background is dark or bright respectively). For the erosion, the center pixel of each kernel is replaced by the minimum value found in the kernel (i.e. the darkest pixel). Conversely, the dilation process works by replacing the center pixel by the brightest pixel in the kernel (i.e. the one with the maximum intensity value).
3. For the erosion, the background is then simply substracted from the image. For the dilation, the original image is subtracted from the background image, and then inverted.
4. The result is then normalized to improve the contrasts.

<div align="center">
  <img src="https://github.com/user-attachments/assets/a34ff35e-7d0b-4cee-930d-d52598ac9b1d">

  *Schematics of the functioning of the background illumination correction.*
</div>

#### Effect of the kernel size on the image
The size of the kernel has an effect on the correction of the image illumination, as shown in the figure below. While the kernel size should be larger than the expected particle size, larger kernels will remove larger illumination patterns and smaller will remove finer illumination changes.

<div align="center">
  <img src="https://github.com/user-attachments/assets/0f3544b1-bbb5-449f-8103-d38ce8ad8488">

  *Effect of the kernel size used for the background correction on the image.*
</div>