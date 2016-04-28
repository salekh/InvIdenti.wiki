This goals that this inventor disambiguation algorithm plans to achieve can be categorized
into two main distinctions: *Functional goals*, that describe the desired functionality
provided by the software, and *Performance goals*, which describe the desired performance
attributes of the software. Both of these goals are fundamental to this project.

1. **Functional Goals**
  1. **Feature Selection**: In [Feature Selection](feature_selection) page, we have seen that finding good features are a prerequisite. The foremost goal of our project is to carefully choose ample number of features which can be easily extracted from the patent document and database, and at the same time, are good enough to disambiguate the inventors.
  2. **Similarity Calculation**: Due to heterogeneity of features, different similarity
calculation schemes have to be designed for each of them. For example, in this
project, Levenshtein Distance is used as a similarity measure between strings,
Geographical distance for determining similarity between latitudes and longitudes
retrieved from the patent database, and Cosine Similarity for text similarity.
  3. **Identify the significance of difference features**: Although a multitude of
features are employed for the task, not all the features have the same importance.
Some features, eg. name of the inventor might be more useful for classification
than features such as technology class. To reflect this in this thesis, a weighted
sum of similarity scores is used to arrive at a global similarity score, which is then
matched to a threshold. These weights are calculated via Logistic Regression.
  4. **Clustering of Patents**: Clustering of the patents is also an important step in
this thesis. The clustering algorithm tries to group together patents from the
same inventor. In general, clustering algorithms require a pre-defined parameter,
such as k-value for k-means clustering. For multi-dimensional data, the clustering
algorithms sets a weight for each feature. In this project, these weights are the same
as the ones from Logistic Regression. In addition, a transitivity property suggested
by Lei is used.
  5. **Patent-Publication Matching**: Apart from patent data obtained from the
database, publications of the patent author are also important identifying information. In this project, patent-publication matching is also used as a complementary
method to improve the accuracy of clustering.

2. **Performance Goals**
  1. **Software Design and Architecture**: As a part of the code-base for a larger project mi-Mappa, the software architecture and design for this thesis must conform to modern software-engineering principles to ensure code maintainability and possibility of future extension. Hence, to make the design of the future-proof, it is ensured that the code confirm to S.O.L.I.D principles suggested by Martin.
  2. **Support for Parallelization and Multiprocessor Architecture**: The input
database for this thesis is the USPTO database used by Flemming et al., which is in excess of 5.7 Gigabytes. To process such a large and rapidly-increasing database, powerful processing is required, which is why the code should be designed from ground-up in such a manner that it supports multiprocessor architectures and parallel processing. In this thesis, Java Threads have been used to ensure the same.
  3. **Self-Configurability**: Several mathematical and machine-learning approaches
are available for performing tasks such as clustering, classification, weight training
etc. Some approaches are more useful than others in specific instances.The
disambiguation process in this thesis has been designed to incorporate more than
a single type of algorithm. Eg. both conventional logistic regression and logistic
regression with bold driver method have been implemented. The software should
be self-configurable to use the optimal algorithm for the task
  4. **Optimal Use of System Resources** : As a pre-requisite for high-performance
computing, the code should be able to make optimal use of system resources.
Therefore, the code has to be written in a way that it optimizes memory and CPU
usage at every stage of the process.
