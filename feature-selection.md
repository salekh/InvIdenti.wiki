In one of the [previous posts](home), we noted why Author Disambiguation from patents is an important task. In this page, we will discuss why feature selection and weighting is fundamental to the success of the disambiguation algorithm. In any Machine Learning task, feature selection is at the heart of its effectiveness. Highly discriminating features can make the task very precise, while on the other hand, if features are not carefully handpicked for the task, it might lead to poor performance by the algorithm.

Patents provide a unique use-case. Their metadata is as important, if not more, than their texts . Therefore the final feature vector for the disambiguation task must incorporate both textual and metadata features. Moreover, while *First Name* and *Last Name* are the most intuitive discriminating features, assigning them high weights manually is often not a good idea. Indeed, previous implementations of Author disambiguation which have used manual weighing schemes have given poor results.

Therefore, an automatic technique for assigning feature weights must be established on the basis of trained values. In *Invidenti* , this is done via Logistic Regression.

## The Features

![features](https://github.com/salekh/InvIdenti/raw/master/Documentation/graphics/features.png)

The features used in Invidenti are an extention of Flemming’s inventor-patent instance. In addition to 6 metadata features, 4 textual features have also been added, which are extracted using a crawler from the USPTO database, thus completing the modified inventor-patent instance, as shown in the diagram above. These features have different data types, such as the strings, number and etc. A detailed description of each of them is provided below:

1. **Inventor Names**: The name of an inventor always contains a last name and a first name. Since not every inventor has a middle name,it has been omitted for this approach. The original expression for the inventor names are strings. In order to improve the accuracy, the names of the inventors are preprocessed. The punctuations in the names are removed and all the letters of the name are transformed into capital letters. For each inventor-patent instance, two transformed strings are used to represent the inventor first name and last name.

2. **Patent Assignee**: Assignee is the organization which ownz the patent. The patents from the same inventor have a high probabability to have the same assignees, although it is not universally true. For example, some academic researcher may give the ownership rights of his
patents to his research institution or some companies. On the other hand, some bigger
companies usually own many patents from different inventors. However, considering that
the inventors usually cooperate with a limited number of the assignees, assignee information
is a good indicator to distinguish the patent inventor. Assignee information contains a string for the assignee name and an assignee code. The assignee code in the Flemming’s
database is from the National Bureau of Economic Research (NBER). The assignee name
doesn’t have a unique form, hence assignee code is the first choice to check if two assignees are same or not. However, not every assignee has an assignee code, therefore assignee names are used to distinguish the assignee if assignee codes are
unavailable.

3. **Location of the Inventor**: The raw patent document contains the city, state, and country information for each inventor. On the basis of the assumption that inventors are less likely to change their location very often, the location of the inventors can be another factor to indicate that they are identical. The location information used to represent the inventor-patent instance contains the longitude, latitude and country as in Flemming's representation. The longitude and the latitude can be extracted from data sources such as the US Board on Geographic Names used by Flemming. The country information is also kept because if the inventors are from different countries it shows a high probability that their nationalities are different and they are different individuals. If the inventors are in the same country, the longitude and latitude are used to compute a distance between the inventors.

4. **Technology Class**: Technology class indicates the fields of the patents. A single patent inventor usually focuses on some fields such as computer science, chemistry or economics. Although the inventors may cover several fields, the patents from the same inventors are usually from the same fields.
In addition, the inventors with the same name focusing the same fields is not common
cases. Therefore, the technology class can be used as an index to distinguish the inventors.
According to the technology class definition of the USPTO, the technology classes of the
patents are classified into main-classes and sub-classes. A main class contains a list of
sub-classes. Although classes usually has some relationship such as the computer science
and math, the relationship is difficult to measure. The semantic of the class meaning is
ignored for approach. The classes are represented by numeric codes. The code meaning
can be found in the USPTO technology class. For each inventor-patent instance, a list
of main class code. Each main class may contain a list of subclass if the subclasses are
available for the inventor-patent instance.

5. **Co-Inventors**: A patent usually contains more than one inventors. The inventor-patent instances generated from the same patent contains one inventor from the inventor list of the patent. The other inventors are considered as the co-inventors of the inventor-patent instances. Inventors usually cooperate with their colleagues. The inventors who share a large number of co-inventors have a high probability to be the same person. Co-inventors are stored as a list of strings which represent the inventor names. Our raw inventor-patent data doesn’t contain the names of co-inventors, hence a query by using the patent number as a keyword for each inventor-patent instance is launched. The inventors of the returned inventor-patent instances are used as the co-inventors. Co-inventors is a good indication to help us distinguish the inventors who has the same name, but it cannot help us to distinguish between colleagues as they usually share the same co-inventors.

6. **Textual Features-  Claims, Abstract, Description and Title**: The text of the patent is extracted from the Patent Full-Text Serach Engine. From the patent text, we use title, abstract, claim and description as features for disambiguation. The title usually contains
several words to briefly describe what the patent it is. The abstract is a short paragraph
to describe the basic idea of the patent. The claims describe the extent of the patent.
The claims are of the utmost importance both during prosecution and litigation alike. The
description usually gives the details of the patents. A conventional Vector-Space Model of Text Mining is used for dealing with the text. The texts are transformed into vectors which are easily used to compute the similarities. The text similarities reflect the semantic similarities between patents. The transformation is performed in three stages: (i)Stop Words Removal ,(ii)Stemming and (iii)Term Frequency Calculation

