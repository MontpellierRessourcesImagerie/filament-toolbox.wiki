# Introduction

The Sato Filter is a ridge filter that calculates a measure of the vesselness or tubeness for each pixel, based on the eigenvalues of the local Hessian matrix.

<div align="center">
<img width="45%" alt="sato filter" src="https://github.com/user-attachments/assets/be6ae9d4-4db1-4309-bf15-85b7bcdb261a" />
<br>   
<small>
Fig. 1 &ndash; The input image and the Sato filtered versions of the image with sigmas=[1,3].
</small>
</div>

# Options

<div align="center">
<img width="20%"  alt="image" src="https://github.com/user-attachments/assets/06977b99-a919-4bfe-b2b2-b237272980a6" />
<br>   
<small>
Fig. 2 &ndash; The options of the Sato Filter.
</small>
</div>
<dl>
<dt>sigmas</dt><dd>A list of scales that should correspond to the different sizes of vessels in the image.</dd>
<dt>black ridges</dt><dd>When selected the filter detects black ridges, otherwise white ridges</dd>
<dt>mode</dt> <dd>The mode defines what happens at the edges of the image. Possible values are reflect, constant (0.0), nearest, mirror and warp</dd>

</dl>

# Equations

The Hessian matrix of a pixel in the image is a second-order square matrix of partial derivatives of the intensity at the pixel.

$$ 
\mathcal{H}(I(x,y,z)) = \begin{bmatrix} 
\frac{\partial^{2}I} {\partial{x^{2}}}  & \frac {\partial^{2}I} {\partial{x} \partial{y}} & \frac {\partial^{2}I} {\partial{x} \partial{z}} \\ 
\frac { \partial^{2}I } {\partial{y} \partial{x}}  & \frac {\partial^{2}I} {\partial{y^{2}}} & \frac {\partial^{2}I} {\partial{y} \partial{z}} \\ 
\frac { \partial^{2}I } {\partial{z} \partial{x}}  & \frac {\partial^{2}I} {\partial{z} \partial{y}} & \frac {\partial^{2}I} {\partial{z^{2}}}
 \end{bmatrix}   ~~~~~~~~~~(1) 
$$

Let $\lambda_{s,k}$ be the eigenvalue corresponding to the $k$-th normalized eigenvector $û_{s,k}$. The eigenvector of the Hessian matrix at a point $x_0$ and scale $s$ is a vector that is only multiplied by a scalar factor, the eigenvalue, when the Hessian transformation is applied to it:

$$
\begin{align}
\mathcal{H}_{0,s} \hat{u}_{s,k} &= \lambda_{s,k} \hat{u}_{s,k} \\
\Rightarrow \lambda_{s,k} &= \hat{u}_{s,k}^T \mathcal{H}_{0,s} \hat{u}_{s,k}  
\end{align}    ~~~~~~~~~~(2) 
$$

The condition for a bright tube on a dark background is $\lambda_1 \approx 0$ and $\lambda_2 \approx \lambda_3 \ll 0$

The as a measure of vesselness the geometric mean of the eigenvalues $\lambda_2$ and $\lambda_3$ is used.

$$
\lambda_{\mbox{g-mean}_{23}} = \left\\{\begin{array} 
  _ \sqrt{\lambda_2 \lambda_3}, & \lambda_3 < \lambda_2 < 0 \\
 0, & \mbox{otherwise}
\end{array} \right. ~~~~~~~~~~(3) 
$$

# Library

 * [skimage](https://scikit-image.org/docs/0.25.x/api/skimage.filters.html#skimage.filters.sato)

# Literature

1. Sato, Y., Nakajima, S., Shiraga, N., Atsumi, H., Yoshida, S., Koller, T., Gerig, G., Kikinis, R., 1998. [Three-dimensional multi-scale line filter for segmentation and visualization of curvilinear structures in medical images](https://doi.org/10.1016/S1361-8415(98)80009-1). Medical Image Analysis 2, 143–168. 