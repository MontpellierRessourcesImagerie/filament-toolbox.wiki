# Introduction

The operation calculates the Dice and the centerline Dice metrics (clDice). The Dice metric is useful for compact objects like cells, however it is less useful for filaments, since the pixel overlap is less important than the preservation of the structure in that case.

<div align="center">
<img width="35%"  alt="image" src="https://github.com/user-attachments/assets/f96f2b5a-d9c3-42ad-a71a-79b4ffb413fc" />
<br>   
<small>
Fig. 1 &ndash; The overlay of two label images.
</small>
</div>

<div align="center">
<img width="35%"  alt="image" src="https://github.com/user-attachments/assets/fd006e07-435a-47a8-b31e-9c83c68d3518" />
<br>   
<small>
Fig. 1 &ndash; The Dice and centerline Dice metrics for the two label images.
</small>
</div>

# Options

<div align="center">
<img width="20%"  alt="image" src="https://github.com/user-attachments/assets/d4c44d97-b6bc-42c4-8a63-84015990ae96" />
<br>   
<small>
Fig. 1 &ndash; The options of the metrics calculation.
</small>
</div>

<dl>
<dt>image 1</dt> <dd>The first mask image</dd>
<dt>image 2</dt> <dd>The second mask image</dd>
<dt>Dice</dt><dd>If selected the Dice metric will be calculated</dd>
<dt>clDice</dt><dd>If selected the clDice metric will be calculated</dd>
</dl>

# Equations

## The Dice metric

The Dice-Sørensen coefficient is defined as 2 times the number of overlapping foreground voxels divided by the sum of the foreground voxels in the two masks.

$$
 DSC =  \frac{2 \left| A \cap B \right| }{ \left| A \right| + \left|B \right| }    ~~~~~~~~~~(1)
$$

# The centerline Dice metric

Let $V_L$ and $V_P$ be the ground-truth mask and the predicted mask and $S_L$ and $S_P$ the skeletons of the two masks. The topological precision is the part of the skeleton of the prediction, that lies within the ground-truth mask. 

$$
 T_{prec}(S_P , V_L) = \frac{ \left| S_P \cap V_L \right| }{ \left| S_P \right| }    ~~~~~~~~~~(2)
$$

The topological sensitivity (recall) is the part of the skeleton of the ground truth, that lies within the predicted mask.

$$
 T_{sens}(S_L , V_P) = \frac{ \left| S_L \cap V_P \right| }{ \left| S_L \right| }    ~~~~~~~~~~(3)
$$

The clDice is defined as the harmonic mean of the topological precision and the topological sensitivity.

$$
 clDice(V_L, V_P) = 2 \times \frac{T_{prec}(S_P , V_L) \times T_{sens}(S_L , V_P)}{T_{prec}(S_P , V_L) + T_{sens}(S_L , V_P)}
$$

Machine learning needs differentiable loss-functions, [3] proposes a metric which is a combination of a soft-Dice and a soft-clDice metric. 

# Literature

1. Dice, L.R., 1945. [Measures of the Amount of Ecologic Association Between Species](https://doi.org/10.2307/1932409). Ecology 26, 297–302. 

1. Sorensen, T. (1948) [A Method of Establishing Groups of Equal Amplitude in Plant Sociology Based on Similarity of Species Content and Its Application to Analyses of the Vegetation on Danish Commons](https://qiniu.pattern.swarma.org/pdf/ea7f2902-6e74-11ea-9db3-0242ac1a0005.pdf). Biologiske Skrifter/Kongelige Danske Videnskabernes Selskab, 5, 1-34.

1. Shit, S., Paetzold, J.C., Sekuboyina, A., Ezhov, I., Unger, A., Zhylka, A., Pluim, J.P.W., Bauer, U., Menze, B.H., 2021. [clDice - a Novel Topology-Preserving Loss Function for Tubular Structure Segmentation](https://doi.org/10.1109/CVPR46437.2021.01629), in: 2021 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR). Presented at the 2021 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), IEEE, Nashville, TN, USA, pp. 16555–16564. 
