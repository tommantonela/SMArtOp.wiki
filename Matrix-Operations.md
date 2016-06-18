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

### Local Executions

#### Serial

#### Multi-threaded

### Distributed Executions