The image resampling function adjusts the spatial resolution of the image to the one chosen by the user (set to 1 µm by default) by linearly interpolating the intensities of the four neighboring pixels of the selected pixel in order to find its new value. We recommend using this option to ensure all shape indicators are confined within the expected 0-1 range, which is especially valid for small particles approaching the detection limit. If interpolation is not used, we recommend discarding these particles.  

#### How does the resampling work?
1. Take I(x,y), the original image of size H x W; and I'(x',y'), the resampled image with dimensions H' x W'.
2. For each pixel in the resampled image (x',y'), calculate its corresponding coordinate in the original image (x,y).
3. Find the four neighboring pixels in the original image and get their intensity value.
4. Calculate the interpolated value as the weighted average of the four neighboring pixels.

<div align="center">
  <img src="https://github.com/user-attachments/assets/274e2f11-9677-44d8-9cdc-c74ca4d47921", width="700">

  *Schematics of the functioning of the bilinear resampling.*
</div>

#### Effect of resampling on the image and contour detection
The resampling function has as effect that it increases the number of particles detected, but also generally improves the contours (perimeter), which has an effect on the [shape indicators](Shape-metrics). While the impact of this operation on the larger particles is neglectable, it considerably improves the contour detection of the smaller particles, as can be seen on the figure below.

<div align="center">
  <img src="https://github.com/user-attachments/assets/d2f4fbfb-472a-4519-916f-7b1c6883b595">

  *Effect of the bilinear resampling on the image and contour detection.*
</div>