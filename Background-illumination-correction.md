**This page is still under construction.**

The background illumination correction corresponds to the first part of to the “ImRec” function developed by Markussen (2016) and allows to homogenize the background illumination in case some parts of the image are more or less illuminated than others. The **size of the blocks (in mm)** that are iterated over the image, which is chosen by the user, should be higher than the expected particle size.

#### How does the background illumination correction work?
1. The background of the image is first estimated using erosion or dilation operations (if the background is bright or dark respectively).
2. The background is substracted from the image.
3. The result is normalized to improve the contrasts.