# Introduction 

The anisotropic diffusion filter <a href="#lit-ref-01">[1]</a> smooths the image depending on a diffusion coefficient that depends on the gradient. That allows to smooth the noise while preserving structures.

<div align="center">
<img width="50%"  alt="image" src="https://github.com/user-attachments/assets/5156aad3-b2c0-426d-9b2b-0fee37ce8ce2" />
<br>   
<small>
Fig. 1 &ndash; the Gaussian-filtered image, the image filtered using anisotropic diffusion and the input image.
</small>
</div>

# Options


<div align="center">
<img width="35%" alt="image" src="https://github.com/user-attachments/assets/d2fc3ec7-eae7-407c-8fed-e2f6866c787d" />
<br>
<small>
Fig. 2 &ndash; The anisotropic diffusion filter widget.
</small>
</div>

 <dl>
  <dt>iterations</dt>
  <dd>The number of iterations.
  <dd>
  <dt>kappa</dt>
  <dd>
  Conduction coefficient, e.g. 20-100. kappa controls conduction as a function of the gradient. If kappa is low small intensity gradients are able to block conduction and hence diffusion across steep edges. A large value reduces the influence of intensity gradients on conduction.
  </dd>
   <dt>gamma</dt>
   <dd>
    Controls the speed of diffusion. Pick a value <= 0.25 for stability.
   </dd>
 </dl>

# Origin

 * [medpy](https://loli.github.io/medpy/reference/generated/medpy.filter.smoothing.anisotropic_diffusion.html#medpy.filter.smoothing.anisotropic_diffusion)

# Literatur

<a id="lit-ref-01">
1.</a> Perona, P., Malik, J., 1990. Scale-space and edge detection using anisotropic diffusion. IEEE Trans. Pattern Anal. Machine Intell. 12, 629–639. https://doi.org/10.1109/34.56205
