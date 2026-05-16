# Introduction

The euclidean distance transform, maps each voxel of a mask to its euclidean distance to the background.

<div align="center">
<img width="45%"  alt="image" src="https://github.com/user-attachments/assets/8d5768e1-547e-4f9f-ae7a-717a6094e3e7" />
<br>   
<small>
Fig. 1 &ndash; The voxel values represent the shortest euclidean distance to a background voxel. 
</small>
</div>

# Options

<div align="center">
<img width="35%"  alt="image" src="https://github.com/user-attachments/assets/1969f738-de7a-4d90-92d7-6d3152e778d3" />
<br>   
<small>
Fig. 1 &ndash; The only option of the operation is the input mask. 
</small>
</div>

<dl>
<dt>image</dt><dd>The input mask to which the distance transform is applied.</dd>
</dl>

# Library

 - [scipy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.ndimage.distance_transform_edt.html#scipy.ndimage.distance_transform_edt)