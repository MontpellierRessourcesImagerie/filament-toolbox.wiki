# Introduction

The A*-algorithm <a href="#lit-ref-01">[1]</a> and its variants like the NBA*-algorithm <a href="#lit-ref-01">[2]</a> are used for brightest path tracing. The image is considered as a directed graph in which neighbouring voxels are connected and the cost to pass from a node to one of its neighbours depends on the brightness of the voxel. A heuristic function, which estimates the cost from a given node to the target node, is used to decide in each step which edge to follow next. The search can be run in parallel from start to end node and backwards from end node to start node using the costs of the incoming edges instead of the costs of the outgoing edges.

<div align="center">
<img width="30%"  alt="image" src="https://github.com/user-attachments/assets/0fee1f1d-b3c7-47b0-8228-37c3b92e9f52" />
<br>   
<small>
Fig. 1 &ndash; A brightest path tracing, done with the NBA*-algorithm.
</small>
</div>

# Options

<div align="center">
<img width="20%"  alt="image" src="https://github.com/user-attachments/assets/57cbd2f6-e59f-4252-bc9d-8d86308bb920" />
<br>   
<small>
Fig. 2 &ndash; The options of the brightest path tracing.
</small>
</div>

<dl>
<dt>image</dt><dd>The intenisty image in which the tracing is done.</dd>
<dt>points</dt><dd>A points layer containing two points between which the tracing is done.</dd>
<dt>method</dt><dd>The method to be used for the tracing, either NBA* or A*.</dd>
</dl>

# Library

 - [brightest-path-lib/](https://pypi.org/project/brightest-path-lib/)

# Literature

<a id="lit-ref-01"></a>
[1] Hart, P., Nilsson, N., Raphael, B., 1968. [A Formal Basis for the Heuristic Determination of Minimum Cost Paths](https://doi.org/10.1109/TSSC.1968.300136). IEEE Trans. Syst. Sci. Cyber. 4, 100–107. 

<a id="lit-ref-02"></a>
[2] Pijls, Wim & Post, Henri. (2009). [Yet another bidirectional algorithm for shortest paths](https://repub.eur.nl/pub/16100/ei2009-10.pdf). Erasmus University Rotterdam, Econometric Institute, Econometric Institute Report.  