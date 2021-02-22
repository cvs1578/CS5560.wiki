**Description About ICP**

This ICP introduces us to tf-idf weighting on various .txt documents and w2v words. 

**Objective**: 

1) Create 5 separate text files containing text data and perform the following Tasks:
* Find out the top 10 TF-IDF words for the above input
* Find out the top 10 TF-IDF words for the lemmatized input
* Find out the top 10 TF-IDF words for the n-gram based input.

2) Write a simple spark program to read a dataset and find the W2V similar words (words with higher cosine similarity) for the Top10 TF-IDF Words
* Try without NLP
* Try with Lemmatization
* Try with NGrams

**Design and Implementation**:
The first thing we have to do is install all appropriate files. Since we are doing TF_IDF on the dataset, and because we used it in the example, We are going to install and import pyspark. Since pyspark does not have lemmatization, 
