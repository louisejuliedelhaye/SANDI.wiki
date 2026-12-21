The size measurements that are automatically computed after particle extraction are presented in the Table and Figure below. Most are automatically derived from the scikit-image regionprops function.

<div align="center">

  *Definitions and equations of the size metrics.*

</div>

| Parameter   | Definition   | Equation   |
|------------|----------------|:----------------:|
| Equivalent circular diameter (µm) | Calculated as the diameter of a circle that has the same area as the particle, useful to allow comparisons between shapes. | 2 x√(Area/π) |
| Equivalent spherical volume (µl) | Calculated as the volume of a sphere with the same diameter as a circle of the same area as the particle, converted from cubic micrometer to microliter. |  (4/3  x π x(ESD/2)^3 )  x 10^(-9) |
| Minor axis length (µm) | Length of the shortest axis of the ellipse enclosing the particle. | prop.minor_axis_length*pixel_size |
| Major axis length (µm) | Length of the longest axis of the ellipse enclosing the particle. | prop.major_axis_length*pixel_size |
| Maximum Feret’s diameter (µm) | Maximum distance between two points on the contours of the particle’s convex hull. | prop.feret_diameter_max*pixel_size |
| Area (µm²) | Area of the particle. | prop.area*(pixel_size)² |
| Perimeter(µm) | Perimeter of the particle. | prop.perimeter*pixel_size |

<div align="center">
  <img src="https://github.com/user-attachments/assets/b6b4573c-5106-404a-a427-2ea41cfe1937">

  *Representation of some of the size measurements. (Equivalent spherical diameter should be replaced by "equivalent circular diameter")*
</div>