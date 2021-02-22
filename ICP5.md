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
The first thing we have to do is install all appropriate files. Since we are doing TF_IDF on the dataset, and because we used it in the example, We are going to install and import pyspark. Since pyspark does not have lemmatization, we also have to download nltk.

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/1.png?raw=true)

Next we need to start our spark session and declare our dataframe. Since I am importing multiple text files, I thought the best way to make the dataset would be to use union on all of them, however this way I was unable to make an id for them.

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/2.png?raw=true)

Now that we have the dataset, we have to tokenize the data so we can do analysis on it. This is done with a simple Tokenizer transformation.

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/3.png?raw=true)

I figured the easiest way to do this ICP would be to make the three different inputs(without NLP, lemmatize, and n-gram) before a main function which would do all the tasks. In order for all of the datasets to be used, they have to have the same column name for their main data. So I started with lemmatizing. Since Spark doesn't have lemmatizer, I had to collect the tokenwords into memory. After that, I iterated 3 for loops in order to access each individual word, and then I saved the lemmatization of that word back into the memory. After that I created a dataframe by just passing it in.

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/4.png?raw=true)

Next is ngrams, and for this project I decided to only do a 2-gram. Since the main function that will do all the calculations uses the column "words", I was unable to just pass on the tokenized dataset. To get around it, I tokenized the dataset again, only this time setting the output column to "ngram". Then I was able to implement the ngram dataset by setting the input column to ngram and the output column to words.

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/5.png?raw=true)

Next, let's make the function that will do all the tasks. You'll pass through a dataset that contains a column that is named "words", and it will automatically do tf-idf onto the dataset. The biggest thing to note here in this section of code is the number of features set to 229. I set it there precisely in order to get as accurate data as possible with these text files.

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/6.png?raw=true)

With the way this code is handled, there is no easy way to get the IDF numbers since it is in a special vector, so in order to get information I decided to save all the data and also all the tokenized words onto the disk.

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/7.png?raw=true)

The data gets saved as a vector that is as big as the number of features times the amount of input data (so the text file words). The reason why the features above is set to 229 is to avoid long strings of blank data which prevents this code from accurately linking together the idf values and the tokenized words. If all text files were the same size, this data would be a lot more accurate. First, we have to store the data into a list with multiple for loops. Once you get to the third loop, the data is a double matrix with the hash side increasing by 1 and the idf side showing the idf values. For this lab, we only care about the IDF values because as long as it is inserted incermently then the data will correspond with the correct word. We do the same for the tokenized words.

![](https://github.com/cvs1578/CS5560/blob/main/ICP5/Screenshots/8.png?raw=true)

