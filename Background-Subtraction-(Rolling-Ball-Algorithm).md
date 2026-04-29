# Introduction

The rolling ball algorithm is used to estimate and remove the inhomogeneous background of an image. The method is a generalization of the rolling-ball algorithm [[1]](#ref-1) to estimate the background intensity of an n-dimensional image.

<div align="center">
<img width="35%"  alt="image" src="https://github.com/user-attachments/assets/1e983830-e0c1-4985-9f56-dfc878c2161e" />
<br>   
<small>
Fig. 1 &ndash; The input image and the image after the background correction with radius 10.
</small>
</div>

# Options

<div align="center">
<img width="15%" alt="image" src="https://github.com/user-attachments/assets/35d42826-c7c1-416f-9ec2-db7d828d76c3" />
<br>
<small>
Fig. 2 &ndash; The background correction widget.
</small>
</div>
<dl>
<dt>radius</dt><dd>The radius of the rolling ball, should be larger than the radius of the smallest structure you want to keep.</dd>
</d>

# Library

 - [skimage](https://scikit-image.org/docs/stable/api/skimage.restoration.html#skimage.restoration.rolling_ball)

# Literature

1. Sternberg, 1983. [Biomedical Image Processing](https://doi.org/10.1109/MC.1983.1654163). Computer 16, 22–34.
<a id="ref-1"></a>