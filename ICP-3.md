This ICP shows us more about different text analysis using word relations in both specific sentences and in general. The two types of tasks introduced in this ICP are Triplet Extraction and Tasks done with Wordnet. Triplet Extraction is extracting three words in a sentence that correlate with each other. The most common triplet extraction is [subject, relation, object], which is also [noun, verb, noun]. WordNet is a library in the nltk library that can identify different lexical relations for words in its dictionary. This includes synonyms, antonyms, etc. 

The objective of this ICP is to: 
- Perform triplet extraction on input sentences of your choice
- Perform the following lexical relations using the nltk wordnet library:
     -Hyponym
     -Hypernym
     -Meronym
     -Holonym
     -Entailment

First with triplet extraction, I started trying to create my own Noun-Verb-Noun parser, however I could not get it to function. Instead I found a library that used Spacy that was able to perform such tasks called [textacy](https://github.com/chartbeat-labs/textacy). First, I declared my sentences in their own cell so if anything crashed it'd be easily available, then I installed textacy. [[ICP3/Screenshots/1.png]]

Once textacy is installed, it's time to import both spacy and textacy into the program. Using spacy's natural language processor, first I had to parse each sentence (NOTE: spacy is easier to parse than nltk since nlp does all tasks). Once each sentence was parsed, next we put the sentence into textacy.extract.subject_verb_object_triples() in order to obtain the triplet. The output is a generator, so in order to read the data I had to read it like a list using a for loop.

The next 

Youtube Link: https://youtu.be/c3jWoB0iicY
