# Introduction

The medial axis transform (MAT) [1] is defined as the set of all points inside of the region, that have more than one closest point on the border of the region. From the MAT, i.e. the point set together with the closest distance to the border for each point, the object can be reconstructed as the envelop of the circles around the points of the MAT with the radius given by the distance for each point.

<div align="center">
<img width="25%"  alt="image" src="https://github.com/user-attachments/assets/046df8fa-5fff-4414-ac16-5737ba1d4c6d" />
<img width="40%"  alt="image" src="https://github.com/user-attachments/assets/7868bd9e-c42c-4cc3-a76b-5e8f241a37ae" />
<br>   
<small>
Fig. 1 &ndash; The medial axis transform of a 2D binary mask, calculated with the <code>ridge of edt</code> method (left) and the medial axis transform of a 3D binary mask calculated with the <code>kimimaro (teasar)</code> method [2] (right).
</small>
</div>

# Options

<div align="center">
<img width="20%"  alt="image" src="https://github.com/user-attachments/assets/cbf46f02-fbaa-40b0-9ea3-356e0fc98c85" />
<br>   
<small>
Fig. 2 &ndash; The options of the medial axis transform.
</small>
</div>

<dl>
<dt>image</dt><dd>The image must be a 2D binary mask</dd>
<dt>method</dt><dd>The method to use. Available methods are <code>ridge of edt</code> for 2D images and <code>kimimaro (teasar)</code> for 2D and 3D images.</dd>
<dt>return distances</dt><dd>If selected the euclidean distance map or the ridge of the euclidean distance map is returned in addition to the MAT point set.</dd>
</dl>

<div align="center">
<img width="40%"  alt="image" src="https://github.com/user-attachments/assets/c305a707-5f62-430a-bedc-62983093c855" />
<br>   
<small>
Fig. 3 &ndash; The options of the <code>kimimaro (teasar)</code>-method.
</small>
</div>

<dl>
<dt>scale</dt><dd>Scale of the invalidation sphere, determines together with <code>const</code>, how many details of the object will be captured.</dd>
<dt>const</dt><dd>A constant, that fixes the minimal possible size of the invalidation sphere; determines together with <code>scale</code> how many details of the object will be captured.</dd>
<dt>pdrf scale</dt><dd>The penalized distance from root field consists of a term that penalizes voxels with their distance from the border and a term that adds the normalized distance from the root. The pdrf scale is a factor that scales the first term.</dd>
<dt>pdrf exponent</dt><dd>The exponent of the first term of the penalized distance from root field</dd>
<dt>soma acceptance threshold</dt><dd>A connected component in the image that contains a radius beyond this value is classified as containing a soma</dd>
<dt>soma detection threshold<dt><dd>Threshold beyond which holes in a soma will be filled in and the soma will be tested again.</dd>
<dt>soma invalidation const</dt><dd>Soma invalidation avoids that there will be skeleton branches inside the soma, instead they will start at the border of the soma. A constant used in the one time soma root invalidation</dd>
<dt>soma invalidation scale</dt><dd>The scale factor used in the one time soma root invalidation</dd>
<dt>dust threshold</dt><dd>Connected components with a number of voxels below the threshold are ignored.</dd>
<dt>fix branching</dt><dd>If selected the algorithm is kept from creating skeleton branch points too early</dd>
<dt>fix borders</dt><dd>This feature makes it easier to connect the skeletons of adjacent image volumes that do not fit in RAM</dd>
<dt>fix avocados</dt><dd>Fix problems that can occur in the nucleus of the soma.</dd>
<dt>fill holes</dt><dd>Remove holes and labels completely included in other labels</dd>
<dt>parallel</dt><dd>The number of processor cores that will be used. Use 0 to use all available cores.</dd>
</dl>

# Implementation

## Ridge of EDT method

The operation only works on 2D images. This algorithm computes the medial axis transform of an image as the ridges of its distance transform. You can get an estimate of the half-width distribution of the filaments by running connected components labelling on the MAT result and using the measure labels operation with the MAT skeleton and the MAT-edt. Note that this works, since, due to the implementation, the ridge of the edt and the skeleton are the same points. When creating the skeleton and an edt independently this will in practice usually not be the case.

Note: You need to eliminate objects touching the borders of the image. Since there borders are not fully known, the MAT can not be calculated correctly for them.

## Kimimaro (teasar) method

The implementation takes a binary mask as an input and calculates the MAT as a binary mask of the skeleton and the ridge of the EDT.

1. Find an arbitrary foreground voxel
2. Find the furthest away point from that voxel, this is the root
3. Calculate the penalized distance from root field pdrf:

$$
\mathbb{P}(x,y,z) = \mathbf{k} \left( 1 - \frac{\mathbb{D}(x,y,z)}{\max(\mathbb{D})^{1.01}} \right)^\mathbf{r} + \frac{\mathbb{D}_r}{\max(\mathbb{D}_r)} ~~~~~~~~~~(1)
$$

where $\mathbb{D}(x,y,z)$ is the euclidean distance of the voxel from the boundary, $k$ is the pdrf scale, r the pdrf exponent and $\mathbb{D}_r$ the geodesic distance from the root. The first term will keep the tracing in the middle and the second term makes sure that there is always a gradient for the tracing.  

4. Find the most geodescically distant point p from the root

5. Use Dijkstra's algorithm to find the shortest path from the root to p through the pdrf.

6. Invalidate foreground pixels around the shortest path by using a rolling ball of variable radius $r$ centred on the path:

$$
 r(x,y,z) = \mathbf{scale} \cdot \mathbb{D}(x,y,z) + \mathbf{const} ~~~~~~~~~~(2)
$$

7. Find the point with the maximal distance from root among the remaining point/

8. Repeat the procedure from step 5, until no more foreground pixels are left

# Library

 - [skimage](https://scikit-image.org/docs/stable/api/skimage.morphology.html#skimage.morphology.medial_axis)
 - [kimimaro](https://github.com/seung-lab/kimimaro)

# Literature

1. H. Blum, [A transformation for extracting new descriptors of shape](https://pageperso.lif.univ-mrs.fr/~edouard.thiel/rech/1967-blum.pdf), en: W. Wathen-Dunn (ed), Model for the perception of speech and Visual from, MIT Press, Cambrige, MA, U.S.A., p. 362-380, 1967.

2. Sato, M., Bitter, I., Bender, M.A., Kaufman, A.E., Nakajima, M., 2000. [TEASAR: tree-structure extraction algorithm for accurate and robust skeletons](https://doi.org/10.1109/PCCGA.2000.883951), in: Proceedings the Eighth Pacific Conference on Computer Graphics and Applications. Presented at the the Eighth Pacific Conference on Computer Graphics and Applications, IEEE Comput. Soc, Hong Kong, China, pp. 281–449. 