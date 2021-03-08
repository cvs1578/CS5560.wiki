**Description About ICP**: This ICP introduces us to Protege and its ability to create ontologies.

**Objective**: 

1. Follow the tutorial provided in the presentation. Create your own ontology using Protégé tool and add all the relations provided in the lab lecture and a.Report the entities b.Report the predicates c.Report the triplets

2. Display your ontology using VOWL

**Design and Implementation**:

The tutorial is fairly simple and starts with creating a new OWL Ontology using Semantic. Since the steps followed are exactly like the steps provided in the tutorial provided I will only be taking screenshots of each time the visual ontology was referenced. I will also answer the questions at the end of explaining each tutorial step. First, we create 3 different classes, then in the Person class we create 6 different subclasses. In the gender class we create named individuals for Male and Female. The visualization of the current ontology shows each of the classes and subclasses connected to each class and also indicates how many individuals are in each class:

![](https://github.com/cvs1578/CS5560/blob/main/ICP7/Images/1.png?raw=true)

Next we create object properties for hasGender. This allows us to link individual names to the individual genders. After that we create hasChild and hasParent inverse properties to each other since if an individual has a parent then that parent has a child. After that we create a data property in order to give the individuals full names using string. We also create a hasSibling object property that is symmetric (if a is sibling to b, then b is sibling to a) and irreflexive (a cannot be sibling to a). We then add a restriction back to the person class pertaining to hadGender property since a person cannot have 2 genders. The current oncology looks like this: 

![](https://github.com/cvs1578/CS5560/blob/main/ICP7/Images/2.png?raw=true)

We then disjoint all of the main classes. After that, we go into the daughter subclass and make it more complex by adding that the daughter hasParent with some Person and hasGender value female. The current visualization appears like so. It's important to note that in this version of WEBVOWL there are no lines signaling disjointed parties, however if you look at the righthand side you'll see that the Gender class is disjointed with the other two classes.

![](https://github.com/cvs1578/CS5560/blob/main/ICP7/Images/3.png?raw=true)

Next, we are introduced to the SPARQL Query and run it like so for it to list the ontology that has subclasses and all of the subclasses. 

![](https://github.com/cvs1578/CS5560/blob/main/ICP7/Images/4.png?raw=true)

Now that we are introduced to the query, it's time to make use of it by adding an individual. Under Person, we create an individual named Mary, who has the object property hasGender Female, and has the data property FullName "Mary Jost". Now, when we search the query for a subject who hasGender Female it responds with Mary, like so: 

![](https://github.com/cvs1578/CS5560/blob/main/ICP7/Images/6.png?raw=true)



**a.** The entities in this ontology are the classes (Ethnicity, Gender, Person, Daughter, Father, Mother, Offspring, Parent, Son) and the Individuals (Male, Female, Mary). 

![](https://github.com/cvs1578/CS5560/blob/main/ICP7/Images/7.png?raw=true)

![](https://github.com/cvs1578/CS5560/blob/main/ICP7/Images/10.png?raw=true)

**b.** The Predicates are the object properties and the data properties (hasChild, hasGender, hasParent, hasSibling, fullName)

![](https://github.com/cvs1578/CS5560/blob/main/ICP7/Images/8.png?raw=true)

![](https://github.com/cvs1578/CS5560/blob/main/ICP7/Images/9.png?raw=true)

**c.** We have two different type of triplets made in this oncology: One where the values are not yet defined with individuals and the other that is defined with individuals. In the Daughter subclass we have Daughter -> hasParent -> some Person, Daughter -> hasGender -> value Female. In the Mary we have Mary -> hasGender -> Female, Mary -> fullName -> "Mary Jost". The other predicates are not used in the current oncology.

![](https://github.com/cvs1578/CS5560/blob/main/ICP7/Images/12.png?raw=true)

![](https://github.com/cvs1578/CS5560/blob/main/ICP7/Images/11.png?raw=true)


**2.** The final visualization is so, with the only individual in the Persons class being Mary:

![](https://github.com/cvs1578/CS5560/blob/main/ICP7/Images/5.png?raw=true)

**Youtube Link**: https://youtu.be/beiG_CJdzHw

**Conclusion**: With this ICP I learned about the basics of the Protege tool and how 'simple' it is to create and show an ontology. I personally think that the interface of protege is very user friendly with creating an ontology, and the only difficulty I had was relating to SPARQL query, however that was only due to me forgetting to add a # at the end of the end of the onturi link. 