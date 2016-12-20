Once everything is set up, it's time to start coding!

To start operating with _SMArtOp_ we need to define a [Matrix representation](https://github.com/tommantonela/SMArtOp/wiki/Matrices#supported-types), which has to be done by means of a [Factory class](https://github.com/tommantonela/SMArtOp/wiki/Matrices#matrixfactory). Additionally, we need to define how operations and going to be performed (i.e. [sequentially](https://github.com/tommantonela/SMArtOp/wiki/Matrix-Operations#sequential), [multi-threaded](https://github.com/tommantonela/SMArtOp/wiki/Matrix-Operations#multi-threaded) or [distributed](https://github.com/tommantonela/SMArtOp/wiki/Matrix-Operations#distributed-executions)). 

In this example, we are going to use a simple representation in which matrices are stored in the form of a Java HashMap, and operations are sequentially performed. Let's start!

#### Matrix Declaration

To guarantee transparency on operation execution, matrix's representation has to be defined by means of a Factory class. Any matrix that is created after setting the factory would be created with that selected type. Note that the representation of matrices can be changed in execution time.

```java
FactoryMatrixHolder.setFactory(new FactoryMatrixSparseHash());

Matrix A = FactoryMatrixHolder.getFactory().createMatrix(2, 2);
Matrix B = FactoryMatrixHolder.getFactory().createMatrix(2, 2);
```

Then, we can start adding values to our matrices.

```java
A.setValue(0, 0, 1);
A.setValue(0, 1, 2);
A.setValue(1, 0, 4);
A.setValue(1, 1, 5);

B.setValue(0, 0, 11);
B.setValue(0, 1, 12);
B.setValue(1, 0, 14);
B.setValue(1, 1, 15);
```

#### Operations

First, we define the how to perform the operations:

```java
MatrixComputation algebraFD = new MatrixComputationFD();
```

Then, we can simply operate. Note that performing an operation between two matrices, does not change any of the operands, instead it results a new Matrix instance.

```java
Matrix C = algebraFD.multiply(A,B);
```

#### Putting everything together

Complete example:

```java

//setting the Factory class
FactoryMatrixHolder.setFactory(new FactoryMatrixSparseHash()); 

//creating two matrices
Matrix A = FactoryMatrixHolder.getFactory().createMatrix(2, 2); 
Matrix B = FactoryMatrixHolder.getFactory().createMatrix(2, 2);

//setting values
A.setValue(0, 0, 1); 
A.setValue(0, 1, 2);
A.setValue(1, 0, 4);
A.setValue(1, 1, 5);

B.setValue(0, 0, 11);
B.setValue(0, 1, 12);
B.setValue(1, 0, 14);
B.setValue(1, 1, 15);

//defining how operations are performed
MatrixComputation algebraFD = new MatrixComputationFD(); 

Matrix C = algebraFD.multiply(A,B); //operating

System.out.println(C); //printing the result
```

Console Output:
```
Size: 2 x 2
39.0 42.0 
114.0 123.0
```

Code: [FirstUse.java](https://github.com/tommantonela/SMArtOp/blob/master/smartop/src/test/matrixCreation/FirstUse.java)

You have now finished coding your first _SMArtOp_ application! You can continue coding by checking the supported [Matrices](https://github.com/tommantonela/SMArtOp/wiki/Matrices) and [Matrix Operations](https://github.com/tommantonela/SMArtOp/wiki/Matrix-Operations), or even checking out a [feature selection application](https://github.com/tommantonela/SMArtOp/wiki/Advanced-Application) which leveraged on _SMArtOp_!

[Top](https://github.com/tommantonela/SMArtOp/wiki/Hello-Matrices)

#### Executing examples from command line

It is worth noting that all coding examples are included in the distributed jar in the `test` package. As a result, the coding examples can be directly run from the command line. For example, for running this example, the following command can be executed:
```
$ java -cp dist/SMArtOp-1.2.jar test.matrixCreation.FirstUse
```
Which would result in an output similar to the following:
```
Dec 20, 2016 1:51:16 PM matrix.matrixComp.MatrixComputationFD multiply
INFO: opName: multiply-serial; matrixType: class matrix.factory.FactoryMatrixSparseHash; leftMatrixDim: 2x2; leftMatrixSparsity: 0.0; rightMatrixDim: 2x2; rightMatrixSparsity: 0.0; Tue Dec 20 13:51:15 ART 2016
Dec 20, 2016 1:51:16 PM matrix.matrixComp.MatrixComputationFD multiply
INFO: opName: multiply-serial; time: 890; policy null; Result dimensions: 2x2; Result sparsity: 0.0; Tue Dec 20 13:51:16 ART 2016
Size: 2 x 2
39.0 42.0
114.0 123.0
```

[Top](https://github.com/tommantonela/SMArtOp/wiki/Hello-Matrices)

