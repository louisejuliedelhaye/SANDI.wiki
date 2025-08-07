The density/intensity measurements that are automatically computed after particle extraction are presented in the table below. Except the skewness and kurtosis, most are automatically derived from the scikit-image regionprops function.

<div align="center">

  *Definitions of the density metrics.*

</div>

| Parameter   | Definition   | Equation   |
|------------|----------------|:----------------:|
| Maximum intensity | Maximum pixel intensity within the particle's boundaries. |
| Minimum intensity | Minimum pixel intensity within the particle's boundaries. | 
| Mean intensity | Mean intensity of all the pixels within the particle's boundaries. | 
| Skewness | Measures how symmetrical is the distribution of the intensity of all the pixels within the particle's boundaries. |
| Kurtosis | Measures how steep or flat is the distribution of the intensity of all the pixels within the particle's boundaries. | 