The 'fill holes inside a particle' option identifies and fills gaps inside detected particles boundaries, ensuring that particles are detected as solid, continuous objects. This option can significantly affect measurements such as area, which has repercussions on certain (shape metrics)[Shape-metrics]. When this option is activated, the ***Euler number** (i.e. a proxy for the number of holes inside a particle, calculated as the number of objects minus the number of holes)* will be set to 1 for all detected particles.

<div align="center">
  <img src="https://github.com/user-attachments/assets/a77a01ab-50fd-48d9-9005-7331c56b0775", width="700">

  *Effect of the option to fill holes inside particles on the particle detection and computed area.*
</div>
