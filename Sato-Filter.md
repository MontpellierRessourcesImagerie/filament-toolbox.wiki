# Introduction

The Sato Filter is a ridge filter that calculates a measure of the vesselness or tubeness for each pixel, based on the eigenvalues of the local Hessian matrix.

<div align="center">
<img width="45%" alt="sato filter" src="https://github.com/user-attachments/assets/be6ae9d4-4db1-4309-bf15-85b7bcdb261a" />
<br>   
<small>
Fig. 1 &ndash; The input image and the Sato filtered versions of the image with sigmas=[1,3].
</small>
</div>

# Options

<div align="center">
<img width="20%"  alt="image" src="https://github.com/user-attachments/assets/06977b99-a919-4bfe-b2b2-b237272980a6" />
<br>   
<small>
Fig. 2 &ndash; The options of the Sato Filter.
</small>
</div>
<dl>
<dt>sigmas</dt><dd>A list of scales that should correspond to the different sizes of vessels in the image.</dd>
<dt>black ridges</dt><dd>When selected the filter detects black ridges, otherwise white ridges</dd>
<dt>mode</dt> <dd>The mode defines what happens at the edges of the image. Possible values are reflect, constant (0.0), nearest, mirror and warp</dd>

</dl>

