The morphological indicators that are automatically computed after particle extraction are presented in the Table and Figure below. 

<div align="center">

  *Definitions and equations of the morphological indicators.*

</div>

| Parameter   | Definition   | Equation   |
|------------|----------------|:----------------:|
| Aspect ratio | Measures the elongation of a particle as the ratio between the minor and major axis of an ellipse with the same moment as the particle. | (Minor axis)/(Major axis) |
| Roundness | Measures the elongation and irregularity of a particle as the ratio between its area and the area of a circle with the maximum axis of the particle’s convex hull as diameter.  |  (4 x Area)/(π x Max Feret diameter²) |
| Form factor | Measures the irregularity of a particle as the ratio between its area and its perimeter. The more irregularities on the contours, the smaller is the area relative to the perimeter’s length. This parameter is very sensitive to perimeter detection and noise. | (4π x Area)/(Perimeter^2) |
| Sphericity | Similarly to the form factor, it measures the irregularity of a particle as the ratio between its area and its perimeter. The more irregularities on the contours, the smaller is the area relative to the perimeter’s length. In comparison to the form factor, this parameter is slightly less sensitive to perimeter detection and noise, but also less sensitive to small indentations. | (2 x √(π x Area))/Perimeter |
| Maximum Feret’s diameter (µm) | Maximum distance between two points on the contours of the particle’s convex hull. | prop.feret_diameter_max*pixel_size |
| Extent| Measures the irregularity or density of a particle as the ratio of its area to the area of its bounding box. | Area/(Area of the bbox) |
| 2D fractal dimension | The 2D fractal dimension is estimated as the ratio between the perimeter and the area. In opposition to all other shape indicators, its value is ~1 for a sphere and higher for more irregular shapes. | 2 x (log(P)/log⁡(A))  |
| 3D fractal dimension | Derived from the 2D Fractal Dimension using a relationship developed by Lee and Kramer. | -1.63 * FD2D + 4.6  |

 
<div align="center">
  <img src="https://github.com/user-attachments/assets/fb86bf66-966d-49f7-95dc-f41451ae79d9">

  *Representation of the shape indicators.*
</div>