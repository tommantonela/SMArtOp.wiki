## Supporting Types

Abstract class to represent 2D matrices Provides the signature of all methods and several common implementations.

| Name| Description | Associated Factory |
| --- | --- | --- |
| `MatrixFloat` | Provides a dense Implementation of a `float` `Matrix`. It is assumed to be fully completed.| `FactoryMatrixDefault` |
| `MatrixSparse` | Provides implementation of a sparse 2d matrix. Its non-zero elements are store in a Map associated with a Terna as key. Although this implementation is space efficient, it adds complexities to several matrix operations. | `FactoryMatrixSparse` |
| `MatrixSparseHash` | Provides implementation of a sparse 2d matrix. It is elements are store in a `Map<Integer,Map<Integer, Float>>`. The first map represents the rows, while the second contains the non-zero values columns for that row. All maps are instantiated using `HashMap`. | `FactoryMatrixSparseHash` |
| `MatrixSparseHashPar`. | Representation similar to that of `MatrixSparseHash` only that provides operations in a multi-threaded manner. | `FactoryMatrixSparseHashPar` |
| `MatrixSparseTrove` | Provides implementation of a sparse 2d matrix based on the Trove libraries. It behaves like MatrixSparseHash, but instead of being represented as `Map<Integer,Map<Integer, Float>` it is represented as `TIntObjectHashMap<TIntFloatHashMap>`. These classes are specifically design to handle primitive types without the need of boxing and unboxing making them more efficient for such types. | `FactoryMatrixTrove` |
| `MatrixSparseTrovePar` | Representation similar to that of `MatrixSparseTrove` only that provides operations in a multi-threaded manner. | `FactoryMatrixTrovePar` |
| `MatrixThreshold` | This matrix automatically changes it representation between `MatrixSparseHash` and `MatrixFloat` when its sparseness is lower or higher, respectively, than a threshold. | `FactoryMatrixThreshold` |


## Examples of Usage

### Available Constructors
### Manual Creation
### Cloning Other Matrix
### Loading Matrix from File
### Saving Matrices