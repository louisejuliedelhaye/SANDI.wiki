The image reconstruction operation (corresponding to the second part of the “ImRec function of Markussen (2016)) performs morphological reconstruction on the image to enhance its features by selectively preserving or suppressing certain regions. The user can adjust the **value to be substracted** from the original image.

#### How does the image reconstruction work?
1. Take the original image as the *mask* image.
2. Remove the value defined by the user from that image and you obtain a first *marker* image. All pixels with a value equal or below the value defined by the user are set to zero, which effectively suppresses low contrast features.
3. Once the first marker image is created, dilate it a first time. This means that you will take the maximum value of the kernel (in SANDI 3x3 pixels) and assign it to the center pixel of that kernel.
4. Compare every pixel of the new dilated image to its corresponding pixel in the mask and give it the minimum value of both image.
5. Reiterate steps 3 and 4 until there is no difference between two consecutively dilated images.
6. The image is then stretched to the 0-255 8-bit range to improve contrasts.

<div align="center">
  <img src="https://github.com/user-attachments/assets/0acb83b9-922b-4033-bc56-9b3c31b3d740">

  *Schematics of the functioning of the image reconstruction function.*
</div>

#### Effect of the image reconstruction on the image
This operation preserves shapes and edges of bright (or very dark) objects while removing small and weak structures, and while filling gaps inside objects.

<div align="center">
  <img src="https://github.com/user-attachments/assets/495898ce-ed55-4109-87f5-c11cef37cfef">

  *Effect of the image reconstruction on the original image.*
</div>