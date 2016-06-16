## Supporting Types

Abstract class to represent 2D matrices Provides the signature of all methods and several common implementations.

| Name| Description | Associated Factory |
| --- | --- | --- |
| `MatrixFloat` | <sub>Provides a dense Implementation of a `float Matrix`. It is assumed to be fully completed.</sub>| `FactoryMatrixDefault` | 
| `MatrixSparse` | <sub>Provides implementation of a sparse 2d matrix. Its non-zero elements are store in a Map associated with a Terna as key. Although this implementation is space efficient, it adds complexities to several matrix operations.</sub> | `FactoryMatrixSparse` |
| `MatrixSparseHash` | <sub>Provides implementation of a sparse 2d matrix. It is elements are store in a `Map<Integer,Map<Integer, Float>>`. The first map represents the rows, while the second contains the non-zero values columns for that row. All maps are instantiated using `HashMap`.</sub> | `FactoryMatrixSparseHash` |
| `MatrixSparseHashPar`. | <sub>Representation similar to that of `MatrixSparseHash` only that provides operations in a multi-threaded manner.</sub> | `FactoryMatrixSparseHashPar` |
| `MatrixSparseTrove` | <sub>Provides implementation of a sparse 2d matrix based on the Trove libraries. It is represented as `TIntObjectHashMap<TIntFloatHashMap>`. These classes are specifically design to handle primitive types without the need of boxing and unboxing making them more efficient for such types.</sub> | `FactoryMatrixTrove` |
| `MatrixSparseTrovePar` | <sub>Representation similar to that of `MatrixSparseTrove` only that provides operations in a multi-threaded manner.</sub> | `FactoryMatrixTrovePar` |
| `MatrixThreshold` | <sub>This matrix automatically changes it representation between `MatrixSparseHash` and `MatrixFloat` when its sparseness is lower or higher, respectively, than a threshold.</sub> | `FactoryMatrixThreshold` |


## Examples of Usage

### Available Constructors
### Manual Creation
### Cloning Other Matrix
### Loading Matrix from File
### Saving Matrices