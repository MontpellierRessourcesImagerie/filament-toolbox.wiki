# Introduction

The operation labels the connected components in a mask.

<div align="center">
<img width="50%"  alt="image" src="https://github.com/user-attachments/assets/97256c46-4396-4b52-9b82-84ffc9d968e3" />
<br>   
<small>
Fig. 1 &ndash; The binary mask and the connected components.
</small>
</div>

# Options

<div align="center">
<img width="25%"  alt="image" src="https://github.com/user-attachments/assets/fc561dab-28ba-483c-ae58-212dd925147f" />
<br>   
<small>
Fig. 2 &ndash; The options of the label operation.
</small>
</div>

<dl>
<dt>image</dt> <dd>The input mask</dd>
<dt>connectivity</dt> <dd>1, 2 or 3. Maximum number of orthogonal hops to consider a pixel/voxel as a neighbor.</dd>
</dl>

# Library

 - [skimage](https://scikit-image.org/docs/stable/api/skimage.measure.html#skimage.measure.label)