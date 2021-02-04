In Class Programming 2:

This IP was used to introduce us to Text Processing Tasks, such as Part of speech tagger, named entity recognizer, coreference resolution, lemmatization, and parsing. After analyzing the example using CoreNLP, my task was to do the above NLP tasks without using CoreNLP. 

To do these tasks I decided to use the nltk library. When installing nltk you have to install specific packages, however due to time constraints I installed all of the packages to make sure the important functions will work. It is very important to note that this is not needed since a lot of those packages are not referenced or used during this project and it just takes up disk space, so this portion of the code is hindering the overall quality, efficiency, and speed of the code.

Next we tokenize the text so it can be analyzed, and now we can implement the Part of Speech (POS) tagger. This reads each word and assigns what part of speech the word is (for instance, verb and noun). 

Next is the Named Entity Recognizer (NER), which recognizes different types of nouns and indicate what type of noun it is (for instance person, location, organization, country, ect). It is important to note that the code that I used was unable to recognize Xi Jinping as a Person, and that is probably because it is not a common English name, so this further hinders the code quality.

After that is the Coreference Resolution, which is tying together pronouns and their proper nouns (for instance, in the sentence "Jim likes cake. He eats it everyday" It would identify Jim and He, as well as cake and it. With the nltk library there was no clear coreferencing function that I could find or make, so instead I resorted to using the [neuralcoref library](https://github.com/huggingface/neuralcoref), which was made directly for coreferences. I was unable to get the code working on Google Colab due to the code crashing whenever it read coref = nlp(text*) *NOTE: During my testing I tried different variations of the input text, and the text in the screenshot was my final experiment with the code to see if inserting the entirety of the paragraph was the cause of the causing. 

The next task is Lemmatization, which is used to remove S endings in order to get to the 'base' word. This was done simply with nltk. 

The last task is parsing, which is analyzing the sentence and separating each word into a parse tree. With nltk you're able to create a basic regex parser. To start, you have to indicate the grammar, or the rules you're using in order to group the words together. Once you declare the grammar, you insert the grammar into nltk.RegresParser and are then able to parse through the POS. The output would be a tree, however due to using Google Colab I was unable to make a visual tree.

This was more difficult than the last project, mainly because it required going all in with NLP tasks and being unable to work with CoreNLP. In my opinion, the Coreference Resolution and the Parsing are the hardest to get, but that's mainly because I was unable to get both of them to work completely using Colab, and I am pretty sure I am missing important things in Grammar to classify all the words.

Images:
![1](https://user-images.githubusercontent.com/54755613/106546483-eef5e680-64d0-11eb-9dea-91c946e5af1a.png)
![2](https://user-images.githubusercontent.com/54755613/106546485-ef8e7d00-64d0-11eb-9c8e-add7f983f84b.png)
![3](https://user-images.githubusercontent.com/54755613/106546477-ee5d5000-64d0-11eb-91e6-65019fe14fea.png)
![4](https://user-images.githubusercontent.com/54755613/106546479-eef5e680-64d0-11eb-903f-93fd8786eeaa.png)
![5](https://user-images.githubusercontent.com/54755613/106546481-eef5e680-64d0-11eb-9a5d-61287a2fd43d.png)
![6](https://user-images.githubusercontent.com/54755613/106546482-eef5e680-64d0-11eb-88bd-ec2c79dcd536.png)
![7](https://user-images.githubusercontent.com/54755613/106546588-2c5a7400-64d1-11eb-8276-f9134a9f29aa.png)

Link to Youtube: https://www.youtube.com/watch?v=XDCc6uxLy9Y