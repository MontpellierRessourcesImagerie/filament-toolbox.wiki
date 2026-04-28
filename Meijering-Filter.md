# Introduction

The Meijering Filter is a ridge filter that calculates a measure of the vesselness or tubeness for each pixel, based on the eigenvalues of the local Hessian matrix.


<div align="center">
<img width="45%" alt="frangi filter" src="https://github.com/user-attachments/assets/0adcf10b-f986-435b-8629-6b21c14abdd0" />
<br>   
<small>
Fig. 1 &ndash; The input image and the Meijering filtered versions of the image with sigmas=[1,3], alpha=None.
</small>
</div>

# Options

<div align="center">
<img width="20%"  alt="image" src="https://github.com/user-attachments/assets/76bd11b8-58aa-40bc-ac18-f6bdb0b5fce5" />
<br>   
<small>
Fig. 2 &ndash; The options of the Meijering Filter.
</small>
</div>
<dl>
<dt>sigmas</dt><dd>A list of scales that should correspond to the different sizes of vessels in the image.</dd>
<dt>alpha</dt><dd>Shaping filter constant, that selects maximally flat elongated features. The default, None, selects the optimal value -1/(ndim+1)</dd>
<dt>black ridges</dt><dd>When selected the filter detects black ridges, otherwise white ridges</dd>
<dt>mode</dt> <dd>The mode defines what happens at the edges of the image. Possible values are reflect, constant (0.0), nearest, mirror and warp</dd>
</dl>

# Equations

The local second-order derivatives of the image are calculated by convolution with the second-order derivatives of the Gaussian kernel.

$$
f_{ij}(x) = (f*G''_{ij})(x), \mbox{  with  } G''_{ij}(x) \triangleq \left( \frac{\partial^{2}}{\partial_i\partial_j}G\right)(x)  ~~~~~~~~~~(1) 
$$

The eigenvectors and eigenvalues are computed from a slightly modified Hessian matrix.


$$ 
\mathcal{\breve{H}}_f(x) = \begin{bmatrix} 
 f_{xx}(x) + \alpha f_{yy}(x) + \alpha f_{zz}(x) & (1-\alpha)f_{xy}(x) & (1-\alpha)f_{xz}(x)\\ 
 (1-\alpha)f_{xy}(x) & f_{yy}(x) + \alpha f_{xx}(x) + \alpha f_{zz}(x) & (1-\alpha)f_{yz}(x) \\
 (1-\alpha)f_{xz}(x) & (1-\alpha)f_{yz}(x) & f_{zz}(x) + \alpha f_{yy}(x) + \alpha f_{xx}(x) 
 \end{bmatrix}   ~~~~~~~~~~(2) 
$$

With the eigenvectors $v'_i(x)$ and eigenvalues $\lambda'_i(x)$ of the modified Hessian matrix and the eigenvectors $v_i(x)$ and eigenvalues $\lambda_i(x)$ of the original Hessian Matrix we obtain:

$$
\left\\{ \begin{array}
    _v'_1(x)=v_1(x) \\
    v'_2(x)=v_2(x) \\
    v'_3(x)=v_3(x)
\end{array} \right. \mbox{  and  } \left\\{ \begin{array} 
    _\lambda'_1(x) = \lambda_1(x) + \alpha\lambda_2(x) + \alpha\lambda_3(x)\\
    \lambda'_2(x) = \lambda_2(x) + \alpha\lambda_1(x) + \alpha\lambda_3(x) \\
    \lambda'_3(x) = \lambda_3(x) + \alpha\lambda_1(x) + \alpha\lambda_2(x)
\end{array} \right. ~~~~~~~~~~(3) 
$$

The "Neuriteness" is given by:

$$
\rho(x) = \left\\{ \begin{array}
 _\frac{\lambda(x)}{\lambda_{min}} & \mbox{   if   } & \lambda(x) < 0 \\
 0 & \mbox{   if   } & \lambda(x) \ge 0
\end{array} \right. ~~~~~~~~~~(4) 
$$

where $\lambda(x)$ is the eigenvalue with the largest magnitude at x and $\lambda_{min}$ is the smallest $\lambda$ over all pixels.

# Implementation

The [implementation](https://github.com/scikit-image/scikit-image/blob/v0.26.0/src/skimage/filters/ridges.py) in skimage works as follows.

1. The image is converted to a float type
1. If the user asks for white ridges, the converted image is multiplied by minus 1
1. If alpha is not given, it is set to 1 / (image.ndim + 1), i.e. 1/4 for 3D and 1/3 for 2D.
1. A 3x3 or 2x2 matrix mtx with 1 in the diagonal and alpha elsewhere is created
1. For each given sigma:
   1.  Compute normalized eigenvalues $l_i = e_i + \sum_{j!=i} alpha * e_j$, by taking the dot-product of mtx with the eigenvalues for each pixel
   1. Get the eigenvalue with the largest magnitude at each pixel
   1. Remove negative values
   1. Normalize to the [0,1] by dividing each value by the maximum of all eigenvalues
   1. Take the maximum value for the current sigma and the previous sigma (or zero if this is the first).

# Library
 - [skimage](https://scikit-image.org/docs/0.25.x/api/skimage.filters.html#skimage.filters.meijering)


# Literature

1. Meijering, E., Jacob, M., Sarria, J. ‐C. F., Steiner, P., Hirling, H., Unser, M., 2004. [Design and validation of a tool for neurite tracing and analysis in fluorescence microscopy images. Cytometry](https://doi.org/10.1002/cyto.a.20022). Pt A 58A, 167–176. 
