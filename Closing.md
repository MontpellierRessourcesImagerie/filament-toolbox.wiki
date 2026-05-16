# Introduction

The closing operation does a dilation with the footprint, followed by an erosion with the footprint. This removes cavities and holes of a size depending on the radius of the footprint in the mask.

<div align="center">
<img width="50%"  alt="image" src="https://github.com/user-attachments/assets/2412061b-8057-4706-856d-915a62b30e0e" />
<br>   
<small>
Fig. 1 &ndash; The original mask and the mask after closing with radius 5.
</small>
</div>

# Options

<div align="center">
<img width="30%"  alt="image" src="https://github.com/user-attachments/assets/b1ad89ab-6eb9-43d7-ac7e-b9d517dbd80a" />
<br>   
<small>
Fig. 2 &ndash; Options of the operation are the footprint and its radius and the border mode.
</small>
</div>

<dl>
<dt>image</dt><dd>The input mask.</dd>
<dt>footprint</dt><dd>The footprint of the form <code>cube</code>, <code>ball</code> or <code>octahedron</code>.</dd>
<dt>radius</dt><dd>The radius of the footprint.</dd>
<dt>mode</dt><dd>The way how the borders of the image are handled. Possible values are <code>reflect</code>, <code>constant</code>, <code>nearest</code>, <code>mirror</code>, <code>wrap</code>, <code>ignore</code>, <code>min</code> and <code>max</code>.</dd>
</dl>

# Library

 - [skimage](https://scikit-image.org/docs/stable/api/skimage.morphology.html#skimage.morphology.closing)