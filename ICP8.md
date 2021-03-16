**Description About ICP**:

This ICP combines the previous ICP about learning how to use Protege and ICP 3 which revolved around taking triplets from documents.

**Objective**: 

Take Three Text Abstract online and perform triplet extraction on the Abstracts by using python and have Triplets ready for ontology <S,P,O>. Then Create the ontolgies from the triplet using Protege tool and:
* List the unique Predicates <P>
* List the unique Subjects <S> 
* List the unique Objects <O> 

And also display all the ontologies using VOWL.

**Design and Implementation**:

The first objective is to take three articles and perform triplet extraction. Since we've already done triplet extraction in ICP, I just copied the code. The only difference is instead of typing sentences to triplet extract I had to extract txt articles. This was how I did it, and the results:

![](https://github.com/cvs1578/CS5560/blob/main/ICP8/Images/11.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP8/Images/10.png?raw=true)

Looking at the results, it's important to note that I will probably have to change the triplet extractor in the future because I do not know how accurate the results are. 

Next, we have to use Protege to create the ontology of each txt. For each txt, I created two classes, one for Subject and one for Object. The Predicates were placed in the object property. Each Predicate's domain is listed as Subject, with the range being Object. In each of the subject subclasses I then linked together the triplet using 'Equivalent to'. For instance, for apprentice is Equivalent to: "killed some him", killed being the predicate and him being an object. then I was easily able to visualize all the data using VOWL. It's important to note that I couldn't get ' symbol to work with protege, so if anything had a ' symbol I removed it or replaced it with an i.

![](https://github.com/cvs1578/CS5560/blob/main/ICP8/Images/1.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP8/Images/2.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP8/Images/7.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP8/Images/3.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP8/Images/4.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP8/Images/8.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP8/Images/5.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP8/Images/6.png?raw=true)
![](https://github.com/cvs1578/CS5560/blob/main/ICP8/Images/9.png?raw=true)

The Predicates in all three txt files are: killed, could_save, was_losing, taught, would_tell, hear, could_use, keep, consider, cant_make, compared, makes, watched, had_stopped, is, slows.

The Subjects in all three txt files are: Jedi, you, thing, he apprentice, some, I, plot, drivers, it.

The Objects in all three txt files are: tragedy, you, Force, to influence, ones, be, power, apprentice, everything, him, others, diagram, heads, sense, tails, videos, nothing, reflex, everyone, cars.

**Youtube Link**: https://youtu.be/g9WZF-GEWoI

**Conclusion**:

This ICP was easy and a good way at showing us how to combine previous ICPs. I did not have any issues regarding this ICP, however I am confused about why in the visual some of the classes are listed at (external). 