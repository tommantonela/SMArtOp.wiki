## Supported Operations

The software supports the following operations between matrices:

Operation | Description | Method Signature
| --- | --- | --- | 
Addition |
Subtraction |
Scalar multiplication |
Matrix Multiplication |
Transpose |
Transpose Multiplication |
Inverse | 
Inverse using the Cholesky Method | 
Laplacian | 

All the presented operations can be accessed through the `MatrixComputation` interface. Additionally, each `Matrix` is able to compute several decompositions, which are needed for computing the Inverse:

Operation | Method Signature
| --- | --- | 
LU Decomposition | 
QR Decomposition | 
Cholesky Decomposition | 

Finally, the software also provides means for solving linear equation systems through the `MatrixComputation` interface or throught the `Matrix` itself to leverage on the internal structure of such matric.

## Supported Implementations

* Serial.
* Multi-threaded.
* Distributed.

It is important to highlight that the distributed implementation is only available for the Addition, Subtraction and Multiplication and Laplacian operations. For the other operations, only Serial and Multi-threaded implementations are provided.

## Examples of Usage

The following Sections exemplify how to perform arithmetic operations (particularly, a matrix multiplication) between matrices according to each of the provided implementations. 

### Local Executions

#### Serial

#### Multi-threaded

### Distributed Executions