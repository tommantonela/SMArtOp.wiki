## Supporting Types

The abstract class `Matrix` represents 2D matrices and provides the signature of all methods and several common implementations. Such class can be easily extended to support new Matrix representations. The following table presents the provided Matrix dense and sparse representations.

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

Each of presented examples can also be found in the `test` package.

### MatrixFactory

Matrices are created through a Factory. Factories provide an interface for creating families of related or dependent objects without specifying their concrete classes. 
The first step for creating matrices is defining the Factory class to use:

```java
FactoryMatrixHolder.setFactory(new FactoryMatrixSparseHash());
```

Note that `FactoryMatrixSparseHash` can be replaced by any of the factories presented in the previous section.
Then, the selected factory is accessed through the `getFactory` method of the class `FactoryMatrixHolder`.

### Available Constructors

Three alternatives for creating matrices are provided.
* Creating an empty matrix providing only its row and column size.
* Cloning an existing `Matrix`.
* Loading a `Matrix` from a CSV file.

### Manual Creation

In this example, once the factory is set, the matrix A with 3 rows and 3 columns is created. Then, all values are set.
Finally, the `Matrix` is printed.

```java
FactoryMatrixHolder.setFactory(new FactoryMatrixSparseHash());
Matrix A = FactoryMatrixHolder.getFactory().createMatrix(3, 3);
A.setValue(0, 0, 1);
A.setValue(0, 1, 2);
A.setValue(0, 2, 3);
A.setValue(1, 0, 4);
A.setValue(1, 1, 5);
A.setValue(1, 2, 6);
A.setValue(2, 0, 7);
A.setValue(2, 1, 8);
A.setValue(2, 2, 9);
```

Console Output:
```
Size: 3 x 3
1.0 2.0 3.0 
4.0 5.0 6.0 
7.0 8.0 9.0 
```

Code: [TestManualCreation.java](https://raw.githubusercontent.com/tommantonela/SMArtOp/master/src/test/operation/TestMultiplication.java)

### Cloning Other Matrix

```java
//setting of the matrix holder
FactoryMatrixHolder.setFactory(new FactoryMatrixSparseHash());		
//creating the first Matrix
Matrix A = FactoryMatrixHolder.getFactory().createMatrix(2, 2);	
A.setValue(0, 0, 1);
A.setValue(0, 1, 2);
A.setValue(1, 0, 4);
A.setValue(1, 1, 5);

//cloning Matrix A in B
Matrix B = FactoryMatrixHolder.getFactory().createMatrix(A);
```

Console Output:

```
Matrix A
Size: 2 x 2
1.0 2.0 
4.0 5.0 

Matrix B
Size: 2 x 2
1.0 2.0 
4.0 5.0 
```

Code: [TestCloningMatrix.java](https://raw.githubusercontent.com/tommantonela/SMArtOp/master/src/test/operation/TestMultiplication.java)

### Loading Matrix from File
### Saving Matrices