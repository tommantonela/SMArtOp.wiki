This page presents results of comparing SMArtOp's performance for the described [Advanced Application](https://github.com/tommantonela/SMArtOp/wiki/Advance-Application) with several linear algebra software libraries. 

## Linear Algebra Libraries

The performance of SMArtOp was compared to that of eight software libraries written in both C++ and Java. The main characteristics of the selected libraries are summarised as follows.

Library | Data Type | Matrix Type | Available Operations | Execution Type
| --- | --- | --- | --- | --- |
[PCOLT](https://sites.google.com/site/piotrwendykier/software/parallelcolt) | Double float long integer | Dense Sparse |  All original COLT capabilities. Additional solvers and pre-conditioners. | Multi-threaded
[JAMPACK](ftp://math.nist.gov/pub/Jampack/Jampack/AboutJampack.html) | Double | Dense | Standard matrix operations adapted for complex matrices. Matrix decompositions. | Sequential 
[la4j](http://la4j.org/) | Double | Dense Sparse | Standard matrix operations. Matrix decompositions. Linear system solvings. | Sequential 
[COLT](https://acs.lbl.gov/ACSSoftware/colt/api/) | Double | Dense Sparse | Standard matrix operations. Matrix decompositions. Basic and advanced mathematics. Basic and advanced statistics. | Sequential 
[oj! Algorithms](http://ojalgo.org) | Number BigDecimal | Dense | Standard matrix operations. Matrix decompositions. Finantial and statistics tools. | Multi-threaded
[JAMA](http://math.nist.gov/javanumerics/jama/) | Double | Dense | Standard matrix operations. Matrix decompositions. | Sequential
[JBLAS](http://mikiobraun.github.io/jblas/) | Double Float | Dense | Standard matrix operations. Matrix decompositions. Element-wise logical operations. |  Sequential
[Apache Common Maths](http://commons.apache.org/proper/commons-math/) | Double | Dense Sparse | Standard matrix operations. Matrix decompositions. Linear system solvings. |  Sequential
[UJMP](https://ujmp.org/) | BigDecimal Boolean Byte Double Float Int Long Object Short String | Dense Sparse | Standard matrix operations. Matrix decompositions. Linear system solvings. | Sequential
[ND4j](http://nd4j.org/) | Float | Dense | Linear algebra and signal processing functions. | CPU depends on the underlying BLAS library. GPU parallel.
[Cusp](https://developer.nvidia.com/cusp) | Double Float | Dense Sparse | Standard matrix operations. Matrix decompositions. Linear system solvings. Maximal independent set graph. Polynomial relaxation. Preconditioners. | GPU parallel.

A more comprehensive description of the libraries can be found in [A Distributed Approach for Accelerating Sparse-matrix Arithmetic Operations for High-dimensional Feature Selection](http://link.springer.com/article/10.1007/s10115-016-0981-5).

[Top](https://github.com/tommantonela/SMArtOp/wiki/Comparison-with-other-Software-Libraries)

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



[Top](https://github.com/tommantonela/SMArtOp/wiki/Comparison-with-other-Software-Libraries)