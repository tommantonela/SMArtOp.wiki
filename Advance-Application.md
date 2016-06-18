## Feature Selection Application

![B](http://mathurl.com/hmj3b9z.png)

![E](http://mathurl.com/zaaf86x.png)

## Dataset

The software was tested using the Digg dataset created by Yu-Ru Lin: Yu-Ru Lin, Jimeng Sun, Paul Castro, Ravi Konuru, Hari Sundaram and Aisling Kelliher, MetaFac: Commmunity Discovery via Relational Hypergraph Factorization, in Proceedings of the 15th ACM SIGKDD Conference On Knowledge Discovery and Data Mining (KDD 2009)
The dataset can also be downloaded from: http://ame2.asu.edu/students/lin/code/kdd09sup.zip

The sizes and sparseness levels of the matrices involved in computing the matrix B for the Digg dataset are defined as follows:

Operation | Matrices | Size | Sparseness
| --- | --- | --- | --- |
Matrix  Multiplication I | ![MMI](http://mathurl.com/h2stekl.png) | 42,843 x 42,843 | 99.55%
Addition-Subtraction II | ![ASI](http://mathurl.com/hbas55n.png) | 42,843 x 42,843 | 99.55%
Matrix  Multiplication II | ![MMII](http://mathurl.com/z92tn2g.png) | 8,546 x 42,843 | 94.80%
Matrix  Multiplication III | ![MMII](http://mathurl.com/jpvc96t.png) | 8,546 x 8,546 | 66.94%
Matrix  Multiplication IV | ![MMIV](http://mathurl.com/zcg6aqb.png) | 8,546 x 8,546 | 99.47%
Addition-Subtraction III | ![ASII](http://mathurl.com/jukt5ee.png) | 8,546 x 8,546 | 66.95%


## Coding Example

## Results

A more comprenhensive description of the obtained results can be found at:
A. Tommasel, C. Mateos, D. Godoy, and A. Zunino. [Sparse-matrix arithmetic operations in computer clusters: A text feature selection application](http://dx.doi.org/10.1109/ARGENCON.2014.6868535). In Proceedings of the 2nd IEEE ARGENCON, pages 458–463, June 2014. 
