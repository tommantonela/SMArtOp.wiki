This page covers the following topics:

* [Environment](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started#environment)
* [Getting the Sources](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started#getting-the-Sources)
* [Dependencies](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started#dependencies)
* [Using SMArtOP in your Java Code](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started#using-smartop-in-your-java-code)
* ["Hello Matrices!"](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started#hello-matrices)

## Environment

To use _SMArtOp_, you need Java 1.7 or superior, which can be downloaded from [here](http://www.oracle.com/technetwork/java/javase/downloads/jre7-downloads-1880261.html). If you have 64-bit operating system, then you should download and install the 64-bit version of Java.

[Top](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started)

## Getting the Sources

Source code is hosted on Github.
You can download this project in either [zip](https://github.com/tommantonela/SMArtOp/zipball/master) or [tar](https://github.com/tommantonela/SMArtOp/tarball/master) formats.

Also, you can download the [jar](https://github.com/tommantonela/SMArtOp/blob/master/smartop.jar) file of the proyect, which includes all dependencies.

Finally, you can clone the project with Git by running:

`$ git clone https://github.com/tommantonela/SMArtOp.git`

[Top](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started)

## Dependencies

SMArtOp depends of two libraries:

* The [Trove library](http://trove.starlight-systems.com/) is licensed under the Lesser GNU Public License.
* The [JPPF library](http://www.jppf.org/) is licensed under the Apache License V2.0.

[Top](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started)

## Using _SMArtOp_ in your Java Code

There are multiple alternatives to integrate _SMArtOp_ in your Java application.

### 1. Building From Source with Maven

The project can be downloaded by means of the [.zip](https://github.com/tommantonela/SMArtOp/zipball/master) or [.tar](https://github.com/tommantonela/SMArtOp/tarball/master) file. In those cases, the downloaded file comprises a the sources and a POM file. In case you do not have Maven, [downloading](http://maven.apache.org/download.cgi) and [installing](http://maven.apache.org/install.html) instructions can be found on the [Maven webpage](http://maven.apache.org/).

The project has to be build with goal: package, which creates both a jar and an uber-jar in the project folder.

The project can be build from the command line by executing in the folder containing the POM file.

```
$ mvn package
```

Alternatively, the project can be imported as a Maven project in your IDE of preference.

Example in Eclipse.

1. Go to File -> Import.
2. From the dialog, select "Existing Maven Projects into Workspace".
3. Click the radio button next to Select archive file and click the Browse button on the following dialog.
4. Find the _SMArtOp_ zip file and click "Open" to select it.
5. Click "Finish" to perform the import.
6. To build. RClick -> Run As -> Maven Build -> goal: package.

The latest Neon Eclipse can be downloaded from [here](http://www.eclipse.org/downloads/packages/). Note that if you have a 64-bits system, then you should download and install the 64-bit version of Eclipse.

### 2. Adding the Jar to a new Eclipse project

1. Make sure you’ve downloaded [_SMArtOp_](https://github.com/tommantonela/SMArtOp/releases/latest).
2. Create a new project in Eclipse. Find Java Build Path -> Libraries either during project creation or afterwards under “Package Explorer” -> RClick project -> Properties.
3. “Add External Jars…” and select the downloaded SMArtOp.jar.

[Top](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started)

## "Hello Matrices!"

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

[Top](https://github.com/tommantonela/SMArtOp/wiki/Getting-Started)