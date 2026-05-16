# Introduction

The operation measures a number of features for the given labels. 

<div align="center">
<p float="left">
<img width="25%" src="https://github.com/user-attachments/assets/85bb7c2d-fcbd-436a-951f-34ad534763b8" />
<img width="50%" src="https://github.com/user-attachments/assets/cf54bd2f-439e-4aa2-8762-17ee3a7aa0de" />
<br>   
<div>
<small>
Fig. 1 &ndash; The input labels and some measurements.
</small>
</div>
</p>
</div>

# Options

<div align="center">
<img width="25%" alt="gaussian filter" src="https://github.com/user-attachments/assets/aa853756-4ff8-47ca-96fc-f1ed32d42ec6" />
<br>   
<small>
Fig. 2 &ndash; The operation works on the input labels. For intensity measurements an additional intensity image can be provided. The options button opens a dialog that allows to select the features to be measured.
</small>
</div>

<div align="center">
<img width="50%" src="https://github.com/user-attachments/assets/40554385-3213-4aff-bd8d-0d1e97ad1def" />
<br>   
<small>
Fig. 3 &ndash; The features that can be measured. Intensity features will only be measured, when the additional intensity image is provided. Some features can not be calculated for 3D images, when a 3D image is provided they will be ignored.
</small>
</div>

# Library

 - [skimage](https://scikit-image.org/docs/stable/api/skimage.measure.html#skimage.measure.regionprops_table)

