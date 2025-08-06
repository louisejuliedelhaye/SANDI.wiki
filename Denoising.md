Using the **Non-Local Means Denoising (NLMD)** method from OpenCV, the denoising function of SANDI is designed to reduce the noise on the image. This step is recommended to improve the computation of shape and size indicators as different factors (e.g. camera settings, environmental conditions, ..) create noise in the image that can affect the accuracy of measurements. The user can manually adjust the denoising filter strength (h) which will define the intensity of the denoising operation (see step 3 below).

#### How does NLMD work?
1. Take p, the pixel we want to denoise. Select a window of a certain amount of pixels around it (7x7 pixels in SANDI), this forms the reference patch (Pref).
2. Using a search window of 21x21 pixels, the algorithm will iterate through the image and try to find patchs (Pcmp) with similar characteristics as the reference patch. The similarity is based on the sum of the square differences (SSD) between the reference and similar patches for all corresponding pixels. 

<div align="center">
  <img src="https://github.com/user-attachments/assets/c70f3605-f2c2-4f3c-b495-05b1ce458412">
</div>

3. Every similar patch is then attributed a similarity weight (more similar, higher weight). In the equation below, h corresponds to the **filter strength** the user can manually adapt in SANDI, the higher is h, the stronger is the denoising.

<div align="center">
  <img src="https://github.com/user-attachments/assets/efca5ac2-9595-4fa0-9fef-883e087860f4">
</div>

4. It then multiplies the value of the center pixel of each similar patch by the similarity weight.
5. The value of the pixel p, center of the reference patch, is then computed as the sum of all weighted central pixels of the similar patchs divided by the sum of all weights. 

<div align="center">
  <img src="https://github.com/user-attachments/assets/b9dde625-6a3b-41de-8154-ae063aaa8834">
</div>

<div align="center">
  <img src="https://github.com/user-attachments/assets/6ee8f485-67f2-430c-8e14-507b7cd4502e">

  *Schematics of the functioning of the NLM denoising function.*
</div>
