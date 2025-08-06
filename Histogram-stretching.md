The histogram stretching function aims at enhancing the contrasts on the image. The user can adapt the **minimum** and **maximum values** of the image histogram (i.e. the distribution of the pixel intensities, which is visible on the 'single image processing' page). Effectively, this makes the dark areas more dark (closer to 0), and the bright areas brighter (closer to 255), intermediate values are redistributed linearly. 

#### How does the histogram stretching work?
1. All the values below or above the limits are set to the minimum and maximum values respectively. 

<div align="center">
  <img src="https://github.com/user-attachments/assets/b49e9842-4c79-4001-baf4-5d1285b777cf">
</div>

2. The clipped histogram is then normalized to cover the 0-1 range and then stretched to cover the full 0-255 (8-bit) range.

<div align="center">
  <img src="https://github.com/user-attachments/assets/b9545b3b-4ce7-4afd-9983-9a45b4a1318d">
</div>

<div align="center">
   
  <img src="https://github.com/user-attachments/assets/310d0156-0865-42ad-b73b-4feaae497ef6">

  *Schematics of the functioning of the histogram stretching function.*
</div>

#### Impact of the histogram stretching on the image
In the figure below, different histogram stretching minimum and maximum values are presented to show the impact it has on the original image.

<div align="center">
   
  <img src="https://github.com/user-attachments/assets/40f46eb4-2128-495b-af9c-027b87571e30">

  *Effect of the histogram stretching on the original image.*
</div>