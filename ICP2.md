In Class Programming 2:

This IP was used to introduce us to Text Processing Tasks, such as Part of speech tagger, named entity recognizer, coreference resolution, lemmatization, and parsing. After analyzing the example using CoreNLP, my task was to do the above NLP tasks without using CoreNLP. 

To do these tasks I decided to use the nltk library. When installing nltk you have to install specific packages, however due to time constraints I installed all of the packages to make sure the important functions will work. It is very important to note that this is not needed since a lot of those packages are not referenced or used during this project and it just takes up disk space, so this portion of the code is hindering the overall quality, efficiency, and speed of the code.

Next we tokenize the text so it can be analyzed, and now we can implement the Part of Speech (POS) tagger. This reads each word and assigns what part of speech the word is (for instance, verb and noun). 

Next is the Named Entity Recognizer (NER), which recognizes different types of nouns and indicate what type of noun it is (for instance person, location, organization, country, ect). It is important to note that the code that I used was unable to recognize Xi Jinping as a Person, and that is probably because it is not a common English name, so this further hinders the code quality.

After that is the Coreference Resolution, which is tying together pronouns and their proper nouns (for instance, in the sentence "Jim likes cake. He eats it everyday" It would identify Jim and He, as well as cake and it. With the nltk library there was no clear coreferencing function that I could find or make, so instead I resorted to using the [neuralcoref library](https://github.com/huggingface/neuralcoref), which was made directly for coreferences. I was unable to get the code working on Google Colab due to the code crashing whenever it read coref = nlp(text*) *NOTE: During my testing I tried different variations of the input text, and the text in the screenshot was my final experiment with the code to see if inserting the entirety of the paragraph was the cause of the causing. 

The next task is Lemmatization, which is used to remove S endings in order to get to the 'base' word. This was done simply with nltk. 

The last task is parsing, which is analyzing the sentence and separating each word into a parse tree. With nltk you're able to create a basic regex parser. To start, you have to indicate the grammar, or the rules you're using in order to group the words together. Once you declare the grammar, you insert the grammar into nltk.RegresParser and are then able to parse through the POS. The output would be a tree, however due to using Google Colab I was unable to make a visual tree.

This was more difficult than the last project, mainly because it required going all in with NLP tasks and being unable to work with CoreNLP. In my opinion, the Coreference Resolution is the hardest to program, however I do not know if it is just because of Colab not being able to work with neuralcoref or if it was programmed incorrectly.

Images:
![1](https://user-images.githubusercontent.com/54755613/106843532-d79f3080-666b-11eb-8349-bd4c6464876f.png)
![2](https://user-images.githubusercontent.com/54755613/106843533-d79f3080-666b-11eb-9a14-e456d01b3229.png)
![3](https://user-images.githubusercontent.com/54755613/106843534-d837c700-666b-11eb-8cbf-3ebb676619cd.png)
![4](https://user-images.githubusercontent.com/54755613/106843535-d837c700-666b-11eb-98e8-7ebd766f6ca1.png)
![5](https://user-images.githubusercontent.com/54755613/106843536-d837c700-666b-11eb-9f21-ddabdf75e012.png)
![6](https://user-images.githubusercontent.com/54755613/106843538-d837c700-666b-11eb-85fe-7e6fe6bf6b3d.png)
![7](https://user-images.githubusercontent.com/54755613/106843539-d8d05d80-666b-11eb-9335-3e7de7451572.png)

Link to Youtube: https://www.youtube.com/watch?v=XDCc6uxLy9Y