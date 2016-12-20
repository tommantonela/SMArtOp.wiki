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

[Top](https://github.com/tommantonela/SMArtOp/wiki/Advanced-Application)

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

[Top](https://github.com/tommantonela/SMArtOp/wiki/Advanced-Application)

## Coding Example

### Using the provided data

The matrices needed for performing the operations are accessed through the interface `IntData`. An implementation for accessing the Digg dataset is provided through the class `DiggParser`. 
Additional datasets can be considered by extending the abstract class `Parser` with the corresponding implementations.

### Computing B

In terms of _SMArtOp_, the matrix B can be computed as follows:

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

Code: The definition of the B matrix according to the CoPost hypothesis can be found in [CoPost.java](https://github.com/tommantonela/SMArtOp/blob/master/smartop/src/test/featureSelection/CoPost.java).

[Top](https://github.com/tommantonela/SMArtOp/wiki/Advanced-Application)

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

An example of a properties file can be found in [properties-file.properties](https://github.com/tommantonela/SMArtOp/blob/master/example-data/properties-file.properties).
The path to the properties file is the unique parameter that the execution of the full example requires.

Code: The complete implementation of the Feature Selection Technique can be found in [TangSelection.java](https://github.com/tommantonela/SMArtOp/blob/master/smartop/src/test/featureSelection/TangSelection.java).

[Top](https://github.com/tommantonela/SMArtOp/wiki/Advanced-Application)

## Experimental Results

A more comprehensive description of the evaluation of the software considering the proposed Feature Selection application and the obtained results can be found at:

* A. Tommasel, D. Godoy, A. Zunino, and C. Mateos. [A Distributed Approach for Accelerating Sparse-matrix Arithmetic Operations for High-dimensional Feature Selection](http://dx.doi.org/10.1007/s10115-016-0981-5).  Knowledge and Information Systems, 1-39. 2016

* A. Tommasel, C. Mateos, D. Godoy, and A. Zunino. [Sparse-matrix arithmetic operations in computer clusters: A text feature selection application](http://dx.doi.org/10.1109/ARGENCON.2014.6868535). In Proceedings of the 2nd IEEE ARGENCON, pages 458–463, June 2014. 

Such experimental evaluation aimed at assessing the performance of the diverse strategies on which _SMArtOp_ is based for distributing the execution of the sparse-matrix operations in computer clusters. Those strategies determine the number of parallel tasks to be created and can be defined as:

* _Static_. This is the simplest strategy as it only depends on a constant value that allows the creation of an arbitrary number of tasks.

* _Row-Sparseness_. This strategy aims at capturing the sparseness of each particular row by considering the mean row sparseness of the matrix. As a low row sparseness value would indicate highly populated rows, which can imply a higher number of operations to be performed, the number of elements (rows or non-zeros) per tasks should decrease.

* _Row-Sparseness Standard Deviation (Row-Sparseness-SD)_. Since all data points are used to compute the mean of a distribution, outliers can affect the accuracy of results. This strategy aims at considering the standard deviation of the data distribution in order to add information regarding the existence of outliers. The standard
deviation measures the dispersion of data from the mean. A low deviation indicates that the data points are close to the mean, whereas a high σ indicates that the data points are spread over a large range of values.

* _Row-Sparseness Mode (Mode)_. The mode of a data distribution can be defined as the most frequent value, which in this case can be defined as the most frequent row sparseness value.

The results for the baselines (namely, the sequential and the multi-threaded executions) and the four novel strategies are presented. In the case of the _Static_ strategy, two values for the Granularity-Factor were evaluated, 1 (named _Static-1_) and an arbitrary value of 30 (named _Static-30_). Additionally, two alternatives for each of the strategies based on computing the PF-NZ were considered. The non-zero elements to assign to each task can be selected either by considering the random order of rows (_PF-NZr_) or by sorting them in ascending order according to their number of nonzero elements (_PF-NZs_). Although the number of non-zero elements per tasks is equally computed in both alternatives, sorting rows might change the number and distribution of rows among tasks, which could in turn affect the transfer and communication times involved in performing each task, and then the overall performance of the strategy. For example, if the rows are sorted in ascending order of non-zero elements, the first tasks would include a greater number of rows as they are the most sparse ones, whereas the last tasks would include a lower number of rows as they are the most dense ones. In total, nineteen evaluation cases were considered. All the presented strategies were executed at least five times, so that the mean execution times are reported. The standard deviation of the execution times was lower than a 0.06% in all cases.

[[https://raw.githubusercontent.com/tommantonela/SMArtOp/gh-pages/images/digg-b.png]]

The Figure ([click](https://raw.githubusercontent.com/tommantonela/SMArtOp/gh-pages/images/digg-b.png) to enlarge) compares the results obtained for the matrix representations tested for the `B` matrix. The results include the data transfer and storage times, and the computing time of the PF, when applicable. As the figures show, the performance of the Trove-based implementation was superior to the HashMap-based implementation in all cases, improving results from a 7% when considering the _Serial_ execution, up to a 48% when considering the three different alternatives of the _Static-30_ strategy. In addition, the improvements in execution times of the proposed strategies achieved differences up to a 91% when considering the best performing strategies (_Row-SparsenessPF-R_, _Row-SparsenessPF-NZ_) regarding the _Serial_ execution. Considering the two used matrix representations, the performance difference could be explained in terms of different network transfer and storage times, and thus, it can be stated that the different matrix representations have different storage needs.

[[https://raw.githubusercontent.com/tommantonela/SMArtOp/gh-pages/images/digg-all-operations.png]]

Additionally, the Figure ([click](https://raw.githubusercontent.com/tommantonela/SMArtOp/gh-pages/images/digg-all-operations.png) to enlarge) presents the execution times of each operation for the _Serial_, _Multi-Thread_ and _PF-R_ and _PF-NZ_-based strategies using the Trove-based implementation. The strategies based on distributed executions achieved the best results for most of the operations. The only exception was the _Addition-Subtraction III_ operation, in which the _Serial_ execution outperformed the _Multi-Thread_ execution and all but one distributed executions. The matrix corresponding to that operation was the smallest matrix and one of the least sparse ones (66 %), and consequently, the one that required more accesses to elements to complete the operation. 
Additionally, more data needed to be transferred as rows were also less sparse, negatively affecting the transfer and communication times of the distributed executions. Conversely, when considering the _Addition–Subtraction II_ operation, the best results were achieved by the distributed executions. An analysis of the result matrix showed that the sparseness level was close to 99%. These results confirmed the impact that the sparseness level has on the performance of operations as it affects network transfer and storage requirements. In summary, the distributed executions outperformed the serial execution by a 74% in the worst-case (_Matrix-Multiplication I_) and a 94% in the best-case (_Addition–Subtraction II_), and outperformed the best performing Multi-Thread execution by a 54% in the most time-consuming operation (_Matrix-Multiplication III_) and a 98.79% in the best-case (_Addition–Subtraction II_), when considering the best overall strategy for computing `B` (_Row-SparsenessPF-R_). As regards the distributed executions, the worst overall results were obtained for the _Static-1PF-R_ strategy, which was closely followed by _Static-1PF-NZr_, stating the importance of considering the intrinsic characteristics of the operations to be performed, in conjunction with those of the matrices involved. Oppositely, the best overall results were obtained for both the Row-_SparsenessPF-R_ and _Row-SparsenessPF-NZr_ strategies, outperforming the other strategies by a 40%. With respect to the individual operations, _Row-SparsenessPF-R_ also achieved the best results for most of the operations with differences up to a 5% in the most time-consuming operation (_Matrix-Multiplication III_), reinforcing the importance of considering the matrix characteristics for distributing the parallel tasks, particularly the mean row sparseness. Although all the strategies based on both _PF-R_ and _PF-NZ_ outperformed the _Serial_ and _Multi-Thread_ executions, the results obtained by computing the _PF-NZ_ were slightly superior than the performance obtained by computing the _PF-R_ for all the presented strategies, with differences up to a 4% regarding the _Static-1_ strategy. This could be explained in terms of the intrinsic characteristics of the data collection. As the Digg data collection presents a balanced distribution of features among posts, the resulting matrices also present a balanced distribution of non-zero elements among rows. In this context, computing the _PF-R_ by considering the number of rows per task or computing the _PF-NZ_ by considering the number of non-zeros per task achieved similar row distributions and thus similar number of individual operations to perform per task.

[Top](https://github.com/tommantonela/SMArtOp/wiki/Advanced-Application)
