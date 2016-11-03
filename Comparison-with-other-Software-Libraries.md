This page presents results of comparing SMArtOp's performance for the described [Advanced Application](https://github.com/tommantonela/SMArtOp/wiki/Advance-Application) with several linear algebra software libraries. 

## Linear Algebra Libraries

The performance of SMArtOp was compared to that of eight software libraries written in both C++ and Java. The main characteristics of the selected libraries are summarised as follows.

Library | Data Type | Matrix Type | Available Operations | Execution Type
| --- | --- | --- | --- | --- |
[PCOLT](https://sites.google.com/site/piotrwendykier/software/parallelcolt) | Double float long integer | Dense Sparse | Multi-threaded | 
[JAMPACK](ftp://math.nist.gov/pub/Jampack/Jampack/AboutJampack.html) | Double |  |  |  | 
[la4j](http://la4j.org/) | Double |  | Dense Sparse |  | 
[COLT](https://acs.lbl.gov/ACSSoftware/colt/api/) | Double |  | Dense Sparse |  | 
[oj! Algorithms](http://ojalgo.org) |  |  |  |  | 
[JAMA](http://math.nist.gov/javanumerics/jama/) | Double |  |  |  | 
[JBLAS](http://mikiobraun.github.io/jblas/) |  |  |  |  | 
[Apache Common Maths](http://commons.apache.org/proper/commons-math/) | Double |  | Dense Sparse |  | 
[UJMP](https://ujmp.org/) |  |  | Dense Sparse |  | 
[ND4j](http://nd4j.org/) |  |  |  |  | 
[Cusp](https://developer.nvidia.com/cusp) |  |  |  |  | 

A more comprehensive description of the libraries can be found in [A Distributed Approach for Accelerating Sparse-matrix Arithmetic Operations for High-dimensional Feature Selection](http://link.springer.com/article/10.1007/s10115-016-0981-5).

## Experimental Data

As described in [Advanced Application](https://github.com/tommantonela/SMArtOp/wiki/Advance-Application), the sizes and sparseness levels of the matrices involved the performed evaluation are:

Operation | Matrices | Size | Sparseness
| --- | --- | --- | --- |
Matrix  Multiplication I | ![MMI](http://mathurl.com/h2stekl.png) | 42,843 x 42,843 | 99.55%
Addition-Subtraction II | ![ASI](http://mathurl.com/hbas55n.png) | 42,843 x 42,843 | 99.55%
Matrix  Multiplication II | ![MMII](http://mathurl.com/z92tn2g.png) | 8,546 x 42,843 | 94.80%
Matrix  Multiplication III | ![MMII](http://mathurl.com/jpvc96t.png) | 8,546 x 8,546 | 66.94%
Matrix  Multiplication IV | ![MMIV](http://mathurl.com/zcg6aqb.png) | 8,546 x 8,546 | 99.47%
Addition-Subtraction III | ![ASII](http://mathurl.com/jukt5ee.png) | 8,546 x 8,546 | 66.95%

[Top](https://github.com/tommantonela/SMArtOp/wiki/Comparison-with-other-Software-Libraries)

## Experimental Results