# Introduction

Microscopy images often have smaller voxel size in the xy-plane than in the z-dimension. Isotropic Resampling will add interpolated z-slices to the stack, so that the voxel size becomes isotropic. Please keep in mind that this only makes the voxel size isotropic, not the resolution.


<div align="center">
<img width="50%"  alt="image" src="https://github.com/user-attachments/assets/4d1bb042-08ce-4a9f-af46-769211ce85ba" />
<br>   
<small>
Fig. 1 &ndash; An image with an aspect ratio of 3.4 between the z and xy voxel size. After the isotropic resampling the aspect ratio is 1.
</small>
</div>

# Implementation

The operation calculates the aspect ratio and resizes the image with a factor corresponding to the aspect ratio in z and 1 in x and y.

# Options

<div align="center">
<img width="25%"  alt="image" src="https://github.com/user-attachments/assets/07d8aa01-df14-421d-8bb1-abbe07d59240" />
<br>   
<small>
Fig. 2 &ndash; The only option of the operation is the input image.
</small>
</div>

<dl>
<dt>image</dt><dd>The input image.</dd>
</dl>

# Library

 - [skimage](https://scikit-image.org/docs/stable/api/skimage.transform.html#skimage.transform.rescale)