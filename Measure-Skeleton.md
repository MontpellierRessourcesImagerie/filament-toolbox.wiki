# Introduction

Measure the lengths of the branches of a skeleton.

<div align="center">
<img width="75%"  alt="image" src="https://github.com/user-attachments/assets/20e1c7b6-cffe-4a65-9447-c2f807119f85" />
<br>   
<small>
Fig. 1 &ndash; The branches of the skeleton.
</small>
</div>

<div align="center">
<img width="100%"  alt="image" src="https://github.com/user-attachments/assets/81ebb04e-5d69-441d-9a8f-1f1c6ef9ab9a" />
<br>   
<small>
Fig. 2 &ndash; The measurements of the branches of the skeleton.
</small>
</div>

# Implementation

The input image must be a skeleton, i.e. it must contain structures with a width of 1 pixel. It does not need to be a mask. The pixel values can be integer or float values. Each isolated component will become a skeleton and each skeleton will be divided into branches. For each branch the length, the mean intensity on the branch and its standard deviation will be measured. Measurements will use the scale of the image.

# Options

<div align="center">
<img width="25%"  alt="image" src="https://github.com/user-attachments/assets/0a4579d3-1b95-4d11-9fd6-9fdbd3785c06" />
<br>   
<small>
Fig. 3 &ndash; The options of the measure skeleton operation.
</small>
</div>

<dl>
<dt>labels</dt><dd>The labels layer containing the skeleton(s) to be measured</dd>
</dl>

# Results

<dl>
<dt>skeleton_id</dt><dd>The id of the skeleton.<dd>
<dt>node_id_src</dt><dd>The id of the source node of the branch.<dd>
<dt>node_id_dst</dt><dd>The id of the destination node of the branch.<dd>
<dt>branch_distance</dt><dd>The length of the branch.</dd>
<dt>branch type</dt><dd>The type of the branch: 0 - endpoint-to-endpoint, 1 - junction-to-endpoint, 2 - junction-to-junction, 3 - isolated cycle</dd>
<dt>mean_pixel_value</dt><dd>The mean of the pixel values on the branch</dd>
<dt>stdev_pixel_value</dt><dd>The standard deviation of the pixel values on the branch</dd>
<dt>image_coord_src</dt><dd>The coordinatesof the source node of the branch in pixel in order zyx.</dd>
<dt>image_coord_dst</dt><dd>The coordinates of the destination node of the branch in pixel in order zyx.</dd>
<dt>coord_src</dt><dd>The coordinates of the source node of the branch in scaled units in order zyx.</dd>
<dt>coord_dst</dt><dd>The coordinates of the destination node of the branch in scaled units in order zyx.</dd>
<dt>euclidean distance</dt><dd>The euclidean distance between the source node and the destination node.</dd>
</dl>

# Library

 - [Skan](https://skeleton-analysis.org/stable/index.html)

# Literature

1. Nunez-Iglesias, J., Blanch, A.J., Looker, O., Dixon, M.W., Tilley, L., 2018. [A new Python library to analyse skeleton images confirms malaria parasite remodelling of the red blood cell membrane skeleton](https://doi.org/10.7717/peerj.4312). PeerJ 6, e4312. 