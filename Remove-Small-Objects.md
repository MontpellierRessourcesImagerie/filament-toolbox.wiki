# Introduction

The operation removes objects smaller than a given size.

<div align="center">
<img width="50%" alt="gaussian filter" src="https://github.com/user-attachments/assets/9b45cdab-1851-45ad-ab7d-c3ea3be6da32" />
<br>   
<small>
Fig. 1 &ndash; The original labels and the labels with objects of volume 64 and smaller removed.
</small>
</div>

# Options

<div align="center">
<img width="25%" alt="gaussian filter" src="https://github.com/user-attachments/assets/a3226105-f2dc-46d3-b155-a142f6aeedfb" />
<br>   
<small>
Fig. 1 &ndash; The options of the remove small objects operation.
</small>
</div>

<dl>
<dt>labels</dt><dd>The input labels</dd>
<dt>max. size</dt><dd>Labels with a volume up to (and including) this size will be removed.</dd>
</dl>

# Library

 - [skimage](https://scikit-image.org/docs/stable/api/skimage.morphology.html#skimage.morphology.remove_small_objects)

