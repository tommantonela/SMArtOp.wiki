[[https://github.com/tommantonela/SMArtOp/raw/gh-pages/images/package.png]]
[Click](https://github.com/tommantonela/SMArtOp/raw/gh-pages/images/package.png) to see the image in full size.

As the figure shows, _SMArtOp_ has been designed to address three mayor flexibility concerns: matrix representation, operation implementation, and operation distribution. 

### Matrix Representation

It offers an extensible framework of matrix representation, so the user is able to define different implementations suiting his/her needs. All matrix representations (package ``matrix.matrixImpl``) must offer the set of operations defined by the Matrix interface, which defines not only data access methods, such as getting or setting a value in a position, but also operations (for example matrix multiplication, among others) that are more efficiently performed if they have direct access to the data representation. To guarantee data representation consistency, a factory class (whose signature is defined by the Java interface ``FactoryMatrix``, located in package matrix.factory) has been defined for each data representation. Thus, when implementing a new data representation, a new factory class must be also implemented. 

More detailed information can be found in [Matrices](https://github.com/tommantonela/SMArtOp/wiki/Matrices).

### Operation Implementation

Regarding operation implementation (package ``matrix.matrixComp``), all supported operations are defined by the interface ``MatrixComputation``. This enables users to specify different implementations for such operations. We provide sequential, multi-thread and distributed implementations. Additionally, the package ``matrix.policy`` gives support to the distribution of operations by implementing the diverse strategies defined in ["A Distributed Approach for Accelerating Sparse-matrix Arithmetic Operations for High-dimensional Feature Selection"](http://dx.doi.org/10.1007/s10115-016-0981-5) based on the intrinsic characteristics of matrices and operations for dividing the matrix arithmetic operations into parallel tasks. Then, the matrix resulting from the operation is reconstructed by integrating the results of each individual task by using the alternatives defined in package ``matrix.reconstructionStrategy``.

More detailed information can be found in [Matrix Operations](https://github.com/tommantonela/SMArtOp/wiki/Matrix-Operations).

### Operation Distribution

The component handling the distribution (package ``matrix.adapterDistribution``) consists of a common interface that has to be implemented for each middleware. These implementations act as adapters for different middlewares, which provide an extension point that can be easy extended to support new middlewares. This interface focuses on two common tasks for based distributed computing middleware, namely sharing data and executing tasks. Sharing data is used, for example, for sharing the second matrix in the multiplication operation. In this context, multiplying a set of rows to such matrix is one of many tasks to be executed by nodes in the cluster.

Examples of usage can be found in: [Matrix Operations](https://github.com/tommantonela/SMArtOp/wiki/Matrix-Operations).