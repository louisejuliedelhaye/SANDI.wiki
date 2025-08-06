**This page is still under construction.**

The background illumination correction corresponds to the first part of to the “ImRec” function developed by Markussen (2016) and allows to homogenize the background illumination in case the illumination of the image is uneven. The **size of the blocks (in mm)** that are iterated over the image, which is chosen by the user, should be higher than the expected particle size, a larger block size detects larger lighting variations.

#### How does the background illumination correction work?
1. A square kernel (block of #x# pixels) is created by converting the user input size in pixels.
2. The background of the image is estimated using erosion or dilation operations (if the background is dark or bright respectively). For the erosion, the center pixel of each kernel is replaced by the minimum value found in the kernel (i.e. darker pixel). Conversely, the dilation process works by replacing this pixel by the brighter pixel on the image (i.e. maximum value).
3. The background is then substracted from the image.
4. The result is normalized to improve the contrasts.

<div align="center">
  <img src="https://github.com/user-attachments/assets/0acc11cb-dbec-423f-97a6-827aaf03b3a7">

  *Schematics of the functioning of the background illumination correction.*
</div>