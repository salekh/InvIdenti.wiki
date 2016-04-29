## Transitivity Property in InvIdenti

We use the Logistic Regression method with an assortment of textual and metadata features to train the classifier. However, there are specific instances where the Logistic Regression is doomed to misclassify. A patent inventor might have patents spanning several different fields, for example an expert on *Communication Systems* can also have patents in the area of *Network Security* or *Wireless Sensor Networks*, which are different domains (and different Technology Classes in patent metadata). Moreover, inventors may also change workplaces (hence assignees), geographical location and co-inventors. In that case, patents may have nothing common with each other except the inventor's name (which may also use different forms).

This is where the concept of **Transitivity** comes into effect. Transitivity is a novel technique used in *Invidenti*, and assumes that the all the patent features do not abruptly change together. As for example, for a seemingly dissimilar patent-pair Patent 1 and Patent 3 with no common features except inventor name, there is a Patent 2 by the same inventor, which has some features in common with both the patents. Therefore, putting it into perspective, if Patent 1 and Patent 2 can be said to belong to the same inventor, and Patent 2 and Patent 3 are said to belong to the same inventor, it can be said with a high degree of conviction that Patent 1 and Patent 3 are also by the same inventor.

![An Illustration of the Transitivity property](https://github.com/salekh/InvIdenti/raw/master/Documentation/graphics/transitivity.png)

However, the Transitive property, if applied unchecked, can also misclassify patents from different inventors by saying that they belong to the same one. Clustering is a smart way to ensure that the extent of application of the transitive property is kept into check. For that, clustering uses the Threshold obtained during LR-Training to stop further agglomeration when the similarity metric falls below the threshold.




