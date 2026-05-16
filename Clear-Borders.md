# Introduction

Objects touching the borders of the image might not be entirely in the image and must be eliminated from measurements. The operation removes the labels touching the borders of the image.

<div align="center">
<img width="50%"  alt="image" src="https://github.com/user-attachments/assets/ec3ca61d-dea2-4141-b175-12f59c96884c" />
<br>   
<small>
Fig. 1 &ndash; The original labels and the same image with the labels touching the borders removed.
</small>
</div>

# Options

<div align="center">
<img width="25%"  alt="image" src="https://github.com/user-attachments/assets/55d237c4-3f15-44be-9dee-52b48515aa59" />
<br>   
<small>
Fig. 2 &ndash; The operation has no options besides the label image.
</small>
</div>

<dl>
<dt>image</dt><dd>The labels on which to run the operation.</dd>
</dl>

# Library

 - [skimage](https://scikit-image.org/docs/stable/api/skimage.segmentation.html#skimage.segmentation.clear_border)




