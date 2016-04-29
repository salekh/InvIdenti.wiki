## Why do we use Clustering?

Our approach uses clustering algorithms to accumulate patents with the same author. After the training using logistic regression, we can identify if two inventor-patent instances have the same inventor. However, in reality, many patents have no similarities except the names of the inventor. Sometimes, these inventor-patent instances are considered to belong to different inventors by using logistic regression. 

Clustering algorithms aim at helping to solve this problems by adding a transitive property on the identity of the inventor-patent instances to increase the accuracy of the inventor identification process. The clustering algorithm usually needs some distance
function or similarity function to calculate the similarity between different objects. If the objects are multi-dimensional in nature, the importance of the dimension is difficult to measure. To remedy this, the clustering algorithm uses the results of the logistic regression, which is very smart way to reuse trained values instead of using manual or heuristic values.

Weights are used to calculate the global similarities, and threshold from Logistic Regression is used for the assignment of the pre-defined parameter of the clustering method. The transitivity property might misclassify by considering patents from different inventors to be from the same inventor, and therefore there should be a mechanism to control the transitivity. Clustering algorithms are a good choice for this task. For my approach, the clustering methods attempt to group all inventor-patent instances from the same inventor. 

![Clustering](https://github.com/salekh/InvIdenti/raw/master/Documentation/graphics/clusters.png)