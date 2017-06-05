This page presents results of comparing SMArtOp's performance for the described [Advanced Application](https://github.com/tommantonela/SMArtOp/wiki/Advanced-Application) with several linear algebra software libraries. 

## Linear Algebra Libraries

The performance of SMArtOp was compared to that of twelve software libraries written in both C++ and Java. The main characteristics of the selected libraries are summarised as follows.

Library | Data Type | Matrix Type | Available Operations | Execution Type
| --- | --- | --- | --- | --- |
[PCOLT](https://sites.google.com/site/piotrwendykier/software/parallelcolt) | Double float long integer | Dense Sparse |  All original COLT capabilities. Additional solvers and pre-conditioners. | Multi-threaded
[JAMPACK](ftp://math.nist.gov/pub/Jampack/Jampack/AboutJampack.html) | Double | Dense | Standard matrix operations adapted for complex matrices. Matrix decompositions. | Sequential 
[la4j](http://la4j.org/) | Double | Dense Sparse | Standard matrix operations. Matrix decompositions. Linear system solvers. | Sequential 
[COLT](https://acs.lbl.gov/ACSSoftware/colt/api/) | Double | Dense Sparse | Standard matrix operations. Matrix decompositions. Basic and advanced mathematics. Basic and advanced statistics. | Sequential 
[oj! Algorithms](http://ojalgo.org) | Number BigDecimal | Dense | Standard matrix operations. Matrix decompositions. Financial and statistics tools. | Multi-threaded
[JAMA](http://math.nist.gov/javanumerics/jama/) | Double | Dense | Standard matrix operations. Matrix decompositions. | Sequential
[JBLAS](http://mikiobraun.github.io/jblas/) | Double Float | Dense | Standard matrix operations. Matrix decompositions. Element-wise logical operations. |  Sequential
[Apache Common Maths](http://commons.apache.org/proper/commons-math/) | Double | Dense Sparse | Standard matrix operations. Matrix decompositions. Linear system solvers. |  Sequential
[UJMP](https://ujmp.org/) | BigDecimal Boolean Byte Double Float Int Long Object Short String | Dense Sparse | Standard matrix operations. Matrix decompositions. Linear system solvers. | Sequential
[ND4j](http://nd4j.org/) | Float | Dense | Linear algebra and signal processing functions. | CPU depends on the underlying BLAS library. GPU parallel.
[Cusp](https://developer.nvidia.com/cusp) | Double Float | Dense Sparse | Standard matrix operations. Matrix decompositions. Linear system solvers. Maximal independent set graph. Polynomial relaxation. Preconditioners. | GPU parallel.
[MKL](https://software.intel.com/en-us/intel-mkl) | Double Float Integer Long | Dense Sparse | Same as BLAS. | Sequential and Multi-thread.
[numpy](http://www.numpy.org/) | int boolean float double long complex | Dense | Same as BLAS. | Depends on BLAS. Can be used on GPUs by means of, for example, [Theano](http://deeplearning.net/software/theano/).
[scipy](https://www.scipy.org/) | int boolean float double long complex | Sparse | Same as BLAS. | Depends on BLAS.
[PETSc](http://www.mcs.anl.gov/petsc/) | double complex float long int | Dense Sparse | Same as BLAS. | Sequential and Parallel.

A more comprehensive description of the libraries can be found in [A Distributed Approach for Accelerating Sparse-matrix Arithmetic Operations for High-dimensional Feature Selection](http://link.springer.com/article/10.1007/s10115-016-0981-5).

It is worth noting that both Cusp, PETSc and MKL are C++ libraries, which limits the portability of the applications. Additionally, MKL also limits the processor compatibility, i.e. it can only be used with the newest Intel processors and a limited selection of other processors. It is interesting to highlight that although MKL can be integrated with Java, according to [INTEL’s user guide]( https://registrationcenter.intel.com/irc_nas/2690/mkl_userguide_win.pdf), the Java integration is not complete as some functions may fail to work when called from a Java environment. Finally, according to NVIDIA, Cusp and cuSPARSE achieve better performance than MKL.

[Top](https://github.com/tommantonela/SMArtOp/wiki/Comparison-with-other-Software-Libraries)

## Experimental Data

As described in [Advanced Application](https://github.com/tommantonela/SMArtOp/wiki/Advanced-Application), the sizes and sparseness levels of the matrices involved the performed evaluation are:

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

[[https://github.com/tommantonela/SMArtOp/raw/gh-pages/images/results.png]]
Note: * indicates incomplete execution

The Figure ([click](https://github.com/tommantonela/SMArtOp/raw/gh-pages/images/results.png) to enlarge) presents the B matrix overall execution times. Non-distributed executions were performed on an i7-3820 with 32 GB RAM and a NVIDIA Quadro K2200. The computer cluster comprised 5 AMD Phenom II X6 1055T running at 2.8 GHz with 8 GB RAM, and 3 AMD FX-6100 with 16 GB RAM. Note that the distributed results include the times involved in sharing data in the cluster and synchronising and accessing results. _SMArtOp_ outperformed most of the software libraries. Moreover, experimental evaluation showed that when using JAMA, COLT (dense), PCOLT (dense), oj!Algorithms, JAMPACK, numpy, numpy on Theano and JBLAS matrices could not be loaded due to the excessive memory requirements, indicating that they are not suitable for operating with high-dimensional matrices. Additionally, PCOLT (sparse) and La4j-CRS showed excessive memory requirements during the execution of the _Matrix Multiplication II_, thus only the execution time before they exceeded the available resources are reported.  For example, PCOLT required more than 18 days to only complete part of the first operation, and  numpy on Theano required 13 minutes to compute the first multiplication, whereas _SMArtOp_ required 12 minutes to fully compute B.

ND4J computed B in 22 (GPU) or 33 (CPU) minutes, and scipy required 29 minutes, which is twice the best _SMArtOp_ time. The Cusp-C++ and PETSc obtained the best GPU and CPU results respectively, outperforming _SMArtOp_ and MKL. However, PETSc, Cusp and MKL require coding in C++, implying platform dependency, which reduces portability. MKL further reduces portability as it is only available for the newest Intel processors and a limited set of other processors. Although Cusp-C++ operations were fast, data access was slow, as retrieving the matrices required more time than performing the operations, which resulting in execution times close to our best _SMArtOp_ execution. Despite leveraging on GPU, Cusp-Java obtained worse results than _SMArtOp_, showing that adequately leveraging on GPUs is not a trivial task, which requires extra coding efforts. In both ND4J and Cusp-Java most part of the execution was spent on sharing data and synchronising results, instead of actually performing the arithmetic operations. 

The Multi-thread and Cusp-C++ executions were replicated on an i7-6700HQ and 16 GB de RAM with a NVIDIA GTX 960M. The Multi-thread execution required 32 minutes to compute B, while Cusp-C++ required 45 minutes. These results show that leveraging on GPUs might not be sufficient for outperforming CPU-based executions, reinforcing the need of having specialised hardware. Then, sparse Apache Common Maths computed B in 39 minutes. Our Multi-thread implementation outperformed most of the evaluated libraries, whilst our Sequential one was only outperformed by Apache, Cusp-C++, ND4J and MKL. For both PCOLT and COLT, computations over sparse matrices were slower than their dense counterpart. Such performance difference can be traced to the unnecessary synchronisation of operations. Even though synchronisation is not needed for performing several operations on sparse matrices, both getters and setters methods are synchronised. As a result, the performance of sparse operations is thoroughly slower than the dense equivalent. In summary, considering the evaluated libraries. In summary, the improvements offered by _SMArtOp_ ranged between 44% and 99%, considering the smallest (ND4J-GPU) and highest (PCOLT) improvements.



[Top](https://github.com/tommantonela/SMArtOp/wiki/Comparison-with-other-Software-Libraries)