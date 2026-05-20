# Introduction

The medial axis transform (MAT) [1] is defined as the set of all points inside of the region, that have more than one closest point on the border of the region. From the MAT, i.e. the point set together with the closest distance to the border for each point, the object can be reconstructed as the envelop of the circles around the points of the MAT with the radius given by the distance for each point.

<div align="center">
<img width="25%"  alt="image" src="https://github.com/user-attachments/assets/046df8fa-5fff-4414-ac16-5737ba1d4c6d" />
<br>   
<small>
Fig. 1 &ndash; The medial axis transform of a binary mask.
</small>
</div>

# Options

<div align="center">
<img width="20%"  alt="image" src="https://github.com/user-attachments/assets/a3e94a54-1a61-45f0-b150-aec551f4332e" />
<br>   
<small>
Fig. 2 &ndash; The options of the medial axis transform.
</small>
</div>

<dl>
<dt>image</dt><dd>The image must be a 2D binary mask</dd>
<dt>return distances</dt><dd>If selected the euclidean distance map is returned in addition to the MAT point set.</dd>
</dl>

# Implementation

The operation only works on 2D images. This algorithm computes the medial axis transform of an image as the ridges of its distance transform. You can get an estimate of the half-width distribution of the filaments by running connected components labelling on the MAT result and using the measure labels operation with the MAT skeleton and the MAT-edt.  Note that this works since due to the implementation the ridge of the edt and the skeleton are the same points. When creating the skeleton and an edt independently this will in practice usually not be the case.

Note: You need to eliminate objects touching the borders of the image. Since there borders are not fully known, the MAT can not be calculated correctly for them.

# Library

 - [skimage](https://scikit-image.org/docs/stable/api/skimage.morphology.html#skimage.morphology.medial_axis)

# Literature

1. H. Blum, [A transformation for extracting new descriptors of shape](https://pageperso.lif.univ-mrs.fr/~edouard.thiel/rech/1967-blum.pdf), en: W. Wathen-Dunn (ed), Model for the perception of speech and Visual from, MIT Press, Cambrige, MA, U.S.A., p. 362-380, 1967.