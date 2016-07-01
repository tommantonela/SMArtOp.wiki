This page covers the following topics:

* [Supporting Types](https://github.com/tommantonela/SMArtOp/wiki/Matrices#supporting-types)
* [Examples of Usage](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started#examples-of-usage)
  * [MatrixFactory](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started#matrixfactory)
  * [Available Constructors](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started#available-constructors)
    * [Manual Creation](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started#manual-creation)
    * [Cloning Other Matrix](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started#cloning-other-matrix)
    * [Loading Matrix from File](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started#loading-matrix-from-file)
  * [Saving Matrices](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started#saving-matrices)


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

[Top](https://github.com/tommantonela/SMArtOp/wiki/Matrices)

## Examples of Usage

Each of presented examples can also be found in the `test` package.

[Top](https://github.com/tommantonela/SMArtOp/wiki/Matrices)

### MatrixFactory

Matrices are created through a Factory. Factories provide an interface for creating families of related or dependent objects without specifying their concrete classes. 
The first step for creating matrices is defining the Factory class to use:

```java
FactoryMatrixHolder.setFactory(new FactoryMatrixSparseHash());
```

Note that `FactoryMatrixSparseHash` can be replaced by any of the factories presented in the previous section.
Then, the selected factory is accessed through the `getFactory` method of the class `FactoryMatrixHolder`.

[Top](https://github.com/tommantonela/SMArtOp/wiki/Matrices)

### Available Constructors

Three alternatives for creating matrices are provided.
* Creating an empty matrix providing only its row and column size.
* Cloning an existing `Matrix`.
* Loading a `Matrix` from a CSV file.

[Top](https://github.com/tommantonela/SMArtOp/wiki/Matrices)

#### Manual Creation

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

[Top](https://github.com/tommantonela/SMArtOp/wiki/Matrices)

#### Cloning Other Matrix

In this case, the `createMatrix` method receives the `Matrix` instance to clone.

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

[Top](https://github.com/tommantonela/SMArtOp/wiki/Matrices)

#### Loading Matrix from File

The software allows to load matrices from disk. The expected format is a CSV file in which the first line contains the number of rows and columns, and then, each remaining line represents a row of the `Matrix` to load. It is important to highlight that the file must contain a dense representation of the matrix. In this case, the `createMatrix` method receives the path of the file containing the `Matrix` to load.

For example, let's consider the following file: matrixA.csv

```java
3,3
1,2,3
4,5,6
7,8,9
```

Then, when loading such file:

```java
//setting of the matrix holder
FactoryMatrixHolder.setFactory(new FactoryMatrixSparseHash());
Matrix B = FactoryMatrixHolder.getFactory().createMatrix("matrixA.csv");
```

Console Output:

```
Size: 3 x 3
1.0 2.0 3.0 
4.0 5.0 6.0 
7.0 8.0 9.0 
```

CSV Example: [matrixA.csv](https://raw.githubusercontent.com/tommantonela/SMArtOp/master/src/test/operation/TestMultiplication.java)

Code: [TestLoadingMatrix.java](https://raw.githubusercontent.com/tommantonela/SMArtOp/master/src/test/operation/TestMultiplication.java)

[Top](https://github.com/tommantonela/SMArtOp/wiki/Matrices)

### Saving Matrices

Matrices can be saved in the same CSV format as they can be loaded.

```java
//setting of the matrix holder
FactoryMatrixHolder.setFactory(new FactoryMatrixSparseHash());
//Creating an identity Matrix of size 3
Matrix A = FactoryMatrixHolder.getFactory().createIdentity(3);
//Saving the Matrix to disk
A.saveToCSV("matrixA.csv");
```

Code: [TestLoadingMatrix.java](https://raw.githubusercontent.com/tommantonela/SMArtOp/master/src/test/operation/TestMultiplication.java)

Additionally, `Matrix` objects can be serializated and deserializated directly through `java.io.ObjectOutputStream` and `java.io.ObjectInputStream` classes.

```java
try {
	ObjectOutputStream out = new ObjectOutputStream(new FileOutputStream("matrixA.bin"));
	out.writeObject(A);
	out.close();
} catch (IOException e) {
	e.printStackTrace();
}
```

Another alternative is to also compress the `Matrix` as it is serialised:

```java
try {
	FileOutputStream fileOut = new FileOutputStream("matrixA.gzip");
	GZIPOutputStream gz = new GZIPOutputStream(fileOut);
	ObjectOutputStream seri = new ObjectOutputStream(gz);
	seri.writeObject(A);
	seri.flush();
	seri.close();
	gz.close();
	fileOut.close();
} catch (IOException e) {
	e.printStackTrace();
}
```

Finally, matrices can be deserialised as follows:

```java
ObjectInputStream in;
Matrix B = null;
try {
	in = new ObjectInputStream(new FileInputStream("matrixA.bin"));
	B = (Matrix) in.readObject();
	in.close();
} catch (IOException | ClassNotFoundException e) {
	e.printStackTrace();
}
```

If matrices were also compressed, they have to be deserialised as follows:

```java
Matrix C = null;
try {
	FileInputStream fileIn = new FileInputStream("matrixA.gzip");
	GZIPInputStream gz = new GZIPInputStream(fileIn);
	ObjectInputStream in1 = new ObjectInputStream(new BufferedInputStream(gz));
	C = (Matrix) in1.readObject();
	in1.close();
	gz.close();
	fileIn.close();
} catch (IOException | ClassNotFoundException e) {
	e.printStackTrace();
}
```

Code: [TestSerialisation.java](https://raw.githubusercontent.com/tommantonela/SMArtOp/master/src/test/operation/TestMultiplication.java)

[Top](https://github.com/tommantonela/SMArtOp/wiki/Matrices)
