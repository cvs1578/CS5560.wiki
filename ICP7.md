**Description About ICP**: This ICP introduces us to Protege and its ability to create ontologies.

**Objective**: 

1. Follow the tutorial provided in the presentation. Create your own ontology using Protégé tool and add all the relations provided in the lab lecture and a.Report the entities b.Report the predicates c.Report the triplets

2. Display your ontology using VOWL

**Design and Implementation**:

The tutorial is fairly simple and starts with creating a new OWL Ontology using Semantic. Since the steps followed are exactly like the steps provided in the tutorial provided I will only be taking screenshots of each time the visual ontology was referenced. First, we create 3 different classes, then in the Person class we create 6 different subclasses. In the gender class we create named individuals for Male and Female. The visualization of the current ontology shows each of the classes and subclasses connected to each class and also indicates how many individuals are in each class:

![](https://github.com/cvs1578/CS5560/blob/main/ICP7/Images/1.png?raw=true)

Next we create object properties for hasGender. This allows us to link individual names to the individual genders. After that we create hasChild and hasParent inverse properties to each other since if an individual has a parent then that parent has a child. After that we create a data property in order to give the individuals full names using string. We also create a hasSibling object property that is symmetric (if a is sibling to b, then b is sibling to a) and irreflexive (a cannot be sibling to a). We then add a restriction back to the person class pertaining to hadGender property since a person cannot have 2 genders. The current oncology looks like this: 

![](https://github.com/cvs1578/CS5560/blob/main/ICP7/Images/2.png?raw=true)

We then disjoint all of the main classes. After that, we go into the daughter subclass and make it more complex by adding that the daughter hasParent with some Person and hasGender value female. The current visualization appears like so. It's important to note that in this version of WEBVOWL there are no lines signaling disjointed parties, however if you look at the righthand side you'll see that the Gender class is disjointed with the other two classes.

![](https://github.com/cvs1578/CS5560/blob/main/ICP7/Images/3.png?raw=true)



**Youtube Link**: 

**Conclusion**: 