This ICP shows us more about different text analysis using word relations in both specific sentences and in general. The two types of tasks introduced in this ICP are Triplet Extraction and Tasks done with Wordnet. Triplet Extraction is extracting three words in a sentence that correlate with each other. The most common triplet extraction is [subject, relation, object], which is also [noun, verb, noun]. WordNet is a library in the nltk library that can identify different lexical relations for words in its dictionary. This includes synonyms, antonyms, etc. 

The objective of this ICP is to: 
- Perform triplet extraction on input sentences of your choice
- Perform the following lexical relations using the nltk wordnet library:
     -Hyponym
     -Hypernym
     -Meronym
     -Holonym
     -Entailment

First with triplet extraction, I started trying to create my own Noun-Verb-Noun parser, however I could not get it to function. Instead I found a library that used Spacy that was able to perform such tasks called [textacy](https://github.com/chartbeat-labs/textacy). First, I declared my sentences in their own cell so if anything crashed it'd be easily available, then I installed textacy. ![](https://github.com/cvs1578/CS5560/blob/main/ICP3/Screenshots/1.png?raw=true)

Once textacy is installed, it's time to import both spacy and textacy into the program. Using spacy's natural language processor, first I had to parse each sentence (NOTE: spacy is easier to parse than nltk since nlp does all tasks). ![](https://github.com/cvs1578/CS5560/blob/main/ICP3/Screenshots/2.png?raw=true)

Once each sentence was parsed, next we put the sentence into textacy.extract.subject_verb_object_triples() in order to obtain the triplet. The output is a generator, so in order to read the data I had to read it like a list using a for loop, however I got errors when using list(), so this was a simple workaround that I found was effective.![](https://github.com/cvs1578/CS5560/blob/main/ICP3/Screenshots/3.png?raw=true)


The next task required NLTK to be installed and for wordnet to be used, so before anything else I installed and imported them. ![](https://github.com/cvs1578/CS5560/blob/main/ICP3/Screenshots/4.png?raw=true)

In order to use wordnet, first we must look up the word using synsets. The output is a list of the different part of speech of words related to it in the wordnet library. In order to use the lexical relations required, we must use the synset function, which is also located in the list we obtained by using synsets. The first item in the synset list we created was: Synset('dog.n.01') and that is exactly what we need in order to use the lexical functions. The lexical relation functions operate like so, however only th emeronyms and holonyms need to be declared as part, substance, or member. ![](https://github.com/cvs1578/CS5560/blob/main/ICP3/Screenshots/5.png?raw=true)

Conclusion: This ICP taught me about triplet extraction and the basic use of Wornet in order to analyze text. This started difficult due to me trying to create my own triplet extractor originally. I also had difficulties using the textacy function as it would not output the triplet correctly when using list(). It started working correctly once I changed it into the for loop.

Youtube Link: https://youtu.be/c3jWoB0iicY
