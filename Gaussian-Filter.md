# Introduction 

A convolution filter with a kernel build from the values of a Gaussian with the given $\sigma$.

$$
G(x,y) = \frac{1}{2\pi\sigma^2}e^{-\frac{x^2+y^2+z^2}{2\sigma^2}} ~~~~~~~~~~(1)
$$

<div align="center">
<img width="50%" alt="gaussian filter" src="https://github.com/user-attachments/assets/9762836a-6df8-4a8d-83e6-c79999bdb4ff" />
<br>   
<small>
Fig. 1 &ndash; The input image and Gaussian filtered versions of the image with growing sigma from the upper left to the lower right.
</small>
</div>

# Implementation 

The multidimensional filter is implemented as a sequence of 1-D convolution filters. The Gaussian kernel will have size 

$$ d_k = 2 \cdot round(4 \cdot \sigma) + 1 ~~~~~~~~~~(2) $$

# Options

<div align="center">
<img width="25%" alt="options gaussian filter" src="https://github.com/user-attachments/assets/cfe53b67-d0a3-42da-8cf7-272b7fbb45ae" />
<br>
<small>
Fig. 2 &ndash; The Gaussian filter widget.
</small>
</div>

<dl>
<dt>sigma xy<dt> <dd>The sigma of the Gaussian filter in the x and y dimensions</dd>
<dt>sigma z<dt> <dd>The sigma of the Gaussian filter in the z dimension</dd>
<dt>mode</dt> <dd>The mode defines what happens at the edges of the image. Possible values are reflect, constant (0.0), nearest, mirror and warp</dd>
</dl>

# Library

 - [scipy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.ndimage.gaussian_filter.html)