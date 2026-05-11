# Introduction

For an object in 3D, the local thickness at any point of the object is defined as the radius of the largest sphere that fits within the object and contains the point.

<div align="center">
<img width="55%"  alt="image" src="https://github.com/user-attachments/assets/f179f1cf-35c0-448f-b110-ab74bcd34c3b" />
<br>   
<small>
Fig. 1 &ndash; A binary mask and the local thickness.
</small>
</div>

# Options

<div align="center">
<img width="25%"  alt="image" src="https://github.com/user-attachments/assets/4ca4f61e-60ce-45d8-ace4-958e2c66bf6b" />
<br>   
<small>
Fig. 1 &ndash; The options of the local thickness operation.
</small>
</div>

<dl>
<dt>scale</dt><dd>The factor by which the image is scaled, to make the operation faster. Should be <= 1</dd>
</dl>

# Implementation

For 3D images the image resolution must be isotropic to obtain correct results.

The implementation calculates the distance map and uses n-times a greyscale dilation with a "spherical" structuring element of size 1, if n is the largest value in the distance map. The greyscale dilation takes the maximum over the values in the structuring element for each pixel of the distance map.

To further accelerate the calculation, the image can be scaled down for the calculation by a factor and the resulting values will be scaled by the factor.

The image resolution and the voxel size need to both to be isotropic for correct results. That means for an anisotropic image, deconvolution needs to be applied and the image needs to be resampled to obtain an isotropic voxel size. In that case the result in pixel can be multiplied by the voxel size (which now is the same in all dimensions) to obtain the thickness in the physical unit.

# Equations

The local thickness at a voxel in an object is defined as the radius of the largest sphere, that contains the voxel and that fits completely into the object.

$$
  t(\vec{x}) = \max\left\\{r \in \mathbb{R}:\vec{x} \in S(\vec{c},r) \subseteq A,\vec{c} \in \mathbb{R}^3\right\\}  ~~~~~~~~~~(1)
$$ 

where $A \subset \mathbb{R}^3$ is an object in the image and $S$ is a sphere centered at $\vec{c}$ with radius $r$. The local thickness outside of an object is usually set to zero: $t(x) = 0$ for $x$ outside $A$.

A naive implementation would have to consider multiple points $\vec{c}$ and multiple radii $r$ for each point $\vec{x}$. A more efficient implementation is based on the distance map and dilation (maximum over the structuring element) with spherical structuring elements of different radii. 

The distance map is defined as:

$$
  d(\vec{x}) = \max\left\\{r \in  \mathbb{R}: S(\vec{x}, r) \subseteq A \right\\} ~~~~~~~~~~(2)
$$

The grayscale super-level of the distance map for a radius r is the distance map with all values bigger than r set to zero.

$$
 d_r(\vec{x}) = \begin{cases} 
                  d(\vec{x}) & r \leq d(\vec{x}) \\
                  0 & \textrm{elsewhere}
                 \end{cases}  ~~~~~~~~~~ (3)
$$

Let $d_r \bigoplus S_r$ be the dilation of the super-level r of the distance map with the sphere of radius r. It is evident that the local thickness is larger than this dilation for every $r$:

$$
 (d_r \bigoplus S_r)(\vec{x}) \leq t(\vec{x}) \mbox{, for every }r \in  \mathbb{R}  ~~~~~~~~~~ (4)
$$

We also know that if r is equal to the local thickness, the dilation of the super-level r of the distance map with the sphere of radius r is also equal to the local thickness. Therefore the local thickness is:

$$
 t = \max\left\\{d_r \bigoplus S_r, r \in \mathbb{R}\right\\} ~~~~~~~~~~ (5)
$$

# Library
 
 - [localthickness](https://github.com/vedranaa/local-thickness)

# Literature

1. Dahl, V.A., Dahl, A.B., 2023. [Fast Local Thickness](https://doi.org/10.1109/CVPRW59228.2023.00456), in: 2023 IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW). Presented at the 2023 IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW), IEEE, Vancouver, BC, Canada, pp. 4336–4344. 




