# Introduction

The median filter replaces the value of a pixel by the median of the values in the neighbourhood of the pixel. 

<div align="center">
<img width="45%" alt="gaussian filter" src="https://github.com/user-attachments/assets/3d672544-4478-4673-b512-213e9af3e043" />
<br>   
<small>
Fig. 1 &ndash; The input image and Median filtered versions of the image with sigma (3,1), with footprint cube radius 2 and footprint octahedron and radius 2.
</small>
</div>

# Implementation

When the footprint is none, the filter size is $size_{xy} \times size_z$, otherwise the footprint with the given radius is used.

# Options


<div align="center">
<img width="25%" alt="options gaussian filter" src="https://github.com/user-attachments/assets/610a8691-1e9c-4074-aee4-2ac7bb944614" />
<br>
<small>
Fig. 2 &ndash; The Median filter widget.
</small>
</div>

<dl>
<dt>size xy</dt><dd>The size of the filter in the x and y-dimension</dd>
<dt>size z</dt><dd>The size of the filter in the z-dimension</dd>
<dt>foorprint</dt><dd>The footprint defines the neighbourhood around a pixel in which the median is calculated</dd>
<dt>radius</dt><dd>The radius of the footprint</dd>
<dt>mode</dt> <dd>The mode defines what happens at the edges of the image. Possible values are reflect, constant (0.0), nearest, mirror and warp</dd>
</dL>

# Library

 - [scipy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.ndimage.median_filter.html#scipy.ndimage.median_filter)

 