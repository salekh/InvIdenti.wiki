# Welcome to the Wiki pages of the project **InvIdenti**

## Brief Introduction

InvIdenti is a part of the ongoing *Mi-Mappa* project at the *Databases and Information Systems Group, RWTH Aachen University*. InvIdenti is an effort to identify and cluster patents with the same patent inventors. This is a small step ahead in the greater goal of identifying specialized experts in a particular domain for biomedical research.

InvIdenti uses a classical Vector-space approach towards document similarity calculations. The project also uses Logistic Regression with Bold Driver Technique for training and an enhanced matching using  transitive property. Clustering is done using DBSCAN and Hierarchical Agglomerative approach. The project contains three parts, namely Document Clustering, patent-publication matching and Inventor identification.

## Documentation Pages

1. ### Introduction
    * [About InvIdenti - What and Why?](https://github.com/salekh/InvIdenti/wiki/about-inventi)
    * [Goals of the Project](https://github.com/salekh/InvIdenti/wiki/goals)
    * [Thought Process behind Feature Selection](https://github.com/salekh/InvIdenti/wiki/feature-selection)

2. ### Techniques Used
    * [About enhanced matching using Transitivity](https://github.com/salekh/InvIdenti/wiki/transitivity)
    * [Clustering Processes](https://github.com/salekh/InvIdenti/wiki/clustering)
        * [DBSCAN Clustering](https://github.com/salekh/InvIdenti/wiki/dbscan)
        * [Hierarchical Agglomerative Clustering](https://github.com/salekh/InvIdenti/wiki/hierarchical-clustering)
    * [Mulithreading in InvIdenti](https://github.com/salekh/InvIdenti/wiki/multithreading)


3. ### Project Organization and Structure
    * [UML Sequence Diagram - Main](https://github.com/salekh/InvIdenti/wiki/sequence-main)
    * [UML Sequence Diagram - Crossvalidate Training](https://github.com/salekh/InvIdenti/wiki/sequence-crossvalidate)

## About the Group

The Chair of Computer Science 5 - Information Systems works on the formal analysis, prototypical development, and practical testing of meta-information systems. These systems are used to document and coordinate the distributed design, integration, and evolution of database-centered applications in computer science. Our research topics include Engineering Information Systems, Metadata in Community Information Systems, Mobile Applications and Services, Database and Meta-Database Technology, Technology Enhanced Learning and Model Management.

Informatik 5 is headed by [Prof. Dr. Matthias Jarke](http://dbis.rwth-aachen.de/cms/staff/jarke) and [Prof. Dr. Stefan Decker](http://dbis.rwth-aachen.de/cms/staff/decker) who also head the [Fraunhofer Institute for Applied Information Technology](http://www.fit.fraunhofer.de/) (FIT). Prof. Jarke is also Founding Director of the [Bonn-Aachen International Graduate Center for Information Technology](http://www.b-it-center.de/) (B-IT). Affiliated to Informatik 5 are the teaching and research areas for [Knowledge-based Systems/Cognitive Robotics](http://www.kbsg.rwth-aachen.de/ ) [Prof. Gerhard Lakemeyer, Ph.D.](http://dbis.rwth-aachen.de/cms/staff/lakemeyer), [Visual Knowledge Management/Life Science Informatics](http://www.fit.fraunhofer.de/en/fb/life.html) [Prof. Dr. Thomas Berlage](http://dbis.rwth-aachen.de/cms/staff/berlage), [Cooperation Systems/CSCW](http://www.fit.fraunhofer.de/en/fb/cscw.html) [Prof. Wolfgang Prinz, Ph.D.](http://dbis.rwth-aachen.de/cms/staff/prinz) and [Media Informatics/ Media Processes](http://www.fit.fraunhofer.de/en/fb/risk.html) [Prof. Dr. Thomas Rose](http://dbis.rwth-aachen.de/cms/staff/rose).
