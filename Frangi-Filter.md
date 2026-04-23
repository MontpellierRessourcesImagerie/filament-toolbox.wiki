# Introduction

The Frangi Filter is a ridge filter that calculates a measure of the vesselness or tubeness for each pixel, based on the eigenvalues of the local Hessian matrix.

<div align="center">
<img width="45%" alt="frangi filter" src="https://github.com/user-attachments/assets/ca67f77e-9c65-4e70-bce0-409bfe6736ed" />
<br>   
<small>
Fig. 1 &ndash; The input image and the Frangi filtered versions of the image with sigmas=[1,3], alpha=0.5, beta=0.5 and gamma=None.
</small>
</div>

# Options

<div align="center">
<img width="20%"  alt="image" src="https://github.com/user-attachments/assets/61db417e-94c4-4995-b690-9bd7222c05d0" />
<br>   
<small>
Fig. 2 &ndash; The options of the Frangi Filter.
</small>
</div>
<dl>
<dt>sigmas</dt><dd>A list of scales that should correspond to the different sizes of vessels in the image.</dd>
</dl>

# Equations

The Hessian matrix of a pixel in the image is a second-order square matrix of partial derivatives of the intensity at the pixel.

$$ 
H(I(x,y,z)) = \begin{bmatrix} 
\frac{\partial^{2}I} {\partial{x^{2}}}  & \frac {\partial^{2}I} {\partial{x} \partial{y}} & \frac {\partial^{2}I} {\partial{x} \partial{z}} \\ 
\frac { \partial^{2}I } {\partial{y} \partial{x}}  & \frac {\partial^{2}I} {\partial{y^{2}}} & \frac {\partial^{2}I} {\partial{y} \partial{z}} \\ 
\frac { \partial^{2}I } {\partial{z} \partial{x}}  & \frac {\partial^{2}I} {\partial{z} \partial{y}} & \frac {\partial^{2}I} {\partial{z^{2}}}
 \end{bmatrix}   ~~~~~~~~~~(1) 
$$

# Library
 - [skimage](https://scikit-image.org/docs/0.25.x/api/skimage.filters.html#skimage.filters.frangi)
