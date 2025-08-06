**This page is still under construction.**

The histogram stretching function aims at enhancing the constrasts on the image. The user can adapt the **minimum** and **maximum values** of the image histogram (i.e. the distribution of the pixel intensities, which is visible on the 'single image processing' page). 

#### How does the histogram stretching work?
In practice, this functions linearly stretches the intensity range from the user's chosen minimum and maximum values to the full 0-255 range. All the values below or above the limits are set to the minimum and maximum values respectively. Effectively, this makes the dark areas more dark (closer to 0), and the bright areas brighter (closer to 255), intermediate values are redistributed linearly. 

<div align="center">
  <img src="https://github.com/user-attachments/assets/310d0156-0865-42ad-b73b-4feaae497ef6">

  *Schematics of the functioning of the histogram stretching function.*
</div>