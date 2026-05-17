# Introduction

The morphological skeletonization calculates a one pixel wide centerline of a binary mask, by iterative eroding pixels, as long as the connectivity remains unchanged. The most commonly used algorithms are those of Zhang <a href="#lit1">[1]</a> for 2D and Lee <a href="#lit2">[2]</a> for 2D and 3D.

<div align="center">
<img width="50%"  alt="image" src="https://github.com/user-attachments/assets/16b25679-ba86-4197-a68c-6c267f10dfe9" />
<br>   
<small>
Fig. 1 &ndash; The skeleton calculated with Zhang in yellow and Lee in blue. Pixels in the result of both algorithms are white.
</small>
</div>

# Literature

<dev id="lit-1"></dev>
1. Zhang, T.Y., Suen, C.Y., 1984. [A fast parallel algorithm for thinning digital patterns](https://doi.org/10.1145/357994.358023). Commun. ACM 27, 236–239. 

<dev id="lit-2"></dev>
1. Lee, T.C., Kashyap, R.L., Chu, C.N., 1994. [Building Skeleton Models via 3-D Medial Surface Axis Thinning Algorithms](https://doi.org/10.1006/cgip.1994.1042). CVGIP: Graphical Models and Image Processing 56, 462–478. 


