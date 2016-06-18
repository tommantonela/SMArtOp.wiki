## Supported Operations

The software supports the following operations between matrices:

Operation | Description | Signature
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

All the presented operations can be accessed through the `MatrixComputation` interface. Additionally, each `Matrix` is able to compute several decompositions:

Operation | Signature
| --- | --- | 
LU Decomposition | 
QR Decomposition | 
Cholesky Decomposition | 

Finally, the software also provides means for solving linear equation systems through the `MatrixComputation` interface or throught the `Matrix` itself to leverage on the internal structure of such matric.

## Supported Implementations

## Examples of Usage

### Local Executions

#### Serial

#### Multi-threaded

### Distributed Executions