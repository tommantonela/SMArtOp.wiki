This page covers the following topics:

* [Supported Operations](https://github.com/tommantonela/SMArtOp/wiki/Matrix-Operations#supported-operations)
* [Supported Implementations](https://github.com/tommantonela/SMArtOp/wiki/Matrix-Operations#supported-implementations)
* [Examples of Usage](https://github.com/tommantonela/SMArtOp/wiki/Matrix-Operations#examples-of-usage)
  * [Local Executions](https://github.com/tommantonela/SMArtOp/wiki/Matrix-Operations#local-executions)
  * [Multi Threaded](https://github.com/tommantonela/SMArtOp/wiki/Matrix-Operations#multi-threaded)
  * [Distributed Executions](https://github.com/tommantonela/SMArtOp/wiki/Matrix-Operations#distributed-executions)
* [Operation Logging](https://github.com/tommantonela/SMArtOp/wiki/Matrix-Operations#operation-logging)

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

Finally, the software also provides means for solving linear equation systems through the `MatrixComputation` interface or throught the `Matrix` itself to leverage on the internal structure of such matrix. Note that generic algorithms for computing the decompositions are also provided in one implementation of the `MatrixComputation` interface.

[Top](https://github.com/tommantonela/SMArtOp/wiki/Matrix-Operations)

## Supported Implementations

* Sequential. Operations are implemented by `MatrixComputationFD` and `MatrixComputationSparse`. In the first case, operations are implemented disregarding the representation chosen for the matrix. As a result, the same algorithm is used for both dense and sparse matrix representations. On the contrary, `MatrixComputationSparse` leverages on the internal representation of matrices to for improving the efficiency of operations. `MatrixComputationFD` also provides generic algorithms for decomposing matrices and solving linear systems.

* Multi-threaded. Operations are implemented by `MatrixComputationSparsePar`. Provides multi-threaded implementations of operations. For fully leveraging on this operations, it has to be used in combination with the `MatrixSparseHashPar` and `MatrixSparseTrovePar` matrix representations.

* Distributed. Operations are implemented by `MatrixComputationSparseDistributed`. Then, `MatrixComputationSparseDistributedDynamic` and `MatrixComputationSparseDistributedDynamicSorted` offer additional alternatives for choosing how to distribute the tasks to be executed. Particularly, they propose different alternatives to balance work-load of each parallel task.
   * `MatrixComputationSparseDistributed`. Creates tasks by assigning an equal number of rows to each tasks, regardless of the number of invidual element-to-element they have to perform. 
   * `MatrixComputationSparseDistributedDynamic`. Creates tasks by assigning the same fixed number of non-zero elements to operate with, regardless the number of rows involved.
   * `MatrixComputationSparseDistributedDynamicSorted`. Similar to the previous alternative, but sorts the rows in ascending order according to their number of non-zero elements.


It is important to highlight that the distributed implementation is only available for the Addition, Subtraction and Multiplication and Laplacian operations. For the other operations, considering their programming complexity, only Sequential and Multi-threaded implementations are provided.

[Top](https://github.com/tommantonela/SMArtOp/wiki/Matrix-Operations)

## Examples of Usage

The following Sections exemplify how to perform arithmetic operations (particularly, a matrix multiplication) between matrices according to each of the provided implementations. Note that the usage of the other supported operations is analogous to the multiplication of matrices.

In all illusttated examples, matrices A and B are defined as:

Matrix A:
```
3,3
1,2,3
4,5,6
7,8,9
```
CSV for Matrix A: [matrixA.csv](https://github.com/tommantonela/SMArtOp/blob/master/example-data/matrixA.csv)

Matrix B:
```
3,3
11,12,13
14,15,16
17,18,19
```
CSV for Matrix B: [matrixB.csv](https://github.com/tommantonela/SMArtOp/blob/master/example-data/matrixB.csv)

### Local Executions

#### Sequential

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

Code: [TestMultiplicationSerial.java](https://github.com/tommantonela/SMArtOp/blob/master/smartop/src/test/operation/TestMultiplicationSerial.java)

#### Multi-threaded

The multi-threaded execution requires the definition of the multiplier for defining the number of threads to create. Such number is setted by:

```java
Configuration.MAX_THREADS = _number;
```

By default, the multiplier is set to 3. Then, the number of threads to create is computed as:
```java
Configuration.MAX_THREADS* Runtime.getRuntime().availableProcessors()
```

To use the multi-threaded execution, matrices need to be represented as sparse structures. Otherwise, the operations would be sequentially executed. 

```java
FactoryMatrixHolder.setFactory(new FactoryMatrixTrovePar());
Matrix A = FactoryMatrixHolder.getFactory().createMatrix("matrixA.csv");
Matrix B = FactoryMatrixHolder.getFactory().createMatrix("matrixB.csv");
MatrixComputation algebraSP = new MatrixComputationSparsePar();
Configuration.MAX_THREADS = 4;
Matrix C = algebraSP.multiply(A,B);
```

Console Output: 
```java
Size: 3 x 3
90.0 96.0 102.0 
216.0 231.0 246.0 
342.0 366.0 390.0 
```

Code: [TestMultiplicationMultiThreaded.java](https://github.com/tommantonela/SMArtOp/blob/master/smartop/src/test/operation/TestMultiplicationMultiThread.java)

### Distributed Executions

The software provides support for implementing any middleware for distributing tasks among computer clusters. In such cases, four interfaces need to be implemented:
* `AdapterDistribution`. Defines the methods for executing an operation in a distributed fashion.
* `AsynchronousTaskResultListener`. Provides a helper for implementing the asynchronous result matrix reconstruction.
* `IDataShared`. Provides a common protocol for sharing data across the cluster.
* `ITask`. Provides a common interface for all matrix operation sub-tasks that can be run in a distributed fashion.

More detailed documentation and examples of usage can be found in the [API Documentation](http://tommantonela.github.io/SMArtOp/doc/).

Additionally, an implementation for supporting the [JPPF Middleware](http://jppf.org/) V3 is provided. Suplementary code supporting V5 can be found [here](https://www.dropbox.com/sh/ooxmzzhy67kzwpi/AACTcF5CDmNKemPu-cgCW0noa?dl=0).
For using this implementations, a JPPF grid needs to started, as follows.

* _Step 1._ Go to the JPPF-XX-driver folder and open a command prompt or shell console. Run "startDriver.bat" on Windows or “./startDriver.sh.” on Linux/Unix. The console output will be:
```
driver process id: 6112, uuid: 4DC8135C-A22D-2545-E615-C06ABBF04065
management initialized and listening on port 11191
ClientClassServer initialized
NodeClassServer initialized
ClientJobServer initialized
NodeJobServer initialized
Acceptor initialized
-  accepting plain connections on port 11111
- accepting secure connections on port 11443
JPPF Driver initialization complete
```
After the lines are printed, the server is ready to process job requests.

* _Step 2._ Go to the JPPF-XX-node folder and open a command prompt or shell console. Run "startNode.bat" on Windows or “./startNode.sh.” on Linux/Unix. The console output will be:
```
node process id: 3336, uuid: 4B7E4D22-BDA9-423F-415C-06F98F1C7B6F
Attempting connection to the class server at localhost:11111
Reconnected to the class server
JPPF Node management initialized
Attempting connection to the node server at localhost:11111
Reconnected to the node server
Node successfully initialized
```

Together, this node and the server constitute the smallest JPPF grid that can be deployed. Tipically, one client will be started for each computer in the grid cluster. A more detailed explanation can be found [here](http://jppf.org/doc/5.1/index.php?title=A_first_taste_of_JPPF#Running_the_application).

After the server and at least one node are deployed, the distributed implementation of operations can be run. A few settings need to be defined:

* Policy. Defines the strategy for distributing the parallel tasks. It can initialised as `new TaskSplitPolicyStatic()`, `new TaskSplitPolicyMode()`, `new TaskSplitPolicyRowSparseness()` or `new TaskSplitPolicyST()`. The semantics of each strategy can de found in [Sparse-matrix arithmetic operations in computer clusters: A text feature selection application](http://dx.doi.org/10.1109/ARGENCON.2014.6868535). By default, it is set to `TaskSplitPolicyStatic`.
```java
Configuration.policy = new TaskSplitPolicyST();
```
* Granularity Factor. Needed for two policies. It defines the extend to which the operation is split into tasks, i.e. the granularity of the split operation. By default, it is set to 1.
```java
Configuration.GRANULARITY_FACTOR = _number;
```
* Physical Cores. The number of physical cores in the cluster. Used for computing the number of tasks to create and execute. By default, it is set to 5.
```java
Configuration.CLUSTER_PHYSICAL_CORES = _number;
```
* Max Nodes. Maximum number of nodes to be used for distributing the tasks. By default, it is set to 5.
```java
Configuration.MAX_NODES= _number;
```

Now, the code for multiplying to matrices by means of JPPF:

```java
//setting of the matrix holder
FactoryMatrixHolder.setFactory(new FactoryMatrixTrovePar());

Matrix A = FactoryMatrixHolder.getFactory().createMatrix("matrixA.csv");
Matrix B = FactoryMatrixHolder.getFactory().createMatrix("matrixB.csv");

MatrixComputation algebraJPPF = new MatrixComputationSparseDistributed(new AdapterDistributionJPPFImp());

//Remember that each setting has a defult value
Configuration.policy = new TaskSplitPolicyMode();
Configuration.CLUSTER_PHYSICAL_CORES = 1;

Matrix C = algebraJPPF.multiply(A, B);

System.out.println(C);
```
Note that the mechanisms for distributing the tasks are almost transparent to the final user of the software.

Console Output:
```java
client process id: 38968
Jun 18, 2016 11:41:54 PM matrix.distributionPolicy.TaskSplitPolicyMode getAlpha
INFO: ----- SPARSITY - Avg 0.0 - st 0.0 - mode 0.0
Jun 18, 2016 11:41:55 PM matrix.distributionPolicy.TaskSplitPolicyRowSparseness getTasksForAddOrSubstract
INFO: ----- ALFA - 1.0 - BETA - 1.0 - DEN 3.0 - RES: 3
Jun 18, 2016 11:41:56 PM matrix.matrixComp.MatrixComputationSparseDistributed multiply
INFO: opName: multiply-distributed; matrixType: class matrix.factory.FactoryMatrixTrovePar; leftMatrixDim: 3x3; leftMatrixSparsity: 0.0; rightMatrixDim: 3x3; rightMatrixSparsity: 0.0; RowsPerCore :1; NonZerosPerCore :3; Sat Jun 18 23:41:55 ART 2016
Jun 18, 2016 11:41:56 PM matrix.matrixComp.MatrixComputationSparseDistributed createTasks
INFO: Creating multiply task for: [0,1] nonZeros=3
Jun 18, 2016 11:41:56 PM matrix.matrixComp.MatrixComputationSparseDistributed createTasks
INFO: Creating multiply task for: [1,2] nonZeros=3
Jun 18, 2016 11:41:56 PM matrix.matrixComp.MatrixComputationSparseDistributed createTasks
INFO: Creating multiply task for: [2,3] nonZeros=3
MaxNodos Job -- 5
[client: driver-1 - ClassServer] Attempting connection to the class server at Anto-Note:11111
[client: driver-1 - ClassServer] Reconnected to the class server
[client: driver-1 - TasksServer] Attempting connection to the JPPF task server at 10.0.0.7:11111
[client: driver-1 - TasksServer] Reconnected to the JPPF task server
1
2
0
Complete: 3 out of 3 -- Sat Jun 18 23:42:02 ART 2016

Jun 18, 2016 11:42:02 PM matrix.matrixComp.MatrixComputationSparseDistributed multiply
INFO: opName: multiply-distributed; time: 8664; policy class matrix.distributionPolicy.TaskSplitPolicyMode; Result dimensions: 3x3; Result sparsity: 0.0; Sat Jun 18 23:42:02 ART 2016

Size: 3 x 3
90.0 96.0 102.0 
216.0 231.0 246.0 
342.0 366.0 390.0 
```

Code: [TestMultiplicationDistributed.java](https://github.com/tommantonela/SMArtOp/blob/master/smartop/src/test/operation/TestMultiplicationDistributed.java)

[Top](https://github.com/tommantonela/SMArtOp/wiki/Matrix-Operations)

## Operation Logging

The software allows to log every performed operation by means of an instance of the Java `Logger` class located in the `Configuration` class. By default, the logger is set to logged everything. The logger can be disable by setting:

```java
Configuration.logger.setLevel(Level.OFF);
```

At the beggining of each operation it is logged:
* _opName_. Name of the operations.
* _matrixType_. Representation used for the matrix.
* _leftMatrixDim_. rows x columns
* _leftMatrixSparsity_.
* _rightMatrixDim_. rows x columns
* _rightMatrixSparsity_.

In case the operation is distributely executed:
* RowsPerCore: number of rows per task to be executed.
* NonZerosPerCore: number of non-zeros per task to be executed.

Then, when the operation finishes it is logged:
* _opName_.  
* _time_. In milliseconds.
* _policy_. Policy used for distributing the operations.
* _Result Dimensions_.
* _Result Sparsity_.

Considering the multiplication example, the logging output is:

```
Jun 18, 2016 4:35:54 PM matrix.matrixComp.MatrixComputationFD multiply
INFO: opName: multiply-serial; matrixType: class matrix.factory.FactoryMatrixSparseHash; leftMatrixDim: 3x3; leftMatrixSparsity: 0.0; rightMatrixDim: 3x3; rightMatrixSparsity: 0.0; Sat Jun 18 16:35:54 ART 2016
Jun 18, 2016 4:35:54 PM matrix.matrixComp.MatrixComputationFD multiply
INFO: opName: multiply-serial; time: 63; policy null; Result dimensions: 3x3; Result sparsity: 0.0; Sat Jun 18 16:35:54 ART 2016
```

[Top](https://github.com/tommantonela/SMArtOp/wiki/Matrix-Operations)