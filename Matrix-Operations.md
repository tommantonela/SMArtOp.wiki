## Supported Operations

The software supports the following operations between matrices:

Operation | Description | Method Signature
| --- | --- | --- | 
Addition | Adds two matrices. | `add(Matrix,Matrix) : Matrix`
Subtraction | Subtracts two matrices. | `subtract(Matrix,Matrix) : Matrix`
Scalar multiplication | Multiplies a matrix by a scalar value. | `multiply(float,Matrix) : Matrix`
Matrix Multiplication | Multiplies two matrices. | `multiply(Matrix,Matrix) : Matrix`
Transpose | Computes the transpose of a matrix by interchanging rows with columns. | `transpose(Matrix) : Matrix`
Transpose Multiplication | Multiplies a Matrix by its transpose avoiding computing first the transpose. | `multiplyByTranspose(Matrix) : Matrix`
Inverse | Computes the inverse of pseudo-inverse of a matrix. | `inverse(Matrix) : Matrix`
Inverse using the Cholesky Method | Computes the inverse of a Cholesky matrix, in case it exists. | `inverseByCholesky(Matrix) : Matrix`
Laplacian | Computes the Laplacian matrix | `laplacian(Matrix) : Matrix`

All the presented operations can be accessed through the `MatrixComputation` interface. Additionally, each `Matrix` is able to compute several decompositions, which are needed for computing its Inverse:

Operation | Method Signature
| --- | --- | 
LU Decomposition | `fastLU(int []) : Matrix`
QR Decomposition | `fastQR(float []) : Matrix`
Cholesky Decomposition | `fastCholesky() : Matrix`

Finally, the software also provides means for solving linear equation systems through the `MatrixComputation` interface or throught the `Matrix` itself to leverage on the internal structure of such matrix.

## Supported Implementations

* Serial.
* Multi-threaded.
* Distributed.

It is important to highlight that the distributed implementation is only available for the Addition, Subtraction and Multiplication and Laplacian operations. For the other operations, considering their programming complexity, only Serial and Multi-threaded implementations are provided.

## Examples of Usage

The following Sections exemplify how to perform arithmetic operations (particularly, a matrix multiplication) between matrices according to each of the provided implementations. 

In all illusttated examples, matrices A and B are defined as:

Matrix A:
```
3,3
1,2,3
4,5,6
7,8,9
```
CSV for Matrix A: [matrixA.csv]()

Matrix B:
```
3,3
11,12,13
14,15,16
17,18,19
```
CSV for Matrix B: [matrixB.csv]()

### Local Executions

#### Serial

```java
//setting of the matrix holder
FactoryMatrixHolder.setFactory(new FactoryMatrixSparseHash());
Matrix A = FactoryMatrixHolder.getFactory().createMatrix("matrixA.csv");
Matrix B = FactoryMatrixHolder.getFactory().createMatrix("matrixB.csv");
MatrixComputation algebraFD = new MatrixComputationFD();
Matrix C = algebraFD.multiply(A,B);
System.out.println(C);
```

Console Output: 
```java
Size: 3 x 3
90.0 96.0 102.0 
216.0 231.0 246.0 
342.0 366.0 390.0 
```

Code: [TestMultiplication.java]()

#### Multi-threaded

### Distributed Executions

## Operation Logging

The software allows to log every performed operation by means of an instance of the Java `Logger` class located in the `Configuration` class. By default, the logger is set to logged everything. The logger can be disable by setting:

```java
Configuration.logger.setLevel(Level.OFF);
```

At the beggining of each operation it is logged:
* opName: Name of the operations.
* matrixType: Representation used for the matrix.
* leftMatrixDim. rows x columns
* leftMatrixSparsity.
* rightMatrixDim. rows x columns
* rightMatrixSparsity.

In case the operation is distributely executed:
* RowsPerCore: number of rows per task to be executed.
* NonZerosPerCore: number of non-zeros per task to be executed.

Then, when the operation finishes it is logged:
* opName.  
* time. In milliseconds.
* policy. Policy used for distributing the operations.
* Result Dimensions.
* Result Sparsity.

Considering the multiplication example, the logging output is:

```
Jun 18, 2016 4:35:54 PM matrix.matrixComp.MatrixComputationFD multiply
INFO: opName: multiply-serial; matrixType: class matrix.factory.FactoryMatrixSparseHash; leftMatrixDim: 3x3; leftMatrixSparsity: 0.0; rightMatrixDim: 3x3; rightMatrixSparsity: 0.0; Sat Jun 18 16:35:54 ART 2016
Jun 18, 2016 4:35:54 PM matrix.matrixComp.MatrixComputationFD multiply
INFO: opName: multiply-serial; time: 63; policy null; Result dimensions: 3x3; Result sparsity: 0.0; Sat Jun 18 16:35:54 ART 2016
```