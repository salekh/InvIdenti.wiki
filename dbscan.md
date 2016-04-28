## DBSCAN Density Based Clustering Technique
DBSCAN (Density-Based Spatial Clustering of Applications with Noise) finds core objects, that is, objects that have dense neighborhoods. It connects core objects and their neighborhoods to form dense regions as clusters. DBSCAN was developed at Ester, Kriegel, Sander and Xu at the Ludwig-Maximilians-Universität in München. A user-specified parameter
ξ > 0 is used to specify the radius of a neighborhood we consider for every object.
The ξ-neighborhood of an object o is the space within a radius  centered at o.
Due to the fixed neighborhood size parameterized by , the density of a neighborhood
can be measured simply by the number of objects in the neighborhood. To determine
whether a neighborhood is dense or not, DBSCAN uses another user-specified parameter, *MinPts*, which specifies the density threshold of dense regions. An object is
a core object if the -neighborhood of the object contains at least *MinPts* objects. Core
objects are the pillars of dense regions.
<br>
<br>
![Cluster expansion in DBSCAN](/uploads/fd1ecbe550a2bcf3371a0ba059cf607d/Screen_Shot_2016-04-12_at_2.59.53_PM.png)
<br>
<br>

The classical DBSCAN usually uses a distance function to measure the difference of two
objects. For InvIdenti, the similarity function is reused from the Training. The neighbors of an inventor-patent instance o are the instances which have a similarity
larger than a specified value with o. The threshold learnt by the logistic regression is used as the specified value here. Because a similarity larger than a threshold implies the two inventor-patent instances from the same person, it’s obvious that the inventor-patent instances from the same person are neighbors of each other. In fact, DBSCAN uses transitivity to collect all the objects and assign them to the same cluster. Transitivity is described by the *density-connected* concept. Two objects are density connected if they are density reachable from a core object. The core object is used to connect objects and the core objects are defined by the number of the *minPts*. Therefore, *minPts* is used to control the transitivity of DBScan. For InvIdenti, the neighbour of a object doesn’t contain itself. So if the *minPts* is set to 1, DBSCAN considers all the inventor-patent instances which have at least one similar inventor-patent instance as the core objects. This works the same as single-linkage clustering which gives the largest transitivity. Increasing the value of the *minPts* would decrease the identity transitivity. When *minPts* is larger than a particular value, there will be no core objects and all the objects in the dataset are considered as noise. Noise instances are separately put into clusters. Here is the pseudocode of DBSCAN.

![Screen_Shot_2016-04-11_at_3.54.52_PM](/uploads/57cb302c08125d221574756ceb4477e1/Screen_Shot_2016-04-11_at_3.54.52_PM.png)