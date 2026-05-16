# Introduction

THe value of a voxel is replaced by the maximum value in the neighbourhood defined by the footprint.

<div align="center">
<img width="50%"  alt="image" src="https://github.com/user-attachments/assets/4d9c1b03-492f-4cda-bc65-027c2f40fc07" />
<br>   
<small>
Fig. 1 &ndash; The original mask and the mask after dilation with a footprint cube of radius 5.
</small>
</div>

# Options


<div align="center">
<img width="25%"  alt="image" src="https://github.com/user-attachments/assets/5e9a05a0-94ee-4d61-bc29-492b122d424d" />
<br>   
<small>
Fig. 2 &ndash; The options of the dilate operation are the footprint, its radius and the border mode.
</small>
</div>


<dl>
<dt>image</dt><dd>The input mask.</dd>
<dt>footprint</dt><dd>The footprint of the form <code>cube</code>, <code>ball</code> or <code>octahedron</code>.</dd>
<dt>radius</dt><dd>The radius of the footprint.</dd>
<dt>mode</dt><dd>The way how the borders of the image are handled. Possible values are <code>reflect</code>, <code>constant</code>, <code>nearest</code>, <code>mirror</code>, <code>wrap</code>, <code>ignore</code>, <code>min</code> and <code>max</code>.</dd>
</dl>

# Library

 - [skimage](https://scikit-image.org/docs/stable/api/skimage.morphology.html#skimage.morphology.dilation)
