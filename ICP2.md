In Class Programming 2:

This IP was used to introduce us to Text Processing Tasks, such as Part of speech tagger, named entity recognizer, coreference resolution, lemmatization, and parsing. After analyzing the example using CoreNLP, my task was to do the above NLP tasks without using CoreNLP. 

To do these tasks I decided to use the nltk library. When installing nltk you have to install specific packages, however due to time constraints I installed all of the packages to make sure the important functions will work. It is very important to note that this is not needed since a lot of those packages are not referenced or used during this project and it just takes up disk space. 

Next we tokenize the text so it can be analyzed, and now we can implement the Part of Speech (POS) tagger. This reads each word and assigns what part of speech the word is (for instance, verb and noun). 

Next is the Named Entity Recognizer (NER). this is effectively the next step in POS tagging as it recognizes different types of nouns and indicate what type of noun it is (for instance person, location, organization, country, ect). It is important to note that the code that I used was unable to recognize Xi Jinping as a Person, and that is probably because it is not a common English name.

After that is the Coreference Resolution, which is tying together pronouns and their proper nouns (for instance, in the sentence "Jim likes cake. He eats it everyday" It would identify Jim and He, as well as cake and it. With the nltk library there was no clear coreferencing function that I could find or make, so instead I resorted to using the [neuralcoref library](https://github.com/huggingface/neuralcoref), which was made directly for coreferences. I was unable to get the code working on Google Colab however as it crashes each time, and the other main library that is used for coreferencing that I could find was CoreNLP.

The next task is Lemmatization, which is used to remove S endings in order to get to the 'base' word. This was done simply with nltk. 

The last task is parsing, which 