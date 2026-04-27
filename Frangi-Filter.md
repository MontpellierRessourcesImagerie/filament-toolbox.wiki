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
<dt>alpha</dt><dd>Sensitivity of the filter to deviation from a plate like structure</dd>
<dt>beta</dt><dd>Sensitivity of the filter to deviation from a blob like structure</dd>
<dt>gamma</dt><dd>Sensitivity to areas of high variance. If None, half of the maximum Hessian norm is used</dd>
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

Let $\lambda_k$ be the eigenvalue with the $k$-th smallest magnitude:

$$
\left|\lambda_1\right| \leq \left|\lambda_2\right| \leq \left|\lambda_3\right| ~~~~~~~~~~(3) 
$$

For a bright tubular structure on a dark background:

$$
\begin{align}
\left|\lambda_1\right| &\approx 0  \\
\left|\lambda_1\right| &\ll \left|\lambda_2\right| \\
\lambda_2 &\approx \\lambda_3
\end{align} ~~~~~~~~~~(4) 
$$

The dissimilarity from blob-like structures is:

$$
\mathcal{R_B} = \frac {\left|\lambda_1\right|}{\sqrt{\left|\lambda_2 \lambda_3\right|}} ~~~~~~~~~~(5) 
$$

The dissimilarity from plate-like structures is:

$$
\mathcal{R_A} = \frac{\left|\lambda_2\right|}{\left|\lambda_3\right|}  ~~~~~~~~~~(6) 
$$

The Frobenius matrix norm is used as a measure of "second order structureness":

$$
\mathcal{S} = \left\Vert\mathcal{H}\right\Vert_F = \sqrt{\sum_{j\le D}{\lambda_j^2}}  ~~~~~~~~~~(7) 
$$

Combining the above terms yields the vesselness function.

$$
 \mathcal{V}_0(s) = \left\\{\begin{array}
       00 &\mbox{if} & \lambda_2 > 0 \mbox{ or } \lambda_3 > 0 \\
       \left(1-e^{-\frac{\mathcal{R_A}^2}{2\alpha^2}}\cdot e^{-\frac{\mathcal{R_B}^2}{2\beta^2}}\cdot\left(1-e^{-\frac{\mathcal{S}^2}{2\gamma^2}}\right)\right)&&
 \end{array}\right. ~~~~~~~~~~(8)
$$

where $\alpha$, $\beta$ and $\gamma$ control the sensitivity of the filter to the measures $\mathcal{R_A}$, $\mathcal{R_B}$, and $\mathcal{S}$.

# Library
 - [skimage](https://scikit-image.org/docs/0.25.x/api/skimage.filters.html#skimage.filters.frangi)

# Literature

Frangi, A.F., Niessen, W.J., Vincken, K.L., Viergever, M.A., 1998. [Multiscale vessel enhancement filtering]( https://doi.org/10.1007/BFb0056195), in: Wells, W.M., Colchester, A., Delp, S. (Eds.), Medical Image Computing and Computer-Assisted Intervention — MICCAI’98, Lecture Notes in Computer Science. Springer Berlin Heidelberg, Berlin, Heidelberg, pp. 130–137.