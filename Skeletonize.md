# Introduction

The morphological skeletonization calculates a one pixel wide centerline of a binary mask, by iterative eroding pixels, as long as the connectivity remains unchanged. The most commonly used algorithms are those of Zhang <a href="#lit-ref-1">[1]</a> for 2D and Lee <a href="#lit-ref-2">[2]</a> for 2D and 3D.

<div align="center">
<img width="50%"  alt="image" src="https://github.com/user-attachments/assets/16b25679-ba86-4197-a68c-6c267f10dfe9" />
<br>   
<small>
Fig. 1 &ndash; The skeleton calculated with Zhang in yellow and Lee in blue. Pixels in the result of both algorithms are white.
</small>
</div>

# Options

<div align="center">
<img width="20%"  alt="image" src="https://github.com/user-attachments/assets/ff5c3435-9ddc-4eb3-9653-d7f961d76cda" />
<br>   
<small>
Fig. 1 &ndash; The options are the input mask and the skeletonization method.
</small>
</div>

<dl>
<dt>image</dt><dd>The labels layer containing the input mask</dd>
<dt>method</dt><dd>The skeltonization method <code>zhang</code> for 2D images or <code>lee</code> for 2D and 3D images</dd>
</dl>

# Literature

<a id="lit-ref-1"></a>
1. Zhang, T.Y., Suen, C.Y., 1984. [A fast parallel algorithm for thinning digital patterns](https://doi.org/10.1145/357994.358023). Commun. ACM 27, 236–239. 

<a id="lit-ref-2"></a>
1. Lee, T.C., Kashyap, R.L., Chu, C.N., 1994. [Building Skeleton Models via 3-D Medial Surface Axis Thinning Algorithms](https://doi.org/10.1006/cgip.1994.1042). CVGIP: Graphical Models and Image Processing 56, 462–478. 


