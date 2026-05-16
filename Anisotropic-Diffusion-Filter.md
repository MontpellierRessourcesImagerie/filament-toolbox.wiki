# Introduction 

The anisotropic diffusion filter <a href="#lit-ref-01">[1]</a> smooths the image depending on a diffusion coefficient that depends on the gradient. That allows to smooth the noise while preserving structures.

<div align="center">
<img width="50%"  alt="image" src="https://github.com/user-attachments/assets/5156aad3-b2c0-426d-9b2b-0fee37ce8ce2" />
<br>   
<small>
Fig. 1 &ndash; The Gaussian-filtered image, the image filtered using anisotropic diffusion and the input image.
</small>
</div>

# Implementation 

If the image is not a float type, the image is converted to float and the values in the image are divided by the maximum of the data type, i.e. 255 for uint8 and 65535 for uint16. The anisotropic diffusion filter is applied on the result and the image is scaled back to the original range and converted to its original data type.

# Options

<div align="center">
<img width="35%" alt="image" src="https://github.com/user-attachments/assets/063fa6c5-911e-4c22-ae13-7e1015db4b0d" />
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
   <dt>step xy</dt>
    <dd>
    The voxel size in the x and y dimensions.
    </dd>
   <dt>step z</dt>
    <dd>
    The voxel size in the Z dimension.
    </dd>
    <dt>equation</dt>
    <dd>
     The options are:
      
 * favour high contrast edges <a href="#lit-ref-01">[1]</a>
 * favour wide regions <a href="#lit-ref-01">[1]</a>
 * Tukey's biweight function <a href="#lit-ref-01">[2]</a>

    </dd>
 </dl>

# Equations

The discrete anisotropic diffusion equation:

$$
I_s^{t+1} = I_s^t + \frac{\lambda}{\left|\eta_s \right|}  \sum_{p\in\eta_s} g(\nabla I_{s,p})\nabla I_{s,p} ~~~~~~~~~~(1)
$$

where

  * $I_s^t$ is the image at the pixel position $s$ at iteration $t$
  * $\lambda$ determines the rate of diffusion
  * $\eta_s$ the spatial neighbourhood of pixel $s$

and the gradient magnitude in a given direction is

$$
\nabla I_{s,p} = I_p - I_s^t,~~~~ p \in \eta_s ~~~~~~~~~~(2)
$$

The three $g(.)$ functions are:

$$
  g(x) = \exp(-\frac{x^2}{\kappa^2}) ~~~~~~~~~~(3)
$$

$$
  g(x) = \frac{1}{1 + \frac{x^2}{\kappa^2}} ~~~~~~~~~~(4)
$$

$$
  g(x) =  \begin{cases} 
                    \frac{1}{2}[1-(\frac{x}{\kappa \sqrt{2}})^2]^2 & \left|x \right| \leq \kappa \sqrt{2}\\ 
                    0 & \textrm{otherwise} \end{cases}  ~~~~~~~~~~ (5)
$$

# Library

 * [medpy](https://loli.github.io/medpy/reference/generated/medpy.filter.smoothing.anisotropic_diffusion.html#medpy.filter.smoothing.anisotropic_diffusion)

# Literature

<a id="lit-ref-01"></a>
1. Perona, P., Malik, J., 1990. [Scale-space and edge detection using anisotropic diffusion](https://doi.org/10.1109/34.56205). IEEE Trans. Pattern Anal. Machine Intell. 12, 629–639.
1. Black, M.J., Sapiro, G., Marimont, D.H., Heeger, D., 1998. [Robust anisotropic diffusion. IEEE Trans. on Image Process](https://doi.org/10.1109/83.661192). 7, 421–432.
