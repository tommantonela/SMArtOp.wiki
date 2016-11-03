This page covers the following topics:

* [Feature Selection Application](https://github.com/tommantonela/SMArtOp/wiki/Advance-Application#feature-selection-application)
* [Dataset](https://github.com/tommantonela/SMArtOp/wiki/Advance-Application#dataset)
* [Coding Example](https://github.com/tommantonela/SMArtOp/wiki/Advance-Application#coding-example)
* [Complete Feature Selection Application Example](https://github.com/tommantonela/SMArtOp/wiki/Advance-Application#complete-feature-selection-application-example)
* [Experimental Results](https://github.com/tommantonela/SMArtOp/wiki/Advance-Application#experimental-results) 

## Feature Selection Application

One domain that requires the efficient computation of sparse-matrix operations is large-scale text analysis in social environments, in which high-dimensional data is frequent in the form of document-term matrices. Text learning is often susceptible to the problem known as the curse of dimensionality, which refers to the increasing computational complexity of problems as the data that needs to be accessed grows exponentially regarding the underlying space dimension. Furthermore, as the data dimensionality increases, the volume of the feature space increases rapidly, so that the available data becomes sparse. Feature selection aims at enhancing predictive models and speeding-up data mining algorithms by choosing a small subset of relevant features according to a certain evaluation criterion. 

In this context, the presented software can be used in the context of a feature selection application. Particularly, the performance of the software was evaluated considering the feature selection approach presented by [Tang et al.](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.366.2256&rep=rep1&type=pdf). According to the authors, social media data analysis and social correlation theories such as homophily and social influence, suggests the existence of four types of relations: Co-Post (posts written by the same user share the same topic), Co-Following (if two users follow the same user, their posts are likely to be topically related), Co-Followed (if two users are followed by the same user, their posts are likely to be topically related) and Following (relations between users are based on the relatedness of the post's topics). For each type of relation, the authors proposed a hypothesis to study how they affect the feature selection process, which were based on big-scale matrices and arithmetic operations between them. The feature selection process included the computation of specific matrices according to the chosen hypothesis, and then, the iterative modification of data until convergence is reached. Particularly, this example focuses on the first part of the feature selection algorithm, i.e. the definition of the matrices specific the Co-Post relation hypothesis, which involves the definition of two matrices, denoted B and E: 

![B](http://mathurl.com/hmj3b9z.png)

![E](http://mathurl.com/zaaf86x.png)

[Top](https://github.com/tommantonela/SMArtOp/wiki/Advance-Application)

## Dataset

The software was tested using the Digg dataset created by Yu-Ru Lin: Yu-Ru Lin, Jimeng Sun, Paul Castro, Ravi Konuru, Hari Sundaram and Aisling Kelliher, MetaFac: Commmunity Discovery via Relational Hypergraph Factorization, in Proceedings of the 15th ACM SIGKDD Conference On Knowledge Discovery and Data Mining (KDD 2009)
The dataset can also be downloaded from: http://ame2.asu.edu/students/lin/code/kdd09sup.zip

The sizes and sparseness levels of the matrices involved in computing the matrix B for the Digg dataset are defined as follows:

Operation | Matrices | Size | Sparseness
| --- | --- | --- | --- |
Matrix  Multiplication I | ![MMI](http://mathurl.com/h2stekl.png) | 42,843 x 42,843 | 99.55%
Addition-Subtraction II | ![ASI](http://mathurl.com/hbas55n.png) | 42,843 x 42,843 | 99.55%
Matrix  Multiplication II | ![MMII](http://mathurl.com/z92tn2g.png) | 8,546 x 42,843 | 94.80%
Matrix  Multiplication III | ![MMII](http://mathurl.com/jpvc96t.png) | 8,546 x 8,546 | 66.94%
Matrix  Multiplication IV | ![MMIV](http://mathurl.com/zcg6aqb.png) | 8,546 x 8,546 | 99.47%
Addition-Subtraction III | ![ASII](http://mathurl.com/jukt5ee.png) | 8,546 x 8,546 | 66.95%

[Top](https://github.com/tommantonela/SMArtOp/wiki/Advance-Application)

## Coding Example

### Using the provided data

The matrices needed for performing the operations are accessed through the interface `IntData`. An implementation for accessing the Digg dataset is provided through the class `DiggParser`. 
Additional datasets can be considered by extending the abstract class `Parser` with the corresponding implementations.

### Computing B

In terms of SMArtOp, the matrix B can be computed as follows:

```java
Matrix A = data.getPcoPost();
A = algebra.multiplyByTranspose(algebra.transpose(A)); // Pt x P - M.Multiplication I
A = algebra.laplacian(A); // Laplacian A - Addition-Subtraction I & II

Matrix aux = algebra.multiply(beta, data.getXpostFeature()); //beta x F 
aux = algebra.multiply(aux, A); //M. Multiplication II

Matrix Ftrans = algebra.transpose(data.getFpostFeature()); 
aux = algebra.multiply(aux,Ftrans); //M. Multiplication III

Matrix X = algebra.multiplyByTranspose(data.getXpostFeature()); //M. Multiplication IV 
Matrix B = algebra.add(X, aux); //Addition-Subtraction III
```

Note that the presented example does not include neither the setting of the `Matrix` type nor the `MatrixComputation` type.

Code: The definition of the B matrix according to the CoPost hypothesis can be found in: [CoPost.java](https://github.com/tommantonela/SMArtOp/blob/master/smartop/src/test/featureSelection/CoPost.java).

[Top](https://github.com/tommantonela/SMArtOp/wiki/Advance-Application)

## Complete Feature Selection Application Example

A complete implementation of the Feature Selection application can be found in the `test.featureSelection` package. Such implementation requires providing a `properties` file defining:
	
* _matrix_ = matrix type to be used in the executions
* _max_threads_ = in the case of parallel executions, the factor for multiplying the number of cores and obtaining the total number of threads to create.
* _cluster-physical-cores_ = number of physical cores of the computer cluster to use
* _policy_ = policy for distributing the tasks among the computer cores - only when using a distributed alternative
* _dataset_ = name of dataset to use
* _dataset-path_ = path of the folder containing the dataset
* _stopwords-path_ = path of the stopword file
* _strategy_ = strategy of the feature selection approach
* _granularity-factor_ = factor for configuring the strategy for creating the parallel tasks
* _path-output_ = where to store the selected features
* _alpha_ = controls the row sparseness of the matrix of selected features
* _beta_ = adjusts the contribution from the homophily hypothesis
* _epsilon_ = threshold for convergence
* _K_ = number or percentage of features to select

An example of a properties file can be found in: [properties-file.properties](https://github.com/tommantonela/SMArtOp/blob/master/example-data/properties-file.properties).
The path to the properties file is the unique parameter that the execution of the full example requires.

Code: The complete implementation of the Feature Selection Technique can be found in: [TangSelection.java](https://github.com/tommantonela/SMArtOp/blob/master/smartop/src/test/featureSelection/TangSelection.java).

[Top](https://github.com/tommantonela/SMArtOp/wiki/Advance-Application)

## Experimental Results

A more comprehensive description of the evaluation of the software considering the proposed Feature Selection application and the obtained results can be found at:

* A. Tommasel, D. Godoy, A. Zunino, and C. Mateos. [A Distributed Approach for Accelerating Sparse-matrix Arithmetic Operations for High-dimensional Feature Selection](http://link.springer.com/article/10.1007/s10115-016-0981-5).  Knowledge and Information Systems, 1-39. 2016

* A. Tommasel, C. Mateos, D. Godoy, and A. Zunino. [Sparse-matrix arithmetic operations in computer clusters: A text feature selection application](http://dx.doi.org/10.1109/ARGENCON.2014.6868535). In Proceedings of the 2nd IEEE ARGENCON, pages 458–463, June 2014. 

[Top](https://github.com/tommantonela/SMArtOp/wiki/Advance-Application)
